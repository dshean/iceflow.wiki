# What it needs:

* ``pygeoprocessing`` (``$ pip install pygeoprocessing``)
    * Requires python 2.7.
* ``numpy``
* ``gdal``, with python SWIG bindings.
* A folder containing WorldView GeoTiffs where:
    * The rasters are in approximately the same place on earth
    * All rasters have the extension ``.tif``.
    * All filenames start with a date matching the pattern ``YYYYMMYY_``

# What it does:

A regression is calculated between all of the input layers provided.
Currently, both approaches only do linear regressions.

## Approach 1: ``make_stack.py``

Part of pygeotools.  Takes an input stack of rasters and outputs a series of rasters with various interesting
information.  The trend output from this is written to ``stack_trend.tif``.

To execute, put your worldview rasters into a folder called 'data' and call this at the command-line:

    ls data/*.tif | xargs make_stack.py -stack_fn=stack.tif --trend --stats --datestack

## Approach 2: ``iceflow.regression``

Calculates a linear regression across all pixels in a stack are valid.  Pixel stacks with nodata values are excluded.

To execute, either:

    from iceflow import regression
    regression.make_regression('data', 'out_file.tif')

![Output from make_stack.py](https://drive.google.com/file/d/0B9heUUajxWdjYkZvUW5HTTJaOTg/preview)

<iframe src="https://drive.google.com/file/d/0B9heUUajxWdjUGZ0Y1dzTG5XTkU/preview" width="640" height="480"></iframe>

Or else use the command-line interface:

    python iceflow/regression.py --help

    usage: regression.py [-h] [--degree [DEGREE]]
                         [--weights [WEIGHT [WEIGHT ...]]]
                         dem_dir out_filename

    Calculate regression from WorldView DEMs.

    positional arguments:
      dem_dir               Directory of worldview DEMs.
      out_filename          Where to save the output file.

    optional arguments:
      -h, --help            show this help message and exit
      --degree [DEGREE], -d [DEGREE]
                            Degree of the polynomial function to fit.
      --weights [WEIGHT [WEIGHT ...]], -w [WEIGHT [WEIGHT ...]]
                            Weights to use. Must match the number of worldview
                            DEMs.

![Output from iceflow.regression](https://drive.google.com/file/d/0B9heUUajxWdjUGZ0Y1dzTG5XTkU/view?usp=sharing)
