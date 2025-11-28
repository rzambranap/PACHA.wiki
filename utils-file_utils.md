# pacha.utils.file_utils

File utilities module.

This module provides utility functions for handling file paths and parsing
datetime information from filenames.

## Functions

### `get_df_dates_filepaths(directory_path, date_char_st=None, date_char_nd=None, date_format=None)`

Create a DataFrame mapping file paths to their corresponding datetimes.

Walks through a directory and extracts datetime information from filenames,
creating an indexed DataFrame for easy time-based file selection.

Parameters
----------
directory_path : str
    Directory to map out. Best used with absolute paths.
date_char_st : int, optional
    Starting character position of date in filename.
date_char_nd : int, optional
    Ending character position of date in filename.
date_format : str, optional
    Date format string following datetime conventions.

Returns
-------
pandas.DataFrame
    DataFrame with 'paths' column, indexed by datetime.

Notes
-----
If date_char_st, date_char_nd, and date_format are not provided,
the function attempts to auto-detect the datetime format based on
filename patterns.

Examples
--------
>>> files = get_df_dates_filepaths("/data/radar")
>>> daily_files = files.loc["2023-01-01"]

### `get_dt_parser(fname)`

Get appropriate datetime parser based on filename pattern.

Parameters
----------
fname : str
    Filename to analyze.

Returns
-------
callable
    Parser function for the detected file type.

Raises
------
ValueError
    If filename doesn't match any known patterns.

Examples
--------
>>> parser = get_dt_parser("IMERG_20230101_0000.nc")
>>> dt = parser("IMERG_20230101_0000.nc")

### `get_imerg_datetime(fname)`

Extract datetime from IMERG filename.

Parameters
----------
fname : str
    IMERG filename.

Returns
-------
pandas.Timestamp
    Parsed datetime.

Examples
--------
>>> dt = get_imerg_datetime("IMERG.20230101.0000.nc")

### `get_gsmap_datetime(fname)`

Extract datetime from GSMaP filename.

Parameters
----------
fname : str
    GSMaP filename.

Returns
-------
pandas.Timestamp
    Parsed datetime.

Examples
--------
>>> dt = get_gsmap_datetime("gsmap.20230101.0000.dat.gz")

### `get_romuald_datetime(fname)`

Extract datetime from Romuald radar filename.

Parameters
----------
fname : str
    Romuald radar filename.

Returns
-------
pandas.Timestamp
    Parsed datetime.

Examples
--------
>>> dt = get_romuald_datetime("Romuald_20230101120000_scan.nc")

### `get_funrad_datetime(fname)`

Extract datetime from Funceme radar filename.

Parameters
----------
fname : str
    Funceme radar filename.

Returns
-------
pandas.Timestamp
    Parsed datetime.

Examples
--------
>>> dt = get_funrad_datetime("230101120000.RAW")

### `get_recrad_datetime(fname)`

Extract datetime from Recife radar filename.

Parameters
----------
fname : str
    Recife radar filename.

Returns
-------
pandas.Timestamp
    Parsed datetime.

Examples
--------
>>> dt = get_recrad_datetime("202301011200.vol")

### `get_generalized_datetime(fname)`

Extract datetime from generalized L1/L2 filename format.

Parameters
----------
fname : str
    L1 or L2 data filename.

Returns
-------
pandas.Timestamp
    Parsed datetime.

Examples
--------
>>> dt = get_generalized_datetime("L1_radar_S20230101T1200.nc")

### `get_fpaths_from_dir(dirpath)`

Get all file paths from a directory recursively.

Parameters
----------
dirpath : str
    Directory path to search.

Returns
-------
list
    List of file paths.

Examples
--------
>>> paths = get_fpaths_from_dir("/data/radar")
