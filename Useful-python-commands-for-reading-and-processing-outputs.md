**Reading a spectrum file:**

With the new (as of November 2014) file formats which are consistent with astropy, one can read a spectrum, or spec_tot file with the following commands

    from astropy.io import ascii
    spectrum = ascii.read(filename)

Or alternatively use

    import py_read_output as rd
    spectrum = rd.read_spectrum(filename)

one can then plot e.g. wavelength and emitted with

    plot(spectrum["Wavelength"], spectrum["Emitted"])











    