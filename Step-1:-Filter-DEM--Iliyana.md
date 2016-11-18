* AST14DEM

A document describing how to download AST14DEM (ASTER DEMs for indicvidual ASTER scenes) is available on the project's Google Drive. The document also describes sample ASTDEM14 data downloaded for Nepal and Bhutan, and also SRTMv3 data for the same two regions. 

https://drive.google.com/open?id=1dZUHADiVd_Jmx_j6hJQUwZaitV9Bbf33d8wHFK2a8lM

* Filter all DEMs in a given directory

The python file is called 'DEM_difference_filter.py' and it is in the 'iceflow' subdirectory. Use this to run the 'dz_fltr' function in 'pygeotools'. The input directory with the DEMs to be filtered, the path and filename of the reference DEM, and also the difference tolerance are hard-coded in 'DEM_difference_filter.py'. 

This is one AST14DEM before being filtered:

![DEM_raw](https://github.com/dshean/iceflow/blob/master/figs/dem_raw2.jpg)

This is the same DEM after being filtered where the area not filtered is outside of the area of the reference DEM:

![DEM_filtered](https://github.com/dshean/iceflow/blob/master/figs/dem_filtered.jpg)

This figure shows the filtered DEMs over the Nepal study area for 2001. The red box delineates the study area and the portions of the DEMs which are not filtered are outside the area of the reference SRTM. The red rectangle indicates the bounding box for which AST14DEM granules were searched for on NASA Reverb.

![figure](https://github.com/dshean/iceflow/blob/master/figs/FilteredDEMs_Nepal.jpg)

