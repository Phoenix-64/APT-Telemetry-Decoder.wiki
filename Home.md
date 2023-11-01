Here you can find info on how to use all available functions.


### Getting Started:
To use the decoder after importing it, `from apt_tele_decode import TelemetryGrabber`, you first need to create a class instance of the `TelemetryGrabber()`.
You need to specify a path to the image file you would like to decode and if you want to use the temperature calibration you also need to specify the satellite that transmitted the image. This is important for accurate calibrations because the coefficients vary with the satellite.
* 0 --> NOAA 15
* 1 --> NOAA 18
* 2 --> NOAA 19 

An example for NOAA 18 would be:

`grabber = TelemetryGrabber("raw1.png", 1)`


### Interpreting the data:
A detailed description of the data recovered and its construction can be found in the [NOAA user guide](https://noaasis.noaa.gov/NOAASIS/pubs/Users_Guide-Building_Receive_Stations_March_2009.pdf).

### Help, it is not working:
if anything is not working but no errors pop up one should call the `visualize_telemetry()` telemetry function to see if the frames where correctly picked up it should look like this [image](https://github.com/Phoenix-64/APT-Telemetry-Decoder/wiki/Visualize-telemetry). More info on this function can be found on its page

### Available functions:
* [correct_img_lvls()](https://github.com/Phoenix-64/APT-Telemetry-Decoder/wiki/Correct-image-levels)
* [generate_space()](https://github.com/Phoenix-64/APT-Telemetry-Decoder/wiki/Generate-Space-Data)
* [generate_telemetry()](https://github.com/Phoenix-64/APT-Telemetry-Decoder/wiki/Generate-Telemetry)
* [get_channel_type()](https://github.com/Phoenix-64/APT-Telemetry-Decoder/wiki/Get-channel-type)
* [temp_calib()](https://github.com/Phoenix-64/APT-Telemetry-Decoder/wiki/Temperature-calibration)
* [falsecolor_temp()](https://github.com/Phoenix-64/APT-Telemetry-Decoder/wiki/Temperature-falscolor-view)
* [visualize_telemetry()](https://github.com/Phoenix-64/APT-Telemetry-Decoder/wiki/Visualize-telemetry)


![grafik](https://github.com/Phoenix-64/APT-Telemetry-Decoder/assets/52720948/72c483f1-7ae7-4460-ba86-4c940e260fda)

