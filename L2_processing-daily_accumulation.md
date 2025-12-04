# pacha.L2_processing.daily_accumulation

Daily precipitation accumulation pipeline.

This module provides a modular, verifiable, and script-friendly pipeline for
computing daily precipitation accumulation from half-hourly and hourly rain
intensity estimates.

The pipeline consists of the following steps:
1. Load and normalize dataset
2. Check timestep completeness
3. Gap fill/interpolate missing data
4. Calculate daily accumulation
5. Save output with metadata provenance

Supported Products
------------------
- IMERG: 30-minute temporal resolution (48 timesteps/day)
- GSMaP: 1-hour temporal resolution (24 timesteps/day)
- Radar: Variable resolution (typically 10-minute)

Example Usage
-------------
>>> from pacha.L2_processing.daily_accumulation import (
...     DailyAccumulationPipeline,
...     compute_daily_accumulation
... )
>>>
>>> # Simple usage with compute function
>>> daily_accum = compute_daily_accumulation(
...     input_path='/data/imerg/',
...     product_type='imerg',
...     date='2023-01-15',
...     output_path='/data/output/daily_2023-01-15.nc'
... )
>>>
>>> # Or use the pipeline class for more control
>>> pipeline = DailyAccumulationPipeline(
...     product_type='imerg',
...     input_path='/data/imerg/',
...     output_path='/data/output/'
... )
>>> pipeline.process_date_range('2023-01-01', '2023-01-31')

## Classes

### `DailyAccumulationPipeline`

Pipeline class for computing daily precipitation accumulation.

This class provides an object-oriented interface for processing
precipitation data over date ranges with consistent settings.

Parameters
----------
product_type : str
    Type of precipitation product ('imerg', 'gsmap', or 'radar').
input_path : str
    Path to the directory containing input data files.
output_path : str, optional
    Path to output directory. If None, outputs to current directory.
precip_variable : str, optional
    Name of the precipitation variable.
gap_fill_method : str, optional
    Gap filling method. Default is 'linear'.
max_gap_hours : float, optional
    Maximum gap size to interpolate.
max_missing_fraction : float, optional
    Maximum fraction of missing timesteps allowed.
min_valid_fraction : float, optional
    Minimum valid fraction for daily accumulation.
log_level : int, optional
    Logging level. Default is logging.INFO.

Attributes
----------
config : dict
    Product configuration settings.
processing_log : list
    Log of processed dates and their status.

Examples
--------
>>> pipeline = DailyAccumulationPipeline(
...     product_type='imerg',
...     input_path='/data/imerg/',
...     output_path='/data/output/'
... )
>>> results = pipeline.process_date_range('2023-01-01', '2023-01-31')
>>> pipeline.print_summary()

#### Methods

##### `__init__(self, product_type, input_path, output_path=None, precip_variable=None, gap_fill_method='linear', max_gap_hours=None, max_missing_fraction=0.2, min_valid_fraction=0.5, log_level=...)`


##### `process_date(self, date)`

Process a single date.

Parameters
----------
date : str
    Date string in 'YYYY-MM-DD' format.

Returns
-------
xr.Dataset or None
    Daily accumulation dataset, or None if processing failed.

##### `process_date_range(self, start_date, end_date, skip_existing=True)`

Process a range of dates.

Parameters
----------
start_date : str
    Start date in 'YYYY-MM-DD' format.
end_date : str
    End date in 'YYYY-MM-DD' format (inclusive).
skip_existing : bool, optional
    Whether to skip dates with existing output files. Default is True.

Returns
-------
dict
    Dictionary mapping dates to their result datasets.

##### `print_summary(self)`

Print processing summary.

##### `get_processing_log(self)`

Get processing log as DataFrame.

Returns
-------
pd.DataFrame
    DataFrame with processing log entries.

## Functions

### `load_dataset(input_path, product_type, date, precip_variable=None, filepaths_df=None)`

Load and normalize a precipitation dataset for a given date.

This function loads data files for the specified date using existing
PACHA loaders and normalizes the dataset to ensure consistent time
coordinates and dimension ordering.

Parameters
----------
input_path : str
    Path to the directory containing input data files.
product_type : str
    Type of precipitation product. One of 'imerg', 'gsmap', or 'radar'.
date : str
    Date string in 'YYYY-MM-DD' format.
precip_variable : str, optional
    Name of the precipitation variable in the dataset. If None, uses
    the default for the product type.
filepaths_df : pd.DataFrame, optional
    Pre-built file catalog DataFrame from get_df_dates_filepaths.
    If None, builds catalog automatically.

Returns
-------
xr.Dataset
    Normalized dataset with precipitation data for the specified date.

Raises
------
ValueError
    If product_type is not recognized.
FileNotFoundError
    If no data files are found for the specified date.

Examples
--------
>>> ds = load_dataset('/data/imerg/', 'imerg', '2023-01-15')
>>> print(ds)

### `normalize_dataset(ds, product_type)`

Normalize a dataset to ensure consistent structure.

Uses the existing normalize_geospatial_ds function from L1 processing
to ensure consistent time coordinates and dimension ordering (time, lat, lon).

Parameters
----------
ds : xr.Dataset
    Input dataset to normalize.
product_type : str
    Type of precipitation product.

Returns
-------
xr.Dataset
    Normalized dataset.

Examples
--------
>>> ds = xr.open_dataset('data.nc')
>>> ds_norm = normalize_dataset(ds, 'imerg')

### `check_timestep_completeness(ds, product_type, date, max_missing_fraction=0.2)`

Check if dataset has expected number of timesteps for the day.

Verifies that the dataset contains the expected number of timesteps
based on the product type's temporal resolution.

Parameters
----------
ds : xr.Dataset
    Input dataset to check.
product_type : str
    Type of precipitation product.
date : str
    Date string in 'YYYY-MM-DD' format.
max_missing_fraction : float, optional
    Maximum fraction of missing timesteps allowed (0 to 1). Default is 0.2.

Returns
-------
is_complete : bool
    True if dataset meets completeness criteria.
report : dict
    Dictionary containing completeness report with keys:
    - expected_timesteps: int
    - actual_timesteps: int
    - missing_timesteps: int
    - missing_fraction: float
    - missing_times: list of datetime

Examples
--------
>>> ds = load_dataset('/data/imerg/', 'imerg', '2023-01-15')
>>> is_complete, report = check_timestep_completeness(ds, 'imerg', '2023-01-15')
>>> print(f"Missing: {report['missing_fraction']:.1%}")

### `gap_fill(ds, product_type, date, method='linear', max_gap_hours=None, fill_value=0.0)`

Fill temporal gaps in the precipitation dataset.

Interpolates or fills missing timesteps based on the specified method.
Handles edge cases where missing data is at the first or last timestep.

Parameters
----------
ds : xr.Dataset
    Input dataset with potential gaps.
product_type : str
    Type of precipitation product.
date : str
    Date string in 'YYYY-MM-DD' format.
method : str, optional
    Interpolation method. One of:
    - 'linear': Linear interpolation (default)
    - 'nearest': Nearest neighbor
    - 'zero': Fill with zeros
    - 'previous': Forward fill with previous value
max_gap_hours : float, optional
    Maximum gap size (in hours) to interpolate. Larger gaps are filled
    with fill_value. If None, uses 2x temporal resolution.
fill_value : float, optional
    Value to use for gaps larger than max_gap_hours. Default is 0.0.

Returns
-------
xr.Dataset
    Dataset with gaps filled, including 'gap_filled' attribute.

Notes
-----
The output dataset includes a 'gap_filled_mask' variable indicating
which timesteps were filled.

Edge cases handled:
- Missing first timestep: Uses backward fill or fill_value
- Missing last timestep: Uses forward fill or fill_value
- Large gaps at boundaries: Filled with fill_value

Examples
--------
>>> ds = load_dataset('/data/imerg/', 'imerg', '2023-01-15')
>>> ds_filled = gap_fill(ds, 'imerg', '2023-01-15', method='linear')

### `calculate_daily_accumulation(ds, product_type, precip_variable=None, min_valid_fraction=0.5)`

Calculate daily precipitation accumulation from rain intensity data.

Converts rain rate (mm/hr) to daily accumulation (mm/day) by integrating
over the time dimension.

Parameters
----------
ds : xr.Dataset
    Input dataset with precipitation rate data.
product_type : str
    Type of precipitation product.
precip_variable : str, optional
    Name of the precipitation variable. If None, uses default for product.
min_valid_fraction : float, optional
    Minimum fraction of valid (non-NaN) timesteps required for a valid
    daily accumulation. Default is 0.5.

Returns
-------
xr.Dataset
    Dataset with daily precipitation accumulation variable.
    Includes 'daily_precipitation' variable in mm/day.

Notes
-----
The calculation assumes precipitation values are in mm/hr (rain rate).
For instantaneous rain rate, the accumulation is:
    daily_accum = sum(rain_rate * temporal_resolution_hours)

Examples
--------
>>> ds = load_dataset('/data/imerg/', 'imerg', '2023-01-15')
>>> ds = gap_fill(ds, 'imerg', '2023-01-15')
>>> daily = calculate_daily_accumulation(ds, 'imerg')

### `save_output(ds, output_path, encoding=None, overwrite=True)`

Save dataset to NetCDF file with proper metadata.

Parameters
----------
ds : xr.Dataset
    Dataset to save.
output_path : str
    Output file path. Should end with '.nc' or '.nc4'.
encoding : dict, optional
    Variable encoding settings. If None, uses defaults with compression.
overwrite : bool, optional
    Whether to overwrite existing file. Default is True.

Returns
-------
str
    Path to saved file.

Raises
------
FileExistsError
    If file exists and overwrite is False.

Examples
--------
>>> ds = calculate_daily_accumulation(ds_filled, 'imerg')
>>> save_output(ds, '/data/output/daily_2023-01-15.nc')

### `compute_daily_accumulation(input_path, product_type, date, output_path=None, precip_variable=None, gap_fill_method='linear', max_gap_hours=None, max_missing_fraction=0.2, min_valid_fraction=0.5, save_result=True)`

Compute daily precipitation accumulation for a single date.

This is the main convenience function that executes the complete pipeline:
load -> check completeness -> gap fill -> accumulate -> save.

Parameters
----------
input_path : str
    Path to the directory containing input data files.
product_type : str
    Type of precipitation product ('imerg', 'gsmap', or 'radar').
date : str
    Date string in 'YYYY-MM-DD' format.
output_path : str, optional
    Output file path. If None and save_result is True, auto-generates path.
precip_variable : str, optional
    Name of the precipitation variable. Uses product default if None.
gap_fill_method : str, optional
    Gap filling method. Default is 'linear'.
max_gap_hours : float, optional
    Maximum gap size to interpolate.
max_missing_fraction : float, optional
    Maximum fraction of missing timesteps allowed. Default is 0.2.
min_valid_fraction : float, optional
    Minimum valid fraction for daily accumulation. Default is 0.5.
save_result : bool, optional
    Whether to save the result to file. Default is True.

Returns
-------
xr.Dataset
    Daily accumulation dataset.

Raises
------
ValueError
    If completeness check fails and too much data is missing.

Examples
--------
>>> daily = compute_daily_accumulation(
...     input_path='/data/imerg/',
...     product_type='imerg',
...     date='2023-01-15',
...     output_path='/data/output/daily_2023-01-15.nc'
... )
