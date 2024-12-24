# Summary
Inpop is a compact Python library for calculating planetary positions using the high precision INPOP ephemerides.
INPOP ephemerides are produced and published by IMCCE (https://ftp.imcce.fr/pub/ephem/planets/). Published INPOP files contain Chebyshev coefficients for the position of the solar system bodies as well as the libration angles of the moon.

Since the underlying models are based in general relativity recent INPOP files also contain time transformations, making INPOP a 4D ephemeris. INPOP files are available in the TCB or TDB timescales. TCB files contain the transformation TCG-TCB (TCGmTDB) and TDB files contain the transformation TT-TDB (TTmTDB). Furthermore, files are published in big-endian and little-endian byte order and in a -100/+100 year time span and a -1000/+1000 year time span. Files of the latter type do not support the time scale transformations needed for the high precision applications. The Inpop library aims to support all INPOP binary (.dat) files.

This library is not part of the INPOP distribution and has no connection with IMCCE.

# Requirements
This library depends on Numpy. Having Numba installed will result in a speedup when the file is loaded into memory.

# Provided
Inpop provides a single class: Inpop. Besides the properties mentioned it also computes the derivatives by evaluating the derivative of the Chebyshev polynomials. 

# User guide
An Inpop constructor is called with a binary INPOP (.dat) file name as its argument:

`from inpop import Inpop`

`inpop = Inpop("inpop21a_TDB_m100_p100_tt.dat")`

This will open the disk file, read the contents into memory and close the file. When the file is in memory calculations will be accelerated by the LLVM compiler through Numba. If Numba is not available on the system the speedup by holding the file in memory will be smaller. It is also possible to keep the data fully on disk and use seek operations to read the data into buffers:

`from inpop import Inpop`

`inpop = Inpop("inpop21a_TDB_m100_p100_tt.dat", load = False)`

Since 200 year INPOP files are only ~20MB in size the default is to read the file into memory. Once the file is opened or loaded we can inspect the time range for which the file has data:

`print(inpop.jd_beg, inpop.jd_end)`

`2414105.0 2488985.0`

The time range is given in Julian days in the ephemeris time scale (TDB or TCB). The time scale of this file is TDB:

`print(inpop.timescale)`

`TDB`

The following important constants are always present:

`print(inpop.AU, inpop.EMRAT)`

`149597870.7 81.30056789872074`

Besides these constants INPOP files have a constant record which can be accessed through a dictionary:

`print(inpop.constants)`

`{'KSIZER': 1226.0, 'VERSIO': 21.1, 'FVERSI': 0.0, 'FORMAT': 11.0, 'UNITE': 1.0, 'TIMESC': 0.0, 'REDATE': 2021.0624, 'CLIGHT': 299792.458, 'GM_Mer': 4.91248045036476e-11, ...`

The constant record contains up to 400 constants used during the ephemeris integration:

`print(len(inpop.constants))`

`400`

