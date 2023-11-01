The `falsecolor_temp()` function optionally takes a colour map name as a string, filter size and whether one wants colour bars or not.
Possible cmap values can be found in the [matplotlib](https://matplotlib.org/stable/gallery/color/colormap_reference.html) documentation, the default is jet. It returns the temperature images as a list.

`temp_images = grabber.falsecolor_temp(cmap="jet", filter_size=6, bars=True)`


In the figure, the temperature values under the cursor can be read in the top right corner of the image.

