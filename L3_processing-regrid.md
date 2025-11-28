# pacha.L3_processing.regrid

Regridding module for L3 processing.

This module provides functions for regridding radar and other geospatial data
onto regular latitude-longitude grids.

## Functions

### `regrid_dataarray(da, resolution=None, lat_grid=None, lon_grid=None)`

Regrid a 2D DataArray to a regular latitude-longitude grid.

Interpolates scattered or irregular data onto a uniform grid using
linear interpolation.

Parameters
----------
da : xarray.DataArray
    Input 2D DataArray with 'lon' and 'lat' coordinates.
resolution : float, optional
    Grid resolution in degrees. If None and lat_grid/lon_grid are None,
    resolution is computed from the data. Default is None.
lat_grid : array-like, optional
    Latitude values for the output grid. Default is None.
lon_grid : array-like, optional
    Longitude values for the output grid. Default is None.

Returns
-------
xarray.DataArray
    Regridded DataArray on the specified regular grid.

Raises
------
TypeError
    If the input DataArray has more than 2 dimensions.

Examples
--------
>>> da = radar_ds['reflectivity']
>>> regridded = regrid_dataarray(da, resolution=0.01)

### `get_naive_resolution_from_radar(ds)`

Estimate grid resolution from radar data based on azimuth spacing.

Computes the median longitude difference between adjacent azimuths
as an estimate of appropriate grid resolution.

Parameters
----------
ds : xarray.DataArray or xarray.Dataset
    Radar data with 'azimuth', 'range', and 'lon' coordinates.

Returns
-------
float
    Estimated grid resolution in degrees.

Examples
--------
>>> resolution = get_naive_resolution_from_radar(radar_da)
>>> print(f"Suggested resolution: {resolution:.4f} degrees")

### `calc_lat_lon_grids_from_radar(ds, resolution)`

Calculate latitude and longitude grids for regridding radar data.

Creates regularly spaced latitude and longitude arrays based on the
bounding box of the input data and the specified resolution.

Parameters
----------
ds : xarray.DataArray or xarray.Dataset
    Input data with 'lon' and 'lat' coordinates.
resolution : float
    Grid resolution in degrees.

Returns
-------
lat_grid : numpy.ndarray
    Array of latitude values for the output grid.
lon_grid : numpy.ndarray
    Array of longitude values for the output grid.

Examples
--------
>>> lat_grid, lon_grid = calc_lat_lon_grids_from_radar(radar_ds, 0.01)
