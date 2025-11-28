# pacha.L1_processing.radar

Radar L1 processing module.

This module provides functions for Level 1 processing of radar data, including
georeferencing and coordinate transformations for radar sweeps.

## Functions

### `calculate_georeferencing(ds)`

Calculate georeferencing coordinates for an xarray dataset.

Computes geographic coordinates (latitude, longitude, altitude) for radar
data based on range, azimuth, and elevation information.

Parameters
----------
ds : xarray.Dataset
    Input xarray dataset containing radar data with 'range', 'azimuth',
    'elevation', 'altitude', 'longitude', and 'latitude' coordinates.

Returns
-------
xarray.Dataset
    Output xarray dataset with georeferencing coordinates added as
    'lon', 'lat', and 'alt' coordinate arrays.

Examples
--------
>>> ds = load_radar_data("radar_file.nc")
>>> georef_ds = calculate_georeferencing(ds)
>>> print(georef_ds.lon.shape)  # (n_azimuths, n_ranges)

### `cartesian_to_geographic_aeqd(x, y, lon_0, lat_0, R=6370997.0)`

Convert azimuthal equidistant Cartesian coordinates to geographic coordinates.

Transforms a set of Cartesian/Cartographic coordinates (x, y) to
geographic coordinate system (lat, lon) using an azimuthal equidistant
map projection.

The transformation uses the following equations:

.. math::

    lat = \arcsin(\cos(c) * \sin(lat_0) +
                   (y * \sin(c) * \cos(lat_0) / \rho))

    lon = lon_0 + \arctan2(
        x * \sin(c),
        \rho * \cos(lat_0) * \cos(c) - y * \sin(lat_0) * \sin(c))

    \rho = \sqrt(x^2 + y^2)

    c = \rho / R

Parameters
----------
x : array-like
    Cartesian x coordinates in the same units as R, typically meters.
y : array-like
    Cartesian y coordinates in the same units as R, typically meters.
lon_0 : float
    Longitude of the center of the projection, in degrees.
lat_0 : float
    Latitude of the center of the projection, in degrees.
R : float, optional
    Earth radius in the same units as x and y. Default is 6370997.0 meters.

Returns
-------
lon : numpy.ndarray
    Longitude of Cartesian coordinates in degrees.
lat : numpy.ndarray
    Latitude of Cartesian coordinates in degrees.

References
----------
.. [1] Snyder, J. P. Map Projections--A Working Manual. U. S. Geological
    Survey Professional Paper 1395, 1987, pp. 191-202.

Examples
--------
>>> x = np.array([10000, 20000])  # meters
>>> y = np.array([5000, 10000])   # meters
>>> lon, lat = cartesian_to_geographic_aeqd(x, y, -39.0, -5.0)
