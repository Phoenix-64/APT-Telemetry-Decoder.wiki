The `correct_img_lvls()` function corrects the image values according to the calibration wedges. The telemetry and space values are automatically updated. It also returns this image.
One can pass it an alternative lut output mapping to adjust the contrast. It needs to be a list with 9 values in range 0 trough 255. If you want to use the image for temperature calibration the original needs to be used.

`img = grabber.correct_img_lvls(lut=lut)`

More details can be found on page 84 of the [NOAA user guide](https://noaasis.noaa.gov/NOAASIS/pubs/Users_Guide-Building_Receive_Stations_March_2009.pdf).

![grafik](https://github.com/Phoenix-64/APT-Telemetry-Decoder/assets/52720948/10321e02-e284-48d4-b9a8-b2add8b3f4dd)
