# Download the rgi_hma.* files on the Google drive

from geoutils import geovector as vect

import georaster as raster

import matplotlib.pyplot as plt


# inputs

dhfile = 'path/to/raster'

RGI_file = 'rgi_hma.shp'

# create a georaster object

dh_ds = raster.SingleBandRaster(dhfile)

# create a geovector object that is cropped to the raster extent

outlines = vect.SingleLayerVector(RGI_file)

outlines.layer.SetAttributeFilter('AREA>5')    # keep only glaciers larger than 5 km2

outlines.crop2raster(dh_ds)

outlines.read()

# display polygons

outlines.draw()

plt.show()


# create mask

mask = outlines.create_mask(dh_ds)

# display mask

plt.imshow(mask)  # 0 off glaciers, 255 on glaciers

plt.show()
