The `generate_telemetry()` function decodes the telemetry strip and returns it. It is only useful if you just want to get the telemetry values. For everything else, it is automatically internally called.

`telemetry = grabber.generate_telemetry()`

The telemetry is returned as a tuple containing the final telemetry data array of both strips on index 0 and the raw values on index 1.

So to get the telemetry of Channel A, left side, you can do the following: 

`tel_a = grabber.generate_telemetry()[0][0]`
