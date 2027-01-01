# rrfs-model-atmosphere-repo

NOAA's Rapid Refresh Forecast System (RRFS) over Alaska at 3 km and over Hawaii and Puerto Rico at 2.5 km, as gridded data for the oceansensing.org ocean map: the radar reflectivity it forecasts, the precipitation rate, wind gusts, the 2 m air temperature and dew point, how warm it feels, convective available potential energy and the 10 m wind, for Alaska smoke near the ground and the depth of snow on the ground, and for Hawaii and Puerto Rico visibility and the cloud ceiling above the ground, hourly from a day behind to two days ahead.

Updated hourly.

## Sources and credits

NOAA Rapid Refresh Forecast System (RRFS), from NOAA's open data on AWS, registry entry <https://registry.opendata.aws/noaa-rrfs-ops/>. The data here is not original, unaltered NOAA data: it is laid on grids of 0.03° by 0.06° and of 0.02° and rounded, the ceiling's height is taken from the model's ground, and how warm it feels is worked out here from the model's temperature, dew point and wind, and is not a NOAA product.
