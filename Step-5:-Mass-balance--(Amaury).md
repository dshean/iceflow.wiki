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

Output :

> Read input data  
> First plot  
> Loop on all features  

> #############################  
> Glacier RGI id, mass balance (m w.e/yr)  
> RGI50-15.03417 -0.0690082728863  
> RGI50-15.03422 nan  
> RGI50-15.03473 -0.111523199081  
> RGI50-15.03474 0.00688942298293  
> RGI50-15.03734 -0.0544852077961  
> RGI50-15.09921 nan  
> RGI50-15.09923 nan  
> RGI50-15.09924 nan  
> RGI50-15.09925 nan  
> RGI50-15.09953 nan  
> RGI50-15.09962 nan  
> RGI50-15.09965 nan  
> RGI50-15.09991 0.462341594696  
> RGI50-15.10126 nan  
> RGI50-15.10130 nan  
> RGI50-15.10147 nan  
> RGI50-15.10154 nan  
> RGI50-15.10161 nan  
> RGI50-15.10180 nan  
> RGI50-15.10181 nan  
> RGI50-15.10188 nan  
> RGI50-15.10190 nan  
> RGI50-15.10193 nan  
> RGI50-15.10196 nan  
> RGI50-15.10205 nan  
> #############################  


![dhdt map](https://github.com/dshean/iceflow/blob/master/figs/dhdt_map_outlines.png)

![mass balance map](https://github.com/dshean/iceflow/blob/master/figs/mass_balance_map.png)

![mass balance map](https://github.com/dshean/iceflow/blob/master/figs/mass_balance_map_Gardelle.png)

## Things to improve ##

- keep only polygons that are fully in the raster extent
- add an option to read SLA in a shapefile
- save the results in a text file or in the shapefile