# pacha.data_sources.gauges_meteofrance

Météo-France gauge data readers.

This module provides functions for reading and processing rain gauge data
from Météo-France data and HTML files.

## Functions

### `process_data_files(dir_path)`

Process all data files from the specified directory.

Reads and processes .data files containing meteorological observations.

Parameters
----------
dir_path : str
    Path to the directory containing the data files.

Returns
-------
list
    List of dictionaries containing the processed meteorological fields.

Examples
--------
>>> met_fields = process_data_files("/data/meteofrance")

### `get_data_paths(dir_path)`

Get paths of .data files from the specified directory.

Parameters
----------
dir_path : str
    Path to the directory containing the data files.

Returns
-------
list
    List of data file paths.

Examples
--------
>>> paths = get_data_paths("/data/meteofrance")

### `get_html_paths(dir_path)`

Get paths of .html files from the specified directory.

Parameters
----------
dir_path : str
    Path to the directory containing the HTML files.

Returns
-------
list
    List of HTML file paths.

Examples
--------
>>> paths = get_html_paths("/data/meteofrance")

### `process_data_file(data_path)`

Process a single Météo-France data file.

Reads and parses precipitation data from a semicolon-separated file.

Parameters
----------
data_path : str
    Path to the data file.

Returns
-------
dict
    Dictionary containing the processed meteorological fields present
    in the data file. Keys are field names from valid_acronyms values.

Examples
--------
>>> fields = process_data_file("/data/precipitation.data")

### `find_measured_field(data)`

Find the field indicating the measured variable from the data.

Parameters
----------
data : pandas.DataFrame
    DataFrame containing the data.

Returns
-------
str
    Field name of the measured variable (one of valid_acronyms keys).

Raises
------
ValueError
    If no valid measured field is found in the data.

Examples
--------
>>> field = find_measured_field(df)
>>> print(field)  # 'RR1'

### `parse_field(field, met_field)`

Parse a specific meteorological field from the met_fields data.

Concatenates and sorts data for a specific field, handling timezone
conversion where appropriate.

Parameters
----------
field : str
    Name of the meteorological field to parse.
met_field : list
    List of dictionaries containing the processed meteorological fields.

Returns
-------
pandas.DataFrame
    Parsed meteorological field in UTC (except for daily data).

Examples
--------
>>> hourly_precip = parse_field('ACC_PRECIPITATION_1HOUR', met_fields)

### `parse_met_fields(met_fields)`

Parse all meteorological fields from the met_fields data.

Parameters
----------
met_fields : list
    List of dictionaries containing the processed meteorological fields.

Returns
-------
dict
    Dictionary of parsed meteorological fields.

Examples
--------
>>> parsed = parse_met_fields(met_fields)
>>> hourly_data = parsed['ACC_PRECIPITATION_1HOUR']

### `process_html_file(path)`

Process a single HTML file containing station metadata.

Extracts station information including coordinates from HTML tables.

Parameters
----------
path : str
    Path to the HTML file.

Returns
-------
pandas.DataFrame
    DataFrame containing station metadata with columns:
    'id', 'name', 'lat', 'lon', 'altitude'.

Examples
--------
>>> metadata = process_html_file("/data/stations.html")

### `process_html_files(dir_path)`

Process all HTML files in a directory containing station metadata.

Parameters
----------
dir_path : str
    Path to the directory containing HTML files.

Returns
-------
pandas.DataFrame
    Combined metadata for all stations, indexed by station ID.

Examples
--------
>>> all_metadata = process_html_files("/data/meteofrance")

### `process_meteofrance_data_html_files(dir_path)`

Process all Météo-France data and HTML files in a directory.

Main entry point for processing Météo-France gauge data.

Parameters
----------
dir_path : str
    Path to the directory containing data and HTML files.

Returns
-------
parsed_met_fields : dict
    Dictionary of parsed meteorological fields.
metadata : pandas.DataFrame
    Station metadata.

Examples
--------
>>> data, metadata = process_meteofrance_data_html_files("/data/meteofrance")

### `save_parsed_fields(parsed_fields, metadata, out_dir)`

Save parsed fields and metadata to CSV files.

Parameters
----------
parsed_fields : dict
    Dictionary of parsed meteorological fields.
metadata : pandas.DataFrame
    Station metadata.
out_dir : str
    Directory path to save the files.

Examples
--------
>>> save_parsed_fields(parsed_data, metadata, "/output/meteofrance")
