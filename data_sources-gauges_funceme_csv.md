# pacha.data_sources.gauges_funceme_csv

FUNCEME gauge data readers.

This module provides functions for reading and processing rain gauge data
from FUNCEME (Fundação Cearense de Meteorologia e Recursos Hídricos) CSV files.

## Functions

### `read_csv_with_comments(file_path, comment_char, kwargs_pd)`

Read CSV file extracting only comment lines.

Reads lines that start with the comment character and parses them
as CSV data.

Parameters
----------
file_path : str
    Path to the CSV file.
comment_char : str
    Character that indicates a comment line (e.g., '#').
kwargs_pd : dict
    Additional keyword arguments passed to pandas.read_csv.

Returns
-------
pandas.DataFrame
    DataFrame containing the parsed comment lines.

Examples
--------
>>> df = read_csv_with_comments("data.csv", '#', {'sep': ':'})

### `parse_numeric_columns(df)`

Convert columns to numeric type where possible.

Attempts to convert each column in the DataFrame to numeric type.
Columns that cannot be converted are left unchanged.

Parameters
----------
df : pandas.DataFrame
    Input DataFrame with potentially mixed types.

Returns
-------
pandas.DataFrame
    DataFrame with numeric columns converted.

Examples
--------
>>> df = pd.DataFrame({'a': ['1', '2'], 'b': ['x', 'y']})
>>> df = parse_numeric_columns(df)
>>> print(df.dtypes)

### `read_data_metadata_from_csv_funceme(path)`

Read data and metadata from a FUNCEME gauge CSV file.

Parses the FUNCEME CSV format which contains metadata in comment lines
and time series data in the main body.

Parameters
----------
path : str
    Path to the CSV file.

Returns
-------
df_data : pandas.DataFrame
    Data DataFrame with time-indexed precipitation data.
df_metadata : pandas.DataFrame
    Metadata DataFrame with station information.

Notes
-----
The function handles timezone conversion from 'America/Sao_Paulo' to UTC
for sub-daily data.

Examples
--------
>>> data, metadata = read_data_metadata_from_csv_funceme("gauge_data.csv")
>>> print(metadata.columns)

### `get_timedelta_string(delta)`

Convert a timedelta to a human-readable string.

Parameters
----------
delta : pandas.Timedelta
    Time delta to convert.

Returns
-------
str
    String representation (e.g., '1DAY', '6HOUR', '15MIN').

Examples
--------
>>> get_timedelta_string(pd.Timedelta(hours=6))
'6HOUR'

### `get_file_paths(directory)`

Recursively get all CSV file paths from a directory.

Parameters
----------
directory : str
    Root directory to search.

Returns
-------
list
    Sorted list of CSV file paths.

Examples
--------
>>> paths = get_file_paths("/data/gauges")
>>> print(len(paths))

### `get_unique_files(fpaths)`

Filter file paths to keep only unique files based on name and size.

Parameters
----------
fpaths : list
    List of file paths.

Returns
-------
pandas.DataFrame
    DataFrame with unique file paths, names, and sizes.

Examples
--------
>>> unique = get_unique_files(["/data/file1.csv", "/data/file2.csv"])

### `process_data_file(path)`

Process a single FUNCEME data file.

Parameters
----------
path : str
    Path to the CSV file.

Returns
-------
nid : str or None
    Station ID, or None if processing failed.
df_data : pandas.DataFrame or None
    Processed data, or None if processing failed.
df_metadata : pandas.DataFrame or None
    Processed metadata, or None if processing failed.

Examples
--------
>>> nid, data, meta = process_data_file("station_001.csv")

### `process_files(df_paths)`

Process multiple FUNCEME data files.

Parameters
----------
df_paths : pandas.DataFrame
    DataFrame with 'paths' column containing file paths.

Returns
-------
dfs_data : dict
    Dictionary mapping station IDs to data DataFrames.
df_metadata_full : pandas.DataFrame
    Combined metadata for all stations.

Examples
--------
>>> data_dict, metadata = process_files(unique_files_df)

### `organize_data_by_step_lengths(df_metadata_full, dfs_data)`

Organize data by timestep lengths.

Groups data by their temporal resolution (e.g., 6MIN, 1HOUR, 1DAY).

Parameters
----------
df_metadata_full : pandas.DataFrame
    Combined metadata for all stations.
dfs_data : dict
    Dictionary mapping station IDs to data DataFrames.

Returns
-------
dict
    Dictionary with timestep strings as keys and dictionaries
    containing 'timedelta', 'df_metadata', and 'df_data' as values.

Examples
--------
>>> organized = organize_data_by_step_lengths(metadata, data_dict)
>>> print(organized.keys())  # ['6MIN', '1HOUR']

### `process_funceme_csv_files(dir_path)`

Process all FUNCEME CSV files in a directory.

Main entry point for processing FUNCEME gauge data. Reads all CSV files,
extracts metadata and data, and organizes by timestep length.

Parameters
----------
dir_path : str
    Path to directory containing FUNCEME CSV files.

Returns
-------
dict
    Dictionary organized by timestep lengths, each containing
    'timedelta', 'df_metadata', and 'df_data'.

Examples
--------
>>> result = process_funceme_csv_files("/data/funceme_gauges")
>>> hourly_data = result['1HOUR']['df_data']

### `save_funceme_csvs_to_organized_csvs(organized_by_step_lengths, out_dir, prefix, suffix)`

Save organized FUNCEME data to CSV files.

Saves data and metadata to separate CSV files for each timestep length.

Parameters
----------
organized_by_step_lengths : dict
    Dictionary organized by timestep lengths (from process_funceme_csv_files).
out_dir : str
    Output directory path.
prefix : str
    Prefix for output filenames.
suffix : str
    Suffix for output filenames (including extension).

Examples
--------
>>> save_funceme_csvs_to_organized_csvs(organized, "/output", "funceme", ".csv")
