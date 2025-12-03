# pacha.visualisation.geospatial

Geospatial visualization module.

This module provides functions for creating geospatial maps and visualizations
of precipitation data using matplotlib and cartopy.

## Functions

### `save_fig(fig, fig_name, fig_dir, fig_fmt, fig_size=None, save=True, dpi=300, transparent_png=True)`

Save a matplotlib figure to file.

Parameters
----------
fig : matplotlib.figure.Figure
    Figure instance to save.
fig_name : str
    Filename (without extension).
fig_dir : str
    Directory path for saving.
fig_fmt : str
    Format ('pdf', 'png', etc.).
fig_size : tuple, optional
    Size in inches (width, height). Default is None (use current size).
save : bool, optional
    If False, skip saving. Default is True.
dpi : int, optional
    Resolution for raster formats. Default is 300.
transparent_png : bool, optional
    Make PNG background transparent. Default is True.

Examples
--------
>>> fig, ax = plt.subplots()
>>> ax.plot([1, 2, 3])
>>> save_fig(fig, 'my_plot', '/output', 'png')

### `create_circle(coord, radius_km)`

Create a circular polygon at given coordinates.

Parameters
----------
coord : tuple
    (longitude, latitude) of the circle center.
radius_km : float
    Radius of the circle in kilometers.

Returns
-------
shapely.geometry.Polygon
    Circle polygon in WGS84 coordinates.

Examples
--------
>>> circle = create_circle((-39.0, -5.0), 150)

### `create_radar_circles_and_centers(radar_csv_path, radius_km=150)`

Create radar coverage circles and center points from a CSV file.

Parameters
----------
radar_csv_path : str
    Path to CSV file with radar coordinates (columns: 'lat', 'lon', 'name').
radius_km : float, optional
    Radius of coverage circles in km. Default is 150.

Returns
-------
circle_gdf : geopandas.GeoDataFrame
    GeoDataFrame with radar circle geometries.
central_points : geopandas.GeoSeries
    GeoSeries with circle center points.

Examples
--------
>>> circles, centers = create_radar_circles_and_centers("radars.csv")

### `plot_stamen(ax=None, fig=None, level=2)`

Add a Stamen terrain basemap to a matplotlib axes.

Parameters
----------
ax : matplotlib.axes.Axes, optional
    Axes to add map to. If None, creates new axes.
fig : matplotlib.figure.Figure, optional
    Figure to use. If None, uses current figure.
level : int, optional
    Zoom level (higher = more detail). Default is 2.

Examples
--------
>>> fig, ax = plt.subplots(subplot_kw=dict(projection=ccrs.PlateCarree()))
>>> plot_stamen(ax=ax, level=3)

### `plot_simple_map(ax=None, fig=None)`

Add simple map features (coastlines, borders, rivers) to axes.

Parameters
----------
ax : matplotlib.axes.Axes, optional
    Axes to add features to.
fig : matplotlib.figure.Figure, optional
    Figure to use.

Examples
--------
>>> fig, ax = plt.subplots(subplot_kw=dict(projection=ccrs.PlateCarree()))
>>> plot_simple_map(ax=ax)

### `plot_cml_network(df_metadata, lons1_col='lons1', lons2_col='lons2', lats1_col='lats1', lats2_col='lats2', ax=None, c='b')`

Plot a commercial microwave link network.

Parameters
----------
df_metadata : pandas.DataFrame
    Metadata with link endpoint coordinates.
lons1_col : str, optional
    Column name for first endpoint longitudes. Default is 'lons1'.
lons2_col : str, optional
    Column name for second endpoint longitudes. Default is 'lons2'.
lats1_col : str, optional
    Column name for first endpoint latitudes. Default is 'lats1'.
lats2_col : str, optional
    Column name for second endpoint latitudes. Default is 'lats2'.
ax : matplotlib.axes.Axes, optional
    Axes to plot on.
c : str, optional
    Line color. Default is 'b'.

Examples
--------
>>> plot_cml_network(links_df, ax=ax)

### `plot_gauge_network(df, ax=None, display_names=False, c='b')`

Plot rain gauge locations.

Parameters
----------
df : pandas.DataFrame
    DataFrame with 'lat', 'lon' columns and optionally 'name'/'station'.
ax : matplotlib.axes.Axes, optional
    Axes to plot on.
display_names : bool, optional
    If True, display station names. Default is False.
c : str, optional
    Marker color. Default is 'b'.

Examples
--------
>>> plot_gauge_network(gauge_metadata, ax=ax, display_names=True)

### `plot_radar_coverage(sample, ax=None, fig=None)`

Plot radar coverage area.

Parameters
----------
sample : xarray.Dataset or xarray.DataArray
    Radar data with lat/lon coordinates.
ax : matplotlib.axes.Axes, optional
    Axes to plot on.
fig : matplotlib.figure.Figure, optional
    Figure to use.

Examples
--------
>>> plot_radar_coverage(radar_ds, ax=ax)

### `decide_type_plot(ds)`

Determine appropriate plot type based on dataset dimensions.

Parameters
----------
ds : xarray.Dataset or xarray.DataArray
    Dataset to analyze.

Returns
-------
str
    'time_series_plot' for 1D data, 'spatial_plot' for 2D data.

Raises
------
ValueError
    If dimensions are not 1 or 2.

### `plot_ds(ds, joint=False, plot_map=True, match_scale=True, pcp_var=None, discretize=False, max_global=None, **kwargs)`

Plot multiple variables from a dataset side by side.

Parameters
----------
ds : xarray.Dataset
    Dataset with multiple variables to plot.
joint : bool, optional
    Not yet implemented. Default is False.
plot_map : bool, optional
    If True, add map features. Default is True.
match_scale : bool, optional
    If True, use same color scale for all plots. Default is True.
pcp_var : str, optional
    Precipitation variable name (not yet used). Default is None.
discretize : bool, optional
    If True, use discrete color levels. Default is False.
max_global : float, optional
    Maximum value for color scale. Default is None.
**kwargs
    Additional arguments passed to xarray.plot().

Returns
-------
None

Examples
--------
>>> plot_ds(precip_ds, match_scale=True)

### `plot_bbox_rectangle(bbox, style=None)`

Plot a bounding box rectangle on the current axes.

Parameters
----------
bbox : BBox
    Bounding box to plot.
style : dict, optional
    Style parameters for the rectangle. Default is black outline.

Examples
--------
>>> plot_bbox_rectangle(region_bbox, style={'edgecolor': 'red'})

### `calculate_plotting_levels(das_to_plot, nlevs=None, max_global=None)`

Calculate appropriate color levels for precipitation plotting.

Parameters
----------
das_to_plot : list or xarray.Dataset
    DataArrays or Dataset to analyze.
nlevs : int, optional
    Number of levels. Default is auto-calculated.
max_global : float, optional
    Maximum value for levels. Default is data maximum.

Returns
-------
numpy.ndarray
    Array of level values.

Examples
--------
>>> levels = calculate_plotting_levels([radar_da, satellite_da])

### `plot_raster_with_map(raster_xr, match_scale=True, discretize=False, var=None, vmax=None, vmin=None, plot_n_tsteps=None, starting_index=0, **kwargs)`

Plot a raster xarray DataArray or Dataset with map features.

Parameters
----------
raster_xr : (xr.DataArray | xr.Dataset)
    Raster data to plot.
match_scale : bool, optional
    If True, use the same color scale for all plots. Default is True.
discretize : bool, optional
    If True, use discrete color levels. Default is False.
var : list, optional
    List of variable names to plot. Default is None (plot all variables).
vmax : float, optional
    Maximum value for color scale. Default is None.
vmin : float, optional
    Minimum value for color scale. Default is None.

Returns
-------
None
