# pacha.utils.ml_utils

Machine learning utilities module.

This module provides utility functions for machine learning tasks such as
dataset splitting for training and testing.

## Functions

### `split_dataset(ds, training=0.8, testing=0.2, dim='time', method='random', **kwargs)`

Split a dataset into training and testing sets.

Parameters
----------
ds : xarray.Dataset
    The dataset to be split.
training : float, optional
    Ratio of dataset to use for training. Default is 0.8.
testing : float, optional
    Ratio of dataset to use for testing. Default is 0.2.
dim : str, optional
    Dimension along which to split. Default is 'time'.
method : str, optional
    Split method: 'random' or 'sequential'. Default is 'random'.
**kwargs
    Additional arguments:
    - seed : int - Random seed for reproducibility (for 'random' method).

Returns
-------
train_ds : xarray.Dataset
    Training subset of the dataset.
test_ds : xarray.Dataset
    Testing subset of the dataset.

Raises
------
ValueError
    If method is not 'random' or 'sequential'.
ValueError
    If training + testing != 1.
TypeError
    If ds is not an xarray.Dataset.
ValueError
    If split results in zero elements.

Examples
--------
>>> train, test = split_dataset(ds, training=0.8, testing=0.2)
>>> train, test = split_dataset(ds, method='sequential')
>>> train, test = split_dataset(ds, method='random', seed=42)
