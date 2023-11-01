The `get_channel_type()` function compares the ID wedge to the calibration wedges and associates it with a channel. It prints out the channel number and the associated wavelength. It returns the look-up indices as a tuple where 0 is for channel A and 1 for B. But important is that these indices do not correlate to the channel number add 1 to them to do that.

The returned values can also be looked up in `TelemetryGrabber.get_channel_type`

All possible channels are:
* Channel 1 visible (0.58-0.68 µm)
* Channel 2 near-IR (0.725-1.0 µm)
* Channel 3A near-IR (1.58-1.64 µm)
* Channel 4 infrared (10.3-11.3 µm)
* Channel 5 infrared (11.5-12.5 µm)
* Channel 3B infrared (3.55-3.93 µm)

More information can be found in the [NOAA user guide](https://noaasis.noaa.gov/NOAASIS/pubs/Users_Guide-Building_Receive_Stations_March_2009.pdf) page 81.

