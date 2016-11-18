**Step 4: Compute mass balance**

I wrote a Python script `mass_balance.py` that can be called from command-line or from Python. If typing in `mass_balance.py` in a terminal will display a help and input arguments.  

## What it does ##

The script reads a raster file containing the elevation change, a shapefile containg the glacier outlines (tested with RGI outlines, right now it actually read the 'Area' attribute in the shapefile to keep only larger glaciers) and compute the mean dh for each polygon.
The dh value is converted to meters water equivalent per year (m w.e./yr) for the specified density scenario. Right now the options are:
- constant density, default is 0.85
- different ice and snow/firn density, the Snow Line Altitude (SLA) and a reference DEM must be provided

An option allows the user to plot intermediate figures with a specified background.

## Example ##

Once you have the files downloaded from the Google Drive, run the command:

`mass_balance.py 20100609_0450_1050410001B4E300_1050410001B4DC00-DEM_32m_trans_20151018_0514_1050010001B64900_1050010001B64A00-DEM_32m_stack_4_trend.tif rgi_hma.shp 5 -plot`





