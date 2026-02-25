# pacha.merging.spp_correction

Satellite Precipitation Product (SPP) correction module.

This module implements a clustered quantile matching correction workflow
for satellite precipitation products, based on the spp_correction notebook.
The approach uses KMeans clustering to group time steps by precipitation
regime, then applies quantile matching correction parameters per cluster.

## Classes

### `ClusteredCorrector`

Clustered quantile matching corrector for satellite precipitation products.

Implements a correction workflow where time steps are grouped into clusters
by precipitation regime (using KMeans on spatial statistics), and each
cluster receives its own quantile matching correction parameters.

Parameters
----------
fuser_params : dict, optional
    Parameters for the Fuser instance. Must include 'method'.
    Defaults to quantile_matching_by_parts with land/sea separation.
n_clusters : int, optional
    Number of KMeans clusters. Default is 4.
random_state : int, optional
    Random seed for KMeans reproducibility. Default is 12.

Attributes
----------
fuser_params : dict
    Stored fuser configuration.
n_clusters : int
    Number of clusters.
random_state : int
    KMeans random seed.
fuser : Fuser
    Quantile matching fuser instance.
kmeans : sklearn.cluster.KMeans or None
    Trained KMeans model (None until fit is called).
params_by_label : dict or None
    Correction parameters per cluster label (None until fit is called).

Examples
--------
>>> corrector = ClusteredCorrector(n_clusters=4)
>>> corrector.fit(train_ds, target_variable='imerg_v7')
>>> corrected_ds = corrector.apply(new_ds, target_variable='precipitation')
>>> corrector.save('my_corrector.pkl')
>>> loaded = ClusteredCorrector.load('my_corrector.pkl')

#### Methods

##### `__init__(self, fuser_params=None, n_clusters=4, random_state=12)`

Initialize the ClusteredCorrector.

##### `fit(self, ds, target_variable)`

Train KMeans classifier and compute per-cluster correction parameters.

Parameters
----------
ds : xarray.Dataset
    Training dataset containing both the satellite variable and the
    reference variable (as required by the Fuser).
target_variable : str
    Name of the variable to use for clustering feature extraction.

Returns
-------
self
    Returns self to allow method chaining.

Examples
--------
>>> corrector.fit(train_ds, target_variable='imerg_v7')

##### `apply(self, ds, target_variable, nsubdivisions=2)`

Apply the trained correction to a dataset.

The dataset is optionally subdivided spatially before applying the
per-cluster correction, then merged back.

Parameters
----------
ds : xarray.Dataset
    Dataset to correct. Must contain the target variable.
target_variable : str
    Name of the variable to use for clustering feature extraction.
nsubdivisions : int, optional
    Number of spatial subdivisions along each axis. Default is 2
    (producing a 2x2 spatial grid). Use 1 for no subdivision.

Returns
-------
xarray.Dataset
    Corrected dataset with corrected values replacing the original.

Raises
------
RuntimeError
    If the corrector has not been fitted yet.

Examples
--------
>>> corrected = corrector.apply(new_ds, target_variable='precipitation')

##### `save(self, filepath)`

Save the corrector (KMeans model + correction parameters) to a pickle file.

Parameters
----------
filepath : str
    Path to save the pickle file.

Examples
--------
>>> corrector.save('my_corrector.pkl')

##### `load(cls, filepath)`

Load a corrector from a pickle file.

Parameters
----------
filepath : str
    Path to the pickle file.

Returns
-------
ClusteredCorrector
    Loaded corrector instance.

Examples
--------
>>> corrector = ClusteredCorrector.load('my_corrector.pkl')

##### `save_params(self, filepath)`

Save the correction parameters to a JSON file.

Saves only the numeric correction parameters (offsets and polynomial
coefficients) without the function reference, making the file
human-readable and portable.

Parameters
----------
filepath : str
    Path to save the JSON file.

Raises
------
RuntimeError
    If the corrector has not been fitted yet.

Examples
--------
>>> corrector.save_params('correction_params.json')

##### `load_params(cls, filepath, func=None)`

Load correction parameters from a JSON file.

Parameters
----------
filepath : str
    Path to the JSON file produced by save_params.
func : callable, optional
    Correction function to attach to each parameter set.
    Defaults to _default_correction_func if not provided.

Returns
-------
dict
    Parameters dictionary with the same structure as params_by_label,
    including the function reference.

Examples
--------
>>> params = ClusteredCorrector.load_params('correction_params.json')

## Functions

### `calculate_features_for_clustering(x, threshold=1.5)`

Calculate statistical features for KMeans clustering.

Computes spatial statistics (mean, support fraction, standard deviation,
coefficient of variation) for each time step in the dataset.

Parameters
----------
x : xarray.Dataset or xarray.DataArray
    Input dataset or data array with at least 'lat', 'lon', and 'time' dims.
threshold : float, optional
    Precipitation threshold used to compute support fraction. Default is 1.5.

Returns
-------
dict
    Dictionary mapping variable names to DataFrames with columns
    ['spm', 'sup', 'std', 'cvr'] indexed by time.

Raises
------
TypeError
    If x is not an xarray.Dataset or xarray.DataArray.
TypeError
    If required dimensions 'lat' and 'lon' are not present.

Examples
--------
>>> features = calculate_features_for_clustering(ds)
>>> features_df = features['imerg_v7'].dropna()

### `subdivide_dataset(ds, nsubdivisions)`

Subdivide a dataset into nsubdivisions x nsubdivisions equal spatial parts.

Parameters
----------
ds : xarray.Dataset
    Input dataset with 'lat' and 'lon' coordinates.
nsubdivisions : int
    Number of subdivisions along each spatial dimension.

Returns
-------
list of xarray.Dataset
    List of spatially subdivided datasets. The list has
    nsubdivisions**2 elements ordered row-by-row (lat first, then lon).

Examples
--------
>>> parts = subdivide_dataset(ds, 2)
>>> len(parts)
4
