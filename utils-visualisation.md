# pacha.utils.visualisation

Visualization style utilities module.

This module provides classes and functions for creating consistent matplotlib
styles for lines, markers, and patches with legend support.

## Classes

### `Style`

Abstract base class for matplotlib styles.

Parameters
----------
color : str, optional
    Color for the style element. Default is 'b' (blue).
alpha : float, optional
    Transparency value (0-1). Default is 1.

Attributes
----------
color : str
    Color value.
alpha : float
    Transparency value.

#### Methods

##### `__init__(self, color='b', alpha=1)`

Initialize style with color and alpha.

##### `get_style(self)`

Get style parameters as a dictionary.

Returns
-------
dict
    Dictionary of style parameters.

##### `get_legend_element(self, label)`

Generate a legend handle for this style.

Parameters
----------
label : str
    Label for the legend entry.

Returns
-------
list
    List containing the legend handle.

### `Line`

Line style class for matplotlib line plots.

Parameters
----------
linestyle : str, optional
    Line style (e.g., '-', '--', '-.', ':'). Default is '-'.
linewidth : float, optional
    Line width. Default is 1.
**kwargs
    Additional arguments passed to Style base class.

Examples
--------
>>> line_style = Line(color='red', linestyle='--', linewidth=2)
>>> ax.plot(x, y, **line_style.get_style())

#### Methods

##### `__init__(self, linestyle='-', linewidth=1, **kwargs)`

Initialize line style.

### `Marker`

Marker style class for matplotlib scatter/point plots.

Parameters
----------
marker : str, optional
    Marker symbol. Default is 'x'.
markersize : float, optional
    Marker size. Default is 10.
**kwargs
    Additional arguments passed to Style base class.

Examples
--------
>>> marker_style = Marker(color='blue', marker='o', markersize=8)
>>> ax.scatter(x, y, **marker_style.get_style())

#### Methods

##### `__init__(self, marker='x', markersize=10, **kwargs)`

Initialize marker style.

### `Patch`

Patch style class for matplotlib filled regions.

Parameters
----------
hatch : str, optional
    Hatch pattern (e.g., '/', '\', 'x'). Default is None.
edgecolor : str, optional
    Edge color. Default is None.
**kwargs
    Additional arguments passed to Style base class.

Examples
--------
>>> patch_style = Patch(color='green', alpha=0.5, hatch='//')

#### Methods

##### `__init__(self, hatch=None, edgecolor=None, **kwargs)`

Initialize patch style.

## Functions

### `from_styles_create_legend_elements_v1(styles)`

Create legend elements from a dictionary of styles.

Parameters
----------
styles : dict
    Dictionary mapping labels to style dictionaries.

Returns
-------
list
    List of Line2D objects for use with ax.legend().

Examples
--------
>>> styles = {'radar': {'color': 'blue'}, 'satellite': {'color': 'red'}}
>>> legend_elements = from_styles_create_legend_elements_v1(styles)
>>> ax.legend(handles=legend_elements)

### `from_patch_style_create_line_style(patch_style)`

Convert a patch style dictionary to a line style dictionary.

Parameters
----------
patch_style : dict
    Dictionary with patch style parameters.

Returns
-------
dict
    Dictionary with line style parameters.

Examples
--------
>>> patch = {'linewidth': 2, 'edgecolor': 'black', 'linestyle': '-'}
>>> line = from_patch_style_create_line_style(patch)
