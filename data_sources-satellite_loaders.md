# pacha.data_sources.satellite_loaders

Satellite precipitation product loaders.

This module provides functions for loading satellite precipitation products
including IMERG and GSMaP.

## Functions

### `convert_to_dt(imerg_ds)`

Convert time index of IMERG dataset to datetime objects.

Parameters
----------
imerg_ds : xarray.Dataset or xarray.DataArray
    Loaded dataset of IMERG data.

Returns
-------
xarray.Dataset or xarray.DataArray
    Dataset with converted time index.

Examples
--------
>>> ds = xr.open_dataset("imerg.nc")
>>> ds = convert_to_dt(ds)

### `load_gsmap_to_xr(fpath)`

Load a raw GSMaP file to an xarray DataArray.

Reads gzipped binary GSMaP data files and converts to xarray format
with proper coordinates.

Parameters
----------
fpath : str
    Path to the GSMaP gzip file.

Returns
-------
xarray.DataArray
    DataArray with loaded GSMaP data. Dimensions are ['lat', 'lon', 'time'].
    Values are precipitation rate in mm/hr.

Notes
-----
GSMaP data has 0.1 degree resolution globally (3600 x 1200 grid).
Time is extracted from the filename.

Examples
--------
>>> da = load_gsmap_to_xr("/data/gsmap.20230101.0000.dat.gz")

### `open_mf_gsmap(fpaths)`

Open multiple GSMaP files and combine into a single dataset.

Parameters
----------
fpaths : str or list
    Single file path or list of file paths to GSMaP files.

Returns
-------
xarray.DataArray
    Combined DataArray with all time steps.

Examples
--------
>>> da = open_mf_gsmap(["/data/gsmap1.dat.gz", "/data/gsmap2.dat.gz"])

### `open_mf_imerg(fpaths, field=None)`

Open multiple IMERG HDF5 files and combine into a single dataset.

Parameters
----------
fpaths : str or list
    Single file path or list of file paths to IMERG files.
field : str or list, optional
    Variable name(s) to load. If None, all variables are loaded.

Returns
-------
xarray.Dataset or xarray.DataArray
    Combined dataset. Returns DataArray if field is specified.

Examples
--------
>>> ds = open_mf_imerg(["/data/imerg1.nc5"], field='precipitationCal')

### `load_daily_gsmap(date, filepaths_df)`

Load raw GSMaP files for a whole day.

Parameters
----------
date : str
    Date string in 'YYYY-MM-DD' format.
filepaths_df : pandas.DataFrame
    DataFrame containing datetimes as index and 'paths' column with
    file paths. Created using get_df_dates_filepaths function.

Returns
-------
xarray.DataArray
    DataArray with loaded GSMaP data for the whole day.

Examples
--------
>>> df = get_df_dates_filepaths("/data/gsmap")
>>> daily = load_daily_gsmap("2023-01-01", df)

### `load_daily_imerg(date, filepaths_df, field=None)`

Load raw IMERG files for a whole day.

Parameters
----------
date : str
    Date string in 'YYYY-MM-DD' format.
filepaths_df : pandas.DataFrame
    DataFrame containing datetimes as index and 'paths' column with
    file paths. Created using get_df_dates_filepaths function.
field : str or list, optional
    Variable name(s) to load, such as 'precipitationCal'.
    If None, all variables are loaded.

Returns
-------
xarray.Dataset or xarray.DataArray
    DataArray/Dataset with loaded IMERG data for the whole day.

Examples
--------
>>> df = get_df_dates_filepaths("/data/imerg")
>>> daily = load_daily_imerg("2023-01-01", df, field='precipitationCal')

### `load_v7_by_date(sat_v7, date, field=None)`


### `load_v6_by_date(sat_v6, date, field=None)`

