# pacha.utils.metrics

Statistical metrics module.

This module provides functions for calculating various statistical metrics
for precipitation estimation validation including KGE, RMSE, bias, and
contingency scores.

## Functions

### `kge(a, b)`

Calculate Kling-Gupta Efficiency (KGE) between two arrays.

Parameters
----------
a : numpy.ndarray
    Observed values.
b : numpy.ndarray
    Simulated values.

Returns
-------
float
    Kling-Gupta Efficiency value. Perfect score is 1.

Notes
-----
KGE = 1 - sqrt((r-1)^2 + (alpha-1)^2 + (beta-1)^2)
where r is correlation, alpha is variability ratio, beta is bias ratio.

Examples
--------
>>> obs = np.array([1.0, 2.0, 3.0])
>>> sim = np.array([1.1, 2.1, 2.9])
>>> print(kge(obs, sim))

### `get_val_coord(lon, lat, scan)`

Extract value from gridded data at specified coordinates.

Parameters
----------
lon : float
    Longitude coordinate.
lat : float
    Latitude coordinate.
scan : xarray.Dataset
    2D grid of data with lat/lon coordinates.

Returns
-------
xarray.DataArray
    Value at the specified or nearest grid point.

Examples
--------
>>> val = get_val_coord(-39.5, -5.0, radar_ds)

### `get_coords_station(gauge_meta, station)`

Get coordinates for a station from metadata.

Parameters
----------
gauge_meta : pandas.DataFrame
    DataFrame with station metadata including lat/lon.
station : str or int
    Station identifier.

Returns
-------
lat : float
    Station latitude.
lon : float
    Station longitude.

Examples
--------
>>> lat, lon = get_coords_station(metadata, 'ST001')

### `rad_sat_psnrs(rad, sat)`

Calculate time series of correlations between radar and satellite.

Parameters
----------
rad : xarray.DataArray
    Radar data with time dimension.
sat : xarray.DataArray
    Satellite data with time dimension.

Returns
-------
pandas.DataFrame
    DataFrame with time index and 'psnrs' column containing correlations.

Examples
--------
>>> scores = rad_sat_psnrs(radar_da, satellite_da)

### `corr2_coeff(A, B)`

Calculate row-wise correlation coefficient between two 2D arrays.

Parameters
----------
A : numpy.ndarray
    First 2D array.
B : numpy.ndarray
    Second 2D array.

Returns
-------
numpy.ndarray
    Correlation coefficient matrix.

Examples
--------
>>> corr = corr2_coeff(array1, array2)

### `pearsonr_2D(x, y)`

Compute Pearson correlation where x is 1D and y is 2D.

Parameters
----------
x : numpy.ndarray
    1D array.
y : numpy.ndarray
    2D array.

Returns
-------
numpy.ndarray
    Array of correlation coefficients.

Examples
--------
>>> rho = pearsonr_2D(x_array, y_matrix)

### `psnr(img1, img2)`

Calculate Peak Signal-to-Noise Ratio between two images.

Parameters
----------
img1 : numpy.ndarray
    First image array.
img2 : numpy.ndarray
    Second image array.

Returns
-------
float
    PSNR value in dB.

Examples
--------
>>> psnr_val = psnr(observed, simulated)

### `contingency_dataframe_timewise(observed, simulated, threshold=0, prefix=None)`

Calculate time-wise contingency scores for gridded data.

Parameters
----------
observed : xarray.DataArray
    Observed precipitation data.
simulated : xarray.DataArray
    Simulated/estimated precipitation data.
threshold : float, optional
    Precipitation threshold for detection. Default is 0.
prefix : str, optional
    Prefix for column names. Default is None.

Returns
-------
pandas.DataFrame
    DataFrame with POD, FAR, F_SCORE, and contingency counts.

Examples
--------
>>> cont_df = contingency_dataframe_timewise(obs, sim, threshold=0.5)

### `count_pixels_over_threshold(datasets, threshold, rename_cols=None)`

Count pixels exceeding a threshold for multiple datasets.

Parameters
----------
datasets : list or xarray.Dataset
    Dataset(s) to analyze.
threshold : float
    Threshold value.
rename_cols : list, optional
    New column names for the output.

Returns
-------
pandas.DataFrame
    DataFrame with pixel counts over threshold.

Examples
--------
>>> counts = count_pixels_over_threshold([radar, satellite], 0.5)

### `average_over_domain(datasets, threshold=None, rename_cols=None)`

Calculate domain-average precipitation for multiple datasets.

Parameters
----------
datasets : list or xarray.Dataset
    Dataset(s) to average.
threshold : float, optional
    Only include values above threshold. Default is None (include all).
rename_cols : list, optional
    New column names for the output.

Returns
-------
pandas.DataFrame
    DataFrame with domain-averaged values.

Examples
--------
>>> avg = average_over_domain([radar, satellite], threshold=0.1)

### `calc_rel_bias(ds, char_pcp='radar')`

Calculate relative bias between two variables in a dataset.

Parameters
----------
ds : xarray.Dataset
    Dataset with exactly two variables.
char_pcp : str, optional
    Substring identifying the reference variable. Default is 'radar'.

Returns
-------
dict
    Dictionary with 'relative_bias' key.

Raises
------
ValueError
    If dataset doesn't have exactly two variables.

Examples
--------
>>> bias = calc_rel_bias(ds, char_pcp='radar')

### `calculate_relative_bias(observed, simulated)`

Calculate relative bias between observed and simulated values.

Parameters
----------
observed : numpy.ndarray
    Observed values.
simulated : numpy.ndarray
    Simulated values.

Returns
-------
float
    Relative bias value.

Examples
--------
>>> bias = calculate_relative_bias(obs, sim)

### `calc_pixel_wise_contingency(ds, char_pcp='radar', threshold=2)`

Calculate pixel-wise POD and FAR for given thresholds.

Parameters
----------
ds : xarray.Dataset
    Dataset with exactly two variables.
char_pcp : str, optional
    Substring identifying the reference variable. Default is 'radar'.
threshold : float or list, optional
    Threshold value(s). Default is 2.

Returns
-------
pandas.DataFrame
    DataFrame with POD and FAR indexed by threshold.

Raises
------
ValueError
    If dataset doesn't have exactly two variables.

Examples
--------
>>> cont = calc_pixel_wise_contingency(ds, threshold=[0.5, 1.0, 2.0])

### `calc_area_wise_contingency(ds, char_pcp='radar', threshold=2)`

Calculate area-averaged POD and FAR for given thresholds.

Parameters
----------
ds : xarray.Dataset
    Dataset with exactly two variables.
char_pcp : str, optional
    Substring identifying the reference variable. Default is 'radar'.
threshold : float or list, optional
    Threshold value(s). Default is 2.

Returns
-------
pandas.DataFrame
    DataFrame with POD and FAR indexed by threshold.

Raises
------
ValueError
    If dataset doesn't have exactly two variables.

Examples
--------
>>> cont = calc_area_wise_contingency(ds, threshold=[0.5, 1.0, 2.0])

### `calc_corr_count_above_threshold(ds, threshold=0)`

Calculate correlation of rain support area between two datasets.

Parameters
----------
ds : xarray.Dataset
    Two-variable dataset.
threshold : float or array-like, optional
    Threshold value(s). Default is 0.

Returns
-------
float or list
    Correlation coefficient(s).

Examples
--------
>>> corr = calc_corr_count_above_threshold(ds, threshold=1.0)

### `kge_ds(ds, char_pcp='radar', **kwargs)`

Calculate KGE for a two-variable dataset.

Parameters
----------
ds : xarray.Dataset
    Dataset with exactly two variables.
char_pcp : str, optional
    Substring identifying the reference variable. Default is 'radar'.

Returns
-------
dict
    Dictionary with 'kge' key.

Raises
------
ValueError
    If dataset doesn't have exactly two variables.

Examples
--------
>>> result = kge_ds(ds)
>>> print(result['kge'])

### `calc_contingency(ds, mode='pixel', char_pcp='radar', threshold=2)`

Calculate contingency scores (POD, FAR) for a dataset.

Parameters
----------
ds : xarray.Dataset
    Dataset with exactly two variables.
mode : str, optional
    'pixel' or 'area' averaging. Default is 'pixel'.
char_pcp : str, optional
    Substring identifying the reference variable. Default is 'radar'.
threshold : float or list, optional
    Threshold value(s). Default is 2.

Returns
-------
pandas.DataFrame
    DataFrame with POD and FAR.

Raises
------
ValueError
    If dataset doesn't have exactly two variables.

Examples
--------
>>> cont = calc_contingency(ds, mode='pixel', threshold=[0.5, 1.0])
