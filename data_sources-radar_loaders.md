# pacha.data_sources.radar_loaders

Radar data loaders using xradar.

This module provides functions for loading radar data from various formats
using the xradar library.

## Functions

### `open_mf_ceara_dataset(fpaths, elevation)`

Open multiple Ceará radar files and combine into a dataset.

Loads IRIS format radar files from Ceará, Brazil.

Parameters
----------
fpaths : str or list
    Single file path or list of file paths to radar files.
elevation : int
    Sweep number (elevation index) to extract.

Returns
-------
xarray.Dataset
    Combined dataset with all time steps and radar coordinates.

Notes
-----
Hardcoded coordinates for Ceará radar site are applied.

Examples
--------
>>> ds = open_mf_ceara_dataset(["/data/radar1.nc"], elevation=0)

### `open_mf_guyane_dataset(fpaths, elevation)`

Open multiple French Guiana radar files and combine into a dataset.

Loads GAMIC format radar files from French Guiana.

Parameters
----------
fpaths : str or list
    Single file path or list of file paths to radar files.
elevation : int
    Sweep number (elevation index) to extract.

Returns
-------
xarray.Dataset
    Combined dataset with all time steps.

Examples
--------
>>> ds = open_mf_guyane_dataset(["/data/radar1.h5"], elevation=0)

### `open_mf_pernambuco_dataset(fpaths, elevation)`

Open multiple Pernambuco radar files and combine into a dataset.

Loads Rainbow format radar files from Pernambuco, Brazil. Handles
files with multiple sweeps at the same time step.

Parameters
----------
fpaths : str or list
    Single file path or list of file paths to radar files.
elevation : int
    Sweep number (elevation index) to extract.

Returns
-------
xarray.Dataset
    Combined dataset with all time steps.

Notes
-----
Timestamps are extracted from filenames in format 'YYYYMMDDHHmm'.

Examples
--------
>>> ds = open_mf_pernambuco_dataset(["/data/202301011200.vol"], elevation=0)
