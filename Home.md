# IceFlow wiki #

## Quick Links ##

[Google Drive]

[Original project page](https://github.com/geohackweek/geohackweek.github.io/tree/master/projects/glaciermassbal)

[Original subproject page](https://github.com/geohackweek/geohackweek.github.io/tree/master/projects/iceflow)

## What do we call it? ##

IceFlow, gmbflow, GMBflow

## Overall idea ##

Develop a workflow to derive glacier mass balance from a set of remote-sensing derived DEMs.

## Steps for Development##

- Set up and organize repository - David & David

    - ~~Research and add better notes for properly working with submodules~~

1. [Research and develop tools to download freely available data (SRTM, ASTER, landcover, ...)](https://github.com/dshean/iceflow/wiki/Step-1:-Filter-DEM--Iliyana) Iliyana, David S

    - ~~Identify a good set of sample DEMs to use for development~~ 
    - ~~Explore recent release of [elevation](https://github.com/bopen/elevation) for [SRTM] (http://www2.jpl.nasa.gov/srtm/) download~~
    - ~~Sample script to get latest RGI glacier polygons: [`demcoreg/get_glacier_poly.sh`](https://github.com/dshean/demcoreg/blob/master/demcoreg/get_glacier_poly.sh)~~
    - ~~Individual [ASTER14DEM 30 m products] (https://lpdaac.usgs.gov/dataset_discovery/aster/aster_products_table/ast14dem_v003) used for GDEM _should_ now be publicly available~~

    - Raster clipping, resampling... - Ellie, Jessica, Amaury

        - see [`pygeotools/warptool.py`](https://github.com/dshean/pygeotools/blob/master/pygeotools/warptool.py) and [`pygeotools/lib/warplib.py`](https://github.com/dshean/pygeotools/blob/master/pygeotools/lib/warplib.py)

2. [DEM co-registration](https://github.com/dshean/iceflow/wiki/Step-2:-pc_align-Sal) - Ellie, Salvatore
    - ~~Need mask of exposed rock surfaces for each input DEM, see [`demcoreg/dem_mask.py`](https://github.com/dshean/demcoreg/blob/master/demcoreg/dem_mask.py)~~ skipping this to save time.
    - ~~Run ASP's [`pc_align`](https://github.com/dshean/demcoreg/blob/master/demcoreg/pc_align_wrapper.sh) (see Section A.17 of [Official ASP documentation](https://byss.arc.nasa.gov/stereopipeline/binaries/asp_book-2.5.3.pdf)~~
    - ~~OR run one of the functions in [`demcoreg/coreglib.py`](https://github.com/dshean/demcoreg/blob/master/demcoreg/coreglib.py) to determine appropriate translation~~
    - Compute elevation difference stats before and after co-registration

    - (1) run glacierhack_WV_coreg_all.sh in the folder with the un corrected DEMS

    - (2) run glacier hack_32_translate.sh in the folder with the corrected DEMS


3. [Elevation change difference/trends](https://github.com/dshean/iceflow/wiki/Step-3:-Trend-analysis-(David,-James)) - Salvatore, Amaury

    - For two input DEMs, see [`demcoreg/compute_dz.py`](https://github.com/dshean/demcoreg/blob/7e95a9b3c4e29ba77eb82b884127d4050c3194ec/demcoreg/compute_dz.py) and [`demcoreg/robust_stats.py`](https://github.com/dshean/demcoreg/blob/7e95a9b3c4e29ba77eb82b884127d4050c3194ec/demcoreg/robust_stats.py)
    - For n input DEMs and generating a time series "stack", see [`pygeotools/make_stack.py`](https://github.com/dshean/pygeotools/blob/master/pygeotools/make_stack.py)
        - Alternatively, take a look at [`iceflow/regression.py`](https://github.com/dshean/iceflow/blob/master/iceflow/regression.py) for a numpy/pygeoprocessing-based implementation.
    - Also consider xarray/dask after nDarray tutorials

4. [Interpolation, filtering, and gap filling](https://github.com/dshean/iceflow/wiki/Step-4:-Fill-gaps) - Salvatore, Iliyana, Jessica

    - ~~David S will dig up some existings Python scripts for filling nodata using several methods (GDAL, inpainting)~~
    - See [`iceflow/dem_fill.py`]
    - See [`pygeotools/lib/filtlib.py`] - some filters 
    - ~~Do latest versions of OpenCV inpainting support Float32 inputs?~~

    - [Continuous space-time?](http://physics.stackexchange.com/questions/33273/is-spacetime-discrete-or-continuous)
        - Create DEMStack from arbitrary list of DEM inputs using [`make_stack.py`](https://github.com/dshean/pygeotools/blob/master/pygeotools/make_stack.py)
        - Run [`ndinterp.py`](https://github.com/dshean/iceflow/blob/master/iceflow/ndinterp.py) with an input mask defining desired spatial extent for interpolation (or comment out for full stack extent)
        - Currently stuck with hardcoded values for desired output timestamp, etc.

5. [Density assumptions/model](https://github.com/dshean/iceflow/wiki/Step-5:-Mass-balance--(Amaury))
    - Compute mass change - Amaury, David L.

    - David S added [`vol_stats.py`](https://github.com/dshean/iceflow/blob/master/iceflow/vol_stats.py) for reference and quick analysis
    - Assumes constant density for ice and prints stats of total volume change for unmasked pixels
6. [Visualization](https://github.com/dshean/iceflow/wiki/Step-6:-Visualization-(Jessica,-Ellie))

8. Documentation/packaging - All


### Git beginners project ###

Create a set of tools to read and display rasters and vectors, preferably using Python classes:

- read/save rasters using GDAL - see georaster/georaster.py and the [GeoHackWeek course](https://geohackweek.github.io/raster/)

- display the raster with coordinates, with different colorbar options (e.g. grey level for Byte type, RdBu for positive/negative values, viridis for only one sign...) using matplotlib/basemap - see [visualization tools](https://github.com/geohackweek/visualization/blob/2f64c86d496a2d0f9e44239b43e76af33d60f4f9/docker/notebooks/Crescent_City_Inundation.ipynb)

- read RGI outlines and display - see geoutils/geovector.py and [GeoHackWeek course](https://geohackweek.github.io/vector/04-geopandas-intro/) that uses GeoPanda

- create a quick raster/vector visualization tool that can be run from command-line using argparse - see pygeotools/pygeotools/warptool.py and [argparse website](https://docs.python.org/3/library/argparse.html)


## Workflow ##

The workflow is composed of a set of 5 independent scripts, detailed below.
 
1. Original DEMs =>  || warptool.py || => warped DEMs

2. warped DEMs + RGI mask + landcover => || demcoreg.py || => coregistered DEMs

3. coregistered DEMs => || elevation_change.py || => dhdt

4. dhdt => || gap_filling.py || => filled dhdt

5. filled dhdt + RGI outlines => || mass_balance.py || => individual glacier MB

We will work with the 32 m WV DEMs. Two that have similar geographic coverage (and align with the ASTER DEMs) are: WV01_20141022 and WV01_20150607, both in the Khumbu_ASP directory.

In order for the scripts to interact, we need to agree on some specifications:

- format: the common format is GeoTIFF

- no data value: store the GTiff with no data value = -9999

- filename: the individuals DEMs will have a prefix to identify the DEM source (e.g. WV_, ASTER_...), the acquisition date written in the format YYYYMMDD, followed by a suffix depending on the processing step:
ID_YYYYMMDD_warped.TIF , ID_YYYYMMDD_coreg.TIF...

## Data ##

We will start with the WV DEMs provided by David Shean. They cover 2 regions, we will start with the Ngozumpa glacier. The DEMs at 32 m resolution are all in the data/WV_Ngozumpa folder on the Google drive.

Later, we can try to apply the processing chain to WV_Everest and to the ASTER DEMs.


## Developers ##

Amaury Dehecq ([adehecq](https://github.com/adehecq))

David Shean ([dshean](https://github.com/dshean))

David Lilien ([dlilien](https://github.com/dlilien))

Salvatore G. Candela ([scandelaOSU](https://github.com/scandelaOSU))

Ellie Bash ([ellie-b](https://github.com/ellie-b))

Jessica Scheick ([JessicaS11](https://github.com/jessicas11))

Iliyana Dobreva ([iliyanadobreva] (https://github.com/iliyanadobreva))

## Notes ##
![whiteboard 11/15/16](https://github.com/dshean/iceflow/blob/master/doc/img/IMG_4306.JPG)