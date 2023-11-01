The `temp_calib()` function uses the calibration data and satellite number to generate mapping values in the range 0 through 256 that then can be used to map the level-corrected image to a Kelvin range.

It also returns these values. Especially the upper ones can be of nan type this needs to be kept in mind when using them for mapping

`Te = temp_calib()`

A detailed description of the method used can be found in the [NOAA KLM user guide](https://www.star.nesdis.noaa.gov/mirs/documents/0.0_NOAA_KLM_Users_Guide.pdf) chapter 7.1.2.2 page 279