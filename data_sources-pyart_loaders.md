# pacha.data_sources.pyart_loaders

Py-ART radar data loaders.

This module provides functions for loading radar data using the Py-ART library.

## Functions

### `open_mf_pyart_dataset(fpaths, elevation)`

Open multiple radar files using Py-ART and combine into a dataset.

Loads multiple radar files, extracts a specific sweep, and concatenates
them into a single xarray Dataset.

Parameters
----------
fpaths : list
    List of file paths to radar files.
elevation : int
    Sweep number (elevation index) to extract.

Returns
-------
xarray.Dataset
    Combined dataset with all time steps.

Examples
--------
>>> ds = open_mf_pyart_dataset(["radar1.nc", "radar2.nc"], elevation=0)

### `extract_sweep_from_pyart_radar(radar, sweep_number)`

Extract a single sweep from a Py-ART radar object as an xarray Dataset.

Converts Py-ART radar data to xarray format with proper coordinates
and metadata.

Parameters
----------
radar : pyart.core.Radar
    Py-ART Radar object.
sweep_number : int
    Index of the sweep to extract.

Returns
-------
xarray.Dataset
    Dataset containing the sweep data with coordinates:
    'azimuth', 'range', 'elevation', 'rtime', 'time', 'longitude',
    'latitude', 'altitude'.

Examples
--------
>>> radar = pyart.io.read("radar_file.nc")
>>> ds = extract_sweep_from_pyart_radar(radar, 0)

### `determine_need_normalization(ds_list)`

Determine if range normalization is needed across datasets.

Checks if datasets have different range dimensions that would
require interpolation before concatenation.

Parameters
----------
ds_list : list
    List of xarray Datasets.

Returns
-------
bool
    True if normalization is needed, False otherwise.

Examples
--------
>>> needs_norm = determine_need_normalization([ds1, ds2])

### `normalize_range_wise(ds_list)`

Normalize range dimensions across multiple datasets.

Interpolates all datasets to have the same range coordinates,
using the smallest range array as the target.

Parameters
----------
ds_list : list
    List of xarray Datasets with potentially different range coordinates.

Returns
-------
list
    List of xarray Datasets with normalized range coordinates.

Warns
-----
UserWarning
    When range interpolation is being performed.

Examples
--------
>>> normalized = normalize_range_wise([ds1, ds2])
