# pacha.utils.temporal

Temporal alignment utilities module.

This module provides functions for aligning time series data from different
sources with potentially different timestamps.

## Functions

### `align_dataframes_by_time_fixed(df1, df2, time_diff_minutes=6)`

Align two DataFrames based on their datetime indices within a time tolerance.

Finds matching pairs of timestamps between two DataFrames where the time
difference is within the specified tolerance, and aligns both DataFrames
to the average (midpoint) timestamps.

Parameters
----------
df1 : pandas.DataFrame
    First DataFrame with datetime index.
df2 : pandas.DataFrame
    Second DataFrame with datetime index.
time_diff_minutes : float, optional
    Maximum time difference in minutes for matching. Default is 6.

Returns
-------
sel_df1 : pandas.DataFrame
    Aligned subset of df1 with averaged timestamps.
sel_df2 : pandas.DataFrame
    Aligned subset of df2 with averaged timestamps.

Examples
--------
>>> dates1 = pd.date_range('2024-01-01 00:00:00', periods=5, freq='T')
>>> dates2 = pd.date_range('2024-01-01 00:02:30', periods=5, freq='T')
>>> df1 = pd.DataFrame({"A": range(5)}, index=dates1)
>>> df2 = pd.DataFrame({"B": range(5, 10)}, index=dates2)
>>> aligned_df1, aligned_df2 = align_dataframes_by_time_fixed(df1, df2)

### `match_closest_time_indexes(df1, df2)`

Match rows from df1 to their closest timestamps in df2.

For each timestamp in df1, finds the closest timestamp in df2 and
creates a combined DataFrame.

Parameters
----------
df1 : pandas.DataFrame
    First DataFrame with datetime index.
df2 : pandas.DataFrame
    Second DataFrame with datetime index.

Returns
-------
pandas.DataFrame
    Combined DataFrame with matched rows, indexed by df1's timestamps.

Notes
-----
This function uses pandas.DataFrame.append which is deprecated.
Consider using align_dataframes_by_time_fixed for better performance.

Examples
--------
>>> matched = match_closest_time_indexes(radar_df, satellite_df)
