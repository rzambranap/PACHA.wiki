# pacha.visualisation.statistical

Statistical visualization module.

This module provides functions for creating statistical plots such as
scatter plots with linear regression fits.

## Functions

### `plot_fit(x, y, ax=None, print_vals=False)`

Plot a linear fit with R-squared value on scatter plot.

Performs linear regression on the data and plots the fitted line
along with a 1:1 reference line.

Parameters
----------
x : array-like
    X-axis data (must not contain NaN or Inf).
y : array-like
    Y-axis data (must not contain NaN or Inf).
ax : matplotlib.axes.Axes, optional
    Axes to plot on. If None, uses current axes.
print_vals : bool, optional
    If True, print regression statistics. Default is False.

Returns
-------
float
    Slope of the fitted line, or 0 if fitting failed.

Notes
-----
The function plots:
- Red dashed line: linear regression fit
- Blue line: 1:1 reference line
- Legend with equation and R² value

Examples
--------
>>> fig, ax = plt.subplots()
>>> ax.scatter(observed, simulated, alpha=0.5)
>>> slope = plot_fit(observed, simulated, ax=ax)
>>> plt.show()
