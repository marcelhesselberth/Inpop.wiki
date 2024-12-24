# Summary
Inpop is a compact Python library for calculating planetary positions using the high precision INPOP ephemerides.
INPOP ephemerides are produced and published by IMCCE (https://ftp.imcce.fr/pub/ephem/planets/). Published INPOP files contain Chebyshev coefficients for the position of the solar system bodies as well as the libration angles of the moon. Since the underlying models are based in general relativity recent INPOP files also contain time transformations, making INPOP a 4D ephemeris. INPOP files are available in the TCB or TDB timescales. TCB files contain the transformation TCG-TCB (TCGmTDB) and TDB files contain the transformation TT-TDB (TTmTDB). Furthermore, files are published in big-endian and little-endian byte order and in a -100/+100 year time span and a -1000/+1000 year time span. Files of the latter type do not support the time scale transformations needed for the high precision applications. The Inpop library aims to support all INPOP binary (.dat) files.

This library is not part of the INPOP distribution and has no connection with IMCCE.

# Requirements
This library depends on Numpy. Having Numba installed will result in a speedup if the file is loaded into memory.

# Provided
Inpop provides a single class: Inpop.

# User guide
An Inpop constructor is called with a binary INPOP (.dat) file as its argument:

`from inpop import Inpop

inpop = Inpop("inpop21a_TDB_m100_p100_tt.dat")`
