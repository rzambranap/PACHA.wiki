# pacha.merging.quantile_matching

Quantile matching module for data fusion.

This module provides functions and classes for merging precipitation datasets
using quantile matching and related bias correction techniques.

## Classes

### `Fuser`

Data fusion class for combining precipitation datasets.

Supports multiple fusion methods including quantile matching,
quantile matching by parts, and linear regression.

Parameters
----------
fusing_params : dict
    Dictionary of fusion parameters. Must include 'method' key.
    Optional keys depend on method:
    - 'reference_variable': substring identifying reference (default 'radar')
    - 'quantiles_to_calc': array of quantile values
    - 'func': custom fitting function
    - 'sep_land_sea': whether to process land/sea separately
    - 'cut_off_q': quantile cutoff for by_parts method

Attributes
----------
fusing_params : dict
    Stored fusion parameters.
char_pcp : str
    Reference variable identifier.
func : callable
    Fitting function.

Methods
-------
calculate_fusing_params(ds)
    Calculate fusion parameters from training data.
apply_params(ds, params)
    Apply pre-calculated parameters to new data.
export_matching_ds(ds, params=None)
    Export dataset with matched variable added.

Examples
--------
>>> params = {'method': 'quantile_matching', 'reference_variable': 'radar'}
>>> fuser = Fuser(params)
>>> train_params = fuser.calculate_fusing_params(training_ds)
>>> matched_ds = fuser.export_matching_ds(test_ds, train_params)

#### Methods

##### `__init__(self, fusing_params)`

Initialize the Fuser with fusion parameters.

##### `define_fields(self, ds)`

Define reference and target fields from dataset.

Parameters
----------
ds : xarray.Dataset
    Dataset with exactly two variables.

Returns
-------
field1 : str
    Name of the reference field (containing char_pcp).
field2 : str
    Name of the target field.

Raises
------
ValueError
    If dataset does not contain exactly two variables.

## Functions

### `fit_qs(qs, fit_func, char_pcp='radar')`

Fit a function to quantile data.

Parameters
----------
qs : xarray.Dataset
    Dataset containing quantile values for two variables.
fit_func : callable
    Function to fit (e.g., polynomial function).
char_pcp : str, optional
    Substring identifying the precipitation variable. Default is 'radar'.

Returns
-------
numpy.ndarray
    Optimal parameters for the fit function.

Raises
------
ValueError
    If the dataset does not contain exactly two variables.

Examples
--------
>>> qs = ds.quantile(np.linspace(0.01, 0.99, 99))
>>> popt = fit_qs(qs, lambda x, a, b: a*x + b)

### `echelon_down(x, offset=0, speed=5)`

Smooth step-down function using hyperbolic tangent.

Creates a smooth transition from 1 to 0 centered at offset.

Parameters
----------
x : array-like
    Input values.
offset : float, optional
    Center point of the transition. Default is 0.
speed : float, optional
    Steepness of the transition. Higher values = sharper transition.
    Default is 5.

Returns
-------
array-like
    Values between 0 and 1, transitioning from 1 to 0 around offset.

Examples
--------
>>> y = echelon_down(np.linspace(-2, 2, 100), offset=0, speed=5)

### `echelon_up(x, offset=0, speed=5)`

Smooth step-up function using hyperbolic tangent.

Creates a smooth transition from 0 to 1 centered at offset.

Parameters
----------
x : array-like
    Input values.
offset : float, optional
    Center point of the transition. Default is 0.
speed : float, optional
    Steepness of the transition. Higher values = sharper transition.
    Default is 5.

Returns
-------
array-like
    Values between 0 and 1, transitioning from 0 to 1 around offset.

Examples
--------
>>> y = echelon_up(np.linspace(-2, 2, 100), offset=0, speed=5)

### `rescale_qs_to_calc(qs_to_calc, cut_off_q)`

Rescale quantile values for two-part matching.

Parameters
----------
qs_to_calc : array-like
    Original quantile values (0 to 1).
cut_off_q : float
    Quantile value at which to split (0 to 1).

Returns
-------
xqs1 : array-like
    Rescaled quantiles for the lower part.
xqs2 : array-like
    Rescaled quantiles for the upper part.

Examples
--------
>>> xqs1, xqs2 = rescale_qs_to_calc(np.linspace(0, 1, 100), 0.75)

### `match_quantiles(ds, fit_func, reference_variable='radar', quantiles_to_calc=None, suffix='matched', by_parts=False, cut_off_q=None, output_params=False)`

Apply quantile matching to correct bias between two datasets.

Fits a transfer function between quantiles of reference and target
variables, then applies the correction.

Parameters
----------
ds : xarray.Dataset
    Dataset with exactly two variables to match.
fit_func : callable
    Function to fit for the transfer (e.g., polynomial).
reference_variable : str, optional
    Substring identifying the reference variable. Default is 'radar'.
quantiles_to_calc : array-like, optional
    Quantile values to use for fitting. Default is np.linspace(0.01, 0.99, 99).
suffix : str, optional
    Suffix for the corrected variable name. Default is 'matched'.
by_parts : bool, optional
    Whether to use two-part matching. Default is False.
cut_off_q : float, optional
    Quantile cutoff for two-part matching. Required if by_parts=True.
output_params : bool, optional
    If True, return parameters instead of matched dataset. Default is False.

Returns
-------
xarray.Dataset or dict
    Matched dataset with new variable, or parameters dict if output_params=True.

Raises
------
ValueError
    If dataset does not contain exactly two variables.

Examples
--------
>>> def quad_func(x, a, b, c):
...     return a*x**2 + b*x + c
>>> matched_ds = match_quantiles(ds, quad_func)
