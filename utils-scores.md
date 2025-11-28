# pacha.utils.scores

Scoring functions module.

This module provides high-level scoring functions for comparing precipitation
datasets using various statistical metrics.

## Functions

### `calculate_correlation(a, b, skipna=False)`

Calculate Pearson correlation coefficient between two arrays.

Parameters
----------
a : numpy.ndarray
    First array.
b : numpy.ndarray
    Second array.
skipna : bool, optional
    If True, ignore NaN values. Default is False.

Returns
-------
dict
    Dictionary with 'correlation' key.

Raises
------
ValueError
    If arrays have different shapes when skipna=True.

Examples
--------
>>> corr = calculate_correlation(obs, sim, skipna=True)

### `calculate_rmse(observed, simulated, skipna=False)`

Calculate Root Mean Square Error between observed and simulated values.

Parameters
----------
observed : numpy.ndarray
    Observed values.
simulated : numpy.ndarray
    Simulated values.
skipna : bool, optional
    If True, ignore NaN values. Default is False.

Returns
-------
dict
    Dictionary with 'rmse' key.

Raises
------
ValueError
    If arrays have different shapes when skipna=True.

Examples
--------
>>> rmse = calculate_rmse(obs, sim)

### `calculate_relative_bias(observed, simulated, skipna=False)`

Calculate relative bias between observed and simulated values.

Parameters
----------
observed : numpy.ndarray
    Observed values.
simulated : numpy.ndarray
    Simulated values.
skipna : bool, optional
    If True, ignore NaN values. Default is False.

Returns
-------
dict
    Dictionary with 'relative_bias' key.

Raises
------
ValueError
    If arrays have different shapes when skipna=True.

Examples
--------
>>> bias = calculate_relative_bias(obs, sim)

### `calculate_kge(observed, simulated, skipna=False)`

Calculate Kling-Gupta Efficiency (KGE) between observed and simulated values.

Parameters
----------
observed : numpy.ndarray
    Observed values.
simulated : numpy.ndarray
    Simulated values.
skipna : bool, optional
    If True, ignore NaN values. Default is False.

Returns
-------
dict
    Dictionary with 'kge' key.

Raises
------
ValueError
    If arrays have different shapes when skipna=True.

Examples
--------
>>> kge = calculate_kge(obs, sim)

### `calculate_contingency_scores(obs, sim, thresholds, detection_threshold=0.2, export_confusion_matrix=False, threshold_is_global=False, skipna=False)`

Calculate contingency scores (POD, POND, FAR) for precipitation detection.

Parameters
----------
obs : numpy.ndarray
    Observed values.
sim : numpy.ndarray
    Simulated values.
thresholds : float or list
    Threshold value(s) for observation classification.
detection_threshold : float, optional
    Threshold for simulation detection. Default is 0.2.
export_confusion_matrix : bool, optional
    If True, also return confusion matrices. Default is False.
threshold_is_global : bool, optional
    If True, use same threshold for obs and sim. Default is False.
skipna : bool, optional
    If True, ignore NaN values. Default is False.

Returns
-------
dict or list
    Score dictionary (single threshold) or list of score dicts.
dict, optional
    Confusion matrices (if export_confusion_matrix=True).

Raises
------
ValueError
    If arrays have different shapes when skipna=True.

Examples
--------
>>> scores = calculate_contingency_scores(obs, sim, [0.5, 1.0, 2.0])

### `check_only_n_variables(a, n=2)`

Check if dataset has exactly n variables.

Parameters
----------
a : xarray.Dataset or pandas.DataFrame
    Data to check.
n : int, optional
    Expected number of variables. Default is 2.

Returns
-------
bool
    True if check passes.

Raises
------
TypeError
    If a is not xarray.Dataset or pandas.DataFrame.
ValueError
    If number of variables doesn't match n.

Examples
--------
>>> check_only_n_variables(ds, n=2)

### `apply_function_to_multi_input_dataset(input_data, function, reference_var, *args, **kwargs)`

Apply a scoring function to all non-reference variables in a dataset.

Parameters
----------
input_data : xarray.Dataset or pandas.DataFrame
    Input data.
function : callable
    Scoring function to apply.
reference_var : str
    Name of the reference variable.
*args, **kwargs
    Additional arguments passed to function.

Returns
-------
dict
    Dictionary mapping variable names to score results.

Raises
------
TypeError
    If input type is not supported.
ValueError
    If reference variable is not in dataset.

Examples
--------
>>> scores = apply_function_to_multi_input_dataset(ds, calculate_kge, 'radar')

### `get_remaining_field(dataset, known_field)`

Get the remaining field from a two-variable dataset.

Parameters
----------
dataset : xarray.Dataset or pandas.DataFrame
    Dataset with exactly two variables.
known_field : str
    Name of one of the fields.

Returns
-------
str
    Name of the other field.

Raises
------
ValueError
    If dataset type is not supported.

Examples
--------
>>> other = get_remaining_field(ds, 'radar')

### `apply_function_to_dual_input(input_data, function, reference_variable, *args, **kwargs)`

Apply a scoring function to a two-variable dataset.

Parameters
----------
input_data : xarray.Dataset or pandas.DataFrame
    Dataset with exactly two variables.
function : callable
    Scoring function to apply.
reference_variable : str
    Name of the reference variable.
*args, **kwargs
    Additional arguments passed to function.

Returns
-------
dict
    Score result from function.

Examples
--------
>>> result = apply_function_to_dual_input(ds, calculate_kge, 'radar')

### `score_rbias(ds, reference_var, **kwargs)`

Calculate relative bias score for a dataset.

Parameters
----------
ds : xarray.Dataset
    Dataset to score.
reference_var : str
    Reference variable name.

Returns
-------
dict
    Relative bias scores for each non-reference variable.

### `score_rmse(ds, reference_var, **kwargs)`

Calculate RMSE score for a dataset.

Parameters
----------
ds : xarray.Dataset
    Dataset to score.
reference_var : str
    Reference variable name.

Returns
-------
dict
    RMSE scores for each non-reference variable.

### `score_kge(ds, reference_var, **kwargs)`

Calculate KGE score for a dataset.

Parameters
----------
ds : xarray.Dataset
    Dataset to score.
reference_var : str
    Reference variable name.

Returns
-------
dict
    KGE scores for each non-reference variable.

### `score_contingency(ds, reference_var, threshold, **kwargs)`

Calculate contingency scores for a dataset.

Parameters
----------
ds : xarray.Dataset
    Dataset to score.
reference_var : str
    Reference variable name.
threshold : float or list
    Threshold value(s).

Returns
-------
dict
    Contingency scores for each non-reference variable.

### `score_coeff_var_corr(ds, reference_var, **kwargs)`

Calculate coefficient of variation correlation.

Parameters
----------
ds : xarray.Dataset
    Dataset to score.
reference_var : str
    Reference variable name.

Returns
-------
dict
    CV correlation for each non-reference variable.

Raises
------
TypeError
    If ds is not xarray.Dataset.

### `score_support_size_corr(ds, reference_var, threshold, **kwargs)`

Calculate support size (rain area) correlation.

Parameters
----------
ds : xarray.Dataset
    Dataset to score.
reference_var : str
    Reference variable name.
threshold : float
    Threshold for rain detection.

Returns
-------
dict
    Support size correlation for each non-reference variable.

Raises
------
TypeError
    If ds is not xarray.Dataset.

### `score_spatial_avg_corr(ds, reference_var, **kwargs)`

Calculate spatial average correlation.

Parameters
----------
ds : xarray.Dataset
    Dataset to score.
reference_var : str
    Reference variable name.

Returns
-------
dict
    Spatial average correlation for each non-reference variable.

Raises
------
TypeError
    If ds is not xarray.Dataset.

### `calculate_CV_for_ds(ds, dim=None)`

Calculate coefficient of variation for a dataset.

Parameters
----------
ds : xarray.Dataset
    Dataset to calculate CV for.
dim : list, optional
    Dimensions to calculate over. Default is ['lat', 'lon'].

Returns
-------
xarray.Dataset
    Dataset with CV values.

### `change_deepest_keys(d, key_mapping)`

Replace innermost dictionary keys using a mapping.

Parameters
----------
d : dict
    Nested dictionary.
key_mapping : dict
    Mapping of old keys to new keys.

Returns
-------
dict
    Dictionary with replaced keys.

### `calculate_r2score(a, b, skipna=False)`

Calculate R-squared (coefficient of determination).

Parameters
----------
a : numpy.ndarray
    Observed values.
b : numpy.ndarray
    Simulated values.
skipna : bool, optional
    If True, ignore NaN values. Default is False.

Returns
-------
dict
    Dictionary with 'r2' key.

Examples
--------
>>> r2 = calculate_r2score(obs, sim)

### `score_r2(ds, reference_var, **kwargs)`

Calculate R-squared score for a dataset.

Parameters
----------
ds : xarray.Dataset
    Dataset to score.
reference_var : str
    Reference variable name.

Returns
-------
dict
    R-squared scores for each non-reference variable.

### `score_correlation(ds, reference_var, **kwargs)`

Calculate correlation score for a dataset.

Parameters
----------
ds : xarray.Dataset
    Dataset to score.
reference_var : str
    Reference variable name.

Returns
-------
dict
    Correlation scores for each non-reference variable.
