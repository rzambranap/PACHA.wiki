# pacha.utils.instruments

Instrument classes and utilities.

This module provides classes for representing different precipitation
measurement instruments including gauges, radars, and satellite products.

## Classes

### `Gauges`

Class representing a rain gauge network.

Parameters
----------
data_path : str
    Path to CSV file containing gauge data.
meta_path : str
    Path to CSV file containing gauge metadata.

Attributes
----------
data : pandas.DataFrame
    Time-indexed DataFrame with gauge measurements.
metadata : pandas.DataFrame
    DataFrame with station metadata (lat, lon, etc.).

Examples
--------
>>> gauges = Gauges("/data/gauges.csv", "/data/gauge_metadata.csv")
>>> gauges.calc_distance_to_point((-5.0, -39.0))

#### Methods

##### `__init__(self, data_path, meta_path)`

Initialize gauge network from data and metadata files.

##### `calc_distance_to_point(self, point, return_df=False)`

Calculate distances from all gauges to a reference point.

Parameters
----------
point : tuple
    (lat, lon) coordinates of the reference point.
return_df : bool, optional
    If True, return the updated metadata DataFrame. Default is False.

Returns
-------
pandas.DataFrame or None
    Updated metadata if return_df is True, otherwise None.

Raises
------
ValueError
    If point is not a tuple.

Examples
--------
>>> gauges.calc_distance_to_point((-5.0, -39.0))
>>> print(gauges.metadata['distance_to_point'])

##### `get_coords_station(self, station)`

Get coordinates for a specific station.

Parameters
----------
station : str or int
    Station identifier.

Returns
-------
tuple
    (longitude, latitude) of the station.

Examples
--------
>>> lon, lat = gauges.get_coords_station('ST001')

### `Radar`

Class representing a weather radar.

Parameters
----------
region : str
    Region identifier for the radar.
name : str
    Name of the radar.

Attributes
----------
region : str
    Region identifier.
name : str
    Radar name.
l0_catalog, l1_catalog, l2_catalog : pandas.DataFrame
    Data catalogs for different processing levels (set via build_catalog).

Examples
--------
>>> radar = Radar("ceara", "fortaleza")
>>> radar.build_catalog(2, "/data/radar/l2")
>>> sample = radar.load_sample(level=2)

#### Methods

##### `__init__(self, region, name)`

Initialize radar with region and name.

##### `build_catalog(self, level, dirpath, **kwargs)`

Build a file catalog for a specific processing level.

Parameters
----------
level : int
    Processing level (0, 1, or 2).
dirpath : str
    Directory path containing the data files.
**kwargs
    Additional arguments passed to get_df_dates_filepaths.

Examples
--------
>>> radar.build_catalog(2, "/data/radar/l2")

##### `load_sample(self, level=None, date=None)`

Load a sample dataset from the catalog.

Parameters
----------
level : int, optional
    Processing level. Default is 2.
date : str or datetime, optional
    Date to load. If None, loads the first file.

Returns
-------
xarray.Dataset
    Loaded dataset.

Raises
------
ValueError
    If no catalog has been built.

Examples
--------
>>> ds = radar.load_sample(level=2, date="2023-01-01")

### `SPP`

Class representing a Satellite Precipitation Product.

Parameters
----------
product : str
    Product name (e.g., 'IMERG', 'GSMaP').
name : str
    Identifier name for this product instance.

Attributes
----------
product : str
    Product name.
name : str
    Instance name.
l0_catalog through l3_catalog : pandas.DataFrame
    Data catalogs for different processing levels.

Examples
--------
>>> imerg = SPP("IMERG", "imerg_v06")
>>> imerg.build_catalog(0, "/data/imerg")
>>> sample = imerg.load_sample(level=0)

#### Methods

##### `__init__(self, product, name)`

Initialize satellite product with product type and name.

##### `build_catalog(self, level, dirpath, **kwargs)`

Build a file catalog for a specific processing level.

Parameters
----------
level : int
    Processing level (0, 1, 2, or 3).
dirpath : str
    Directory path containing the data files.
**kwargs
    Additional arguments passed to get_df_dates_filepaths.

Examples
--------
>>> spp.build_catalog(0, "/data/satellite")

##### `load_sample(self, level=None, date=None)`

Load a sample dataset from the catalog.

Parameters
----------
level : int, optional
    Processing level. Default is 2.
date : str or datetime, optional
    Date to load. If None, loads the first file.

Returns
-------
xarray.Dataset
    Loaded dataset.

Raises
------
ValueError
    If no catalog has been built.

Examples
--------
>>> ds = spp.load_sample(level=0, date="2023-01-01")

## Functions

### `determine_analysis_scope_for_gauge_network(full_gauge_dataset, df_files_radar, daily_threshold=20, min_gauge_points=6, min_hours_radar=8, min_radar_files=32)`

Determine the analysis scope for gauge-radar comparison.

Identifies stations and dates suitable for analysis based on
data availability and precipitation thresholds.

Parameters
----------
full_gauge_dataset : pandas.DataFrame
    Complete gauge dataset with time index.
df_files_radar : pandas.DataFrame
    DataFrame with radar file timestamps.
daily_threshold : float, optional
    Minimum daily precipitation to consider (mm). Default is 20.
min_gauge_points : int, optional
    Minimum number of gauge data points required. Default is 6.
min_hours_radar : int, optional
    Minimum hours of radar data required. Default is 8.
min_radar_files : int, optional
    Minimum number of radar files required. Default is 32.

Returns
-------
pandas.DataFrame
    Summary of eligible stations with columns:
    'npoints', 'dates', 'time_step', 'ndays', 'gauge_data_for_station'.

Notes
-----
This function helps identify co-located gauge-radar data for
calibration and validation studies.
