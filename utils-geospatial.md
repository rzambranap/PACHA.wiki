# pacha.utils.geospatial

Geospatial utilities module.

This module provides classes and functions for handling geospatial operations
including bounding boxes, coordinate extraction, and land/sea masking.

## Classes

### `BBox`

Bounding box class for geospatial extent definition.

Parameters
----------
min_lat : float
    Minimum latitude (southern boundary).
min_lon : float
    Minimum longitude (western boundary).
max_lat : float
    Maximum latitude (northern boundary).
max_lon : float
    Maximum longitude (eastern boundary).

Attributes
----------
min_lat : float
    Minimum latitude.
min_lon : float
    Minimum longitude.
max_lat : float
    Maximum latitude.
max_lon : float
    Maximum longitude.

Examples
--------
>>> bbox = BBox(min_lat=-6.0, min_lon=-40.0, max_lat=-4.0, max_lon=-38.0)
>>> print(bbox.to_shape_compliant())

#### Methods

##### `__init__(self, min_lat, min_lon, max_lat, max_lon)`

Initialize bounding box with coordinates.

##### `to_shape_compliant(self)`

Convert to shapefile-compliant format [min_lon, min_lat, max_lon, max_lat].

Returns
-------
list
    Coordinates in [min_lon, min_lat, max_lon, max_lat] order.

## Functions

### `get_data_in_bbox(data, bbox)`

Extract data within a bounding box from xarray Dataset or DataArray.

Parameters
----------
data : xarray.Dataset or xarray.DataArray
    Dataset or DataArray from which to extract data.
bbox : BBox
    Bounding box defining the region of interest.

Returns
-------
xarray.Dataset or xarray.DataArray
    Subset of data within the bounding box.

Examples
--------
>>> bbox = BBox(-6, -40, -4, -38)
>>> subset = get_data_in_bbox(ds, bbox)

### `get_bbox_from_xarray(array, lon_name='lon', lat_name='lat')`

Create a BBox from xarray Dataset or DataArray coordinates.

Parameters
----------
array : xarray.Dataset or xarray.DataArray
    Dataset or DataArray from which to extract bounding box.
lon_name : str, optional
    Name of longitude dimension. Default is 'lon'.
lat_name : str, optional
    Name of latitude dimension. Default is 'lat'.

Returns
-------
BBox
    Bounding box encompassing the data extent.

Examples
--------
>>> bbox = get_bbox_from_xarray(ds)
>>> print(f"Extent: {bbox.min_lon} to {bbox.max_lon}")

### `add_land_mask(data)`

Add a land mask to an xarray dataset or data array.

Uses the global_land_mask library to create a boolean mask where
True indicates land and False indicates ocean.

Parameters
----------
data : xarray.DataArray or xarray.Dataset
    Data to add land mask to. Must have 'lat' and 'lon' coordinates.

Returns
-------
xarray.Dataset
    Dataset with 'mask' variable added.

Examples
--------
>>> ds_with_mask = add_land_mask(ds)
>>> land_only = ds_with_mask.where(ds_with_mask.mask)

### `divide_dataset_land_sea(dataset)`

Split a dataset into land and sea components.

Parameters
----------
dataset : xarray.Dataset or xarray.DataArray
    Input dataset with 'lat' and 'lon' dimensions.

Returns
-------
ds_land : xarray.Dataset or xarray.DataArray
    Data over land only (sea values are NaN).
ds_sea : xarray.Dataset or xarray.DataArray
    Data over sea only (land values are NaN).

Examples
--------
>>> land_data, sea_data = divide_dataset_land_sea(precip_ds)

### `subdivide(ds, nrows, ncols)`

Subdivide a dataset into a grid of smaller regions.

Parameters
----------
ds : xarray.Dataset
    Input dataset to subdivide.
nrows : int
    Number of rows in the output grid.
ncols : int
    Number of columns in the output grid.

Returns
-------
list
    List of xarray Datasets representing the subdivisions.

Examples
--------
>>> divisions = subdivide(ds, nrows=2, ncols=3)
>>> print(len(divisions))  # 6

### `get_val_coord(lon, lat, scan)`

Extract value from a gridded dataset at specific coordinates.

Parameters
----------
lon : float
    Longitude coordinate.
lat : float
    Latitude coordinate.
scan : xarray.Dataset or xarray.DataArray
    Gridded data to extract from.

Returns
-------
xarray.DataArray
    Value(s) at the specified location.

Examples
--------
>>> val = get_val_coord(-39.5, -5.0, radar_ds)

### `ds_to_df_at_point(ds, point)`

Extract time series at a point as a DataFrame.

Parameters
----------
ds : xarray.Dataset or xarray.DataArray
    Gridded dataset.
point : tuple
    (longitude, latitude) coordinates.

Returns
-------
pandas.DataFrame
    Time series at the specified point.

Examples
--------
>>> df = ds_to_df_at_point(precip_ds, (-39.5, -5.0))

### `calc_ds_center(sample)`

Calculate the geographic center of a dataset.

Parameters
----------
sample : xarray.Dataset or xarray.DataArray
    Dataset with 'lon' and 'lat' coordinates.

Returns
-------
tuple
    (lon0, lat0) center coordinates.

Examples
--------
>>> lon0, lat0 = calc_ds_center(radar_ds)

### `get_bbox_from_gdf(gdf)`

Create a BBox from a GeoDataFrame.

Parameters
----------
gdf : geopandas.GeoDataFrame
    GeoDataFrame with geometry.

Returns
-------
BBox
    Bounding box of the GeoDataFrame.

Examples
--------
>>> bbox = get_bbox_from_gdf(catchment_gdf)

### `get_surrounding_bbox_from_bboxs(bboxs)`

Create a bounding box that encompasses multiple bounding boxes.

Parameters
----------
bboxs : list
    List of BBox objects.

Returns
-------
BBox
    Bounding box encompassing all input boxes.

Examples
--------
>>> combined_bbox = get_surrounding_bbox_from_bboxs([bbox1, bbox2])

### `get_bbox_from_df(df)`

Create a BBox from a DataFrame with lat/lon columns.

Parameters
----------
df : pandas.DataFrame
    DataFrame with 'lat' and 'lon' columns.

Returns
-------
BBox
    Bounding box of the point locations.

Examples
--------
>>> bbox = get_bbox_from_df(station_metadata)

### `get_extent_from_bbox(bbox, pad=0)`

Convert a BBox to matplotlib/cartopy extent format.

Parameters
----------
bbox : BBox
    Bounding box.
pad : float, optional
    Padding to add to all sides. Default is 0.

Returns
-------
tuple
    (min_lon, max_lon, min_lat, max_lat) extent tuple.

Examples
--------
>>> extent = get_extent_from_bbox(bbox, pad=0.5)
>>> ax.set_extent(extent)
