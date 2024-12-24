## Summary
Inpop is a compact Python library for calculating planetary positions using the high precision INPOP ephemerides.
INPOP ephemerides are produced and published by IMCCE (https://ftp.imcce.fr/pub/ephem/planets/). Published INPOP files contain Chebyshev coefficients for the position of the solar system bodies as well as the libration angles of the moon.

Since the underlying models are based in general relativity recent INPOP files also contain time transformations, making INPOP a 4D ephemeris. INPOP files are available in the TCB or TDB timescales. TCB files contain the transformation TCG-TCB (TCGmTDB) and TDB files contain the transformation TT-TDB (TTmTDB). Furthermore, files are published in big-endian and little-endian byte order and in a -100/+100 year time span and a -1000/+1000 year time span. Files of the latter type do not support the time scale transformations needed for the high precision applications. The Inpop library aims to support all INPOP binary (.dat) files.

This library is not part of the INPOP distribution and has no connection with IMCCE.

## Requirements
This library depends on Numpy. Having Numba installed will result in a speedup when the file is loaded into memory.

## Provided
The library provides a single class: Inpop. Besides the properties mentioned it also computes the derivatives by evaluating the derivative of the Chebyshev polynomials. 

## User guide
An Inpop constructor is called with a binary INPOP (.dat) file name as its argument:

`from inpop import Inpop`

`inpop = Inpop("inpop21a_TDB_m100_p100_tt.dat")`

This will open the disk file, read the contents into memory and close the file. When the file is in memory calculations will be accelerated by the LLVM compiler through Numba. If Numba is not available on the system the speedup by holding the file in memory will be smaller. It is also possible to keep the data fully on disk and use seek operations to read the data into buffers:

`from inpop import Inpop` \
`inpop = Inpop("inpop21a_TDB_m100_p100_tt.dat", load = False)`

Since 200 year INPOP files are only ~20MB in size the default is to read the file into memory. Once the file is opened or loaded we can inspect the time range for which the file has data:

`print(inpop.jd_beg, inpop.jd_end)` \
`2414105.0 2488985.0`

The time range is given in Julian days in the ephemeris time scale (TDB or TCB). The time scale of this file is TDB:

`print(inpop.timescale)` \
`TDB`

The following important constants are always present:

`print(inpop.AU, inpop.EMRAT)` \
`149597870.7 81.30056789872074`

Besides these constants INPOP files have a constant record which can be accessed through a dictionary:

`print(inpop.constants)` \
`{'KSIZER': 1226.0, 'VERSIO': 21.1, 'FVERSI': 0.0, 'FORMAT': 11.0, 'UNITE': 1.0, 'TIMESC': 0.0, 'REDATE': 2021.0624, 'CLIGHT': 299792.458, 'GM_Mer': 4.91248045036476e-11, ...`

The constant record contains up to 400 values used during the ephemeris integration:

`print(len(inpop.constants))` \
`400`

### The `info()` method
Further details about the internals of the file can be obtained through the `info` member function:

`INPOP file             inpop21a_TDB_m100_p100_tt.dat` \
`Byte order             Little-endian` \
`Label                  ['INPOP21a', '', '']` \
`JDbeg, JDend, interval 2414105.0, 2488985.0, 32.0` \
`record_size            1226` \
`num_const              400` \
`AU, EMRAT              149597870.7, 81.30056789872074` \
`DENUM                  100` \
`librat_ptr             [819  10   4]` \
`TTmTDB_ptr             [939  12   8]` \
`version                21.1` \
`fversion               0.0` \
`format                 11.0` \
`KSIZER                 1226` \
`UNITE                  1` \
`has_vel                False` \
`has_time               True` \
`has_asteroids          False` \
`unit_pos               au` \
`unit_vel               au/day` \
`unit_time              s` \
`unit_angle             rad` \
`timescale              TDB`

All of these are instance variables. As can be seen this file has a time conversion from TT to TDB (has_time is True) and units of position, velocity, time and angle are au, au/day, seconds and radians respectively. The latter is always the case, even if UNITE == 0 (meaning km and km/day). In that case the units will be automatically converted to au and au/day.

### `__str__()`

Abobe information can be obtained by:

`print(inpop)`

### `PV(jd, target, center)`
This method computes the state of a solar system body, the target, with respect to a center at time jd. jd is the Julian date in the ephemeris time scale (TDB or TCB). target and center are integers from 0 to 12. The state vectors are returned as a numpy array [P, V] of type np.double. P and V are both 3-vectors containing the position and velocity respectively. The encoding for the target and the center is as follows:

` 0 mercury` \
` 1 venus` \
` 2 earth` \
` 3 mars` \
` 4 jupiter` \
` 5 saturn` \
` 6 uranus` \
` 7 neptune` \
` 8 pluto` \
` 9 moon` \
`10 sun` \
`11 ssb` \
`12 emb`

If the above strings are passed to `PV` they will be converted automatically to the integer codes. As an example, the position of the moon with respect to the earth on January 1 2000 at 12:00 TDB time was:

`print(inpop.PV(2451545.0, 'moon', 'earth'))` \
`[[-0.00194928 -0.00178289 -0.00050871]` \
` [ 0.00037167 -0.0003847  -0.00017403]]`

The first row is the position in AU, the second row the velocity in AU/day. To obtain high numerical precision these positions were not converted to ICRF solar system coordinates but the calculation was kept in the earth-moon barycenter to avoid subtracting two similar numbers.

The distance between the moon and the earth at that moment was:

`import numpy as np` \
`print(np.linalg.norm(inpop.PV(2451545.0, 'moon', 'earth')[0] * inpop.AU))` \
`402448.639909  # km`

