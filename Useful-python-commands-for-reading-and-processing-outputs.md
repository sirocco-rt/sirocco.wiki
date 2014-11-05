### Astropy

To read ASCII outputs, Python mostly uses the astropy.io.ascii module. To install astropy type

    pip install astropy

or visit the [astropy website](http://www.astropy.org/)

With the new (as of November 2014) file formats which are consistent with astropy, one can read a spectrum, or spec_tot file with the following commands

    from astropy.io import ascii
    spectrum = ascii.read(filename)

one can then a spectrum with the column headings, e.g.

    plot(spectrum["Lambda"], spectrum["A10P0.50"])

and view the column headings with 

    print s.colnames                      


### Using py_read_output.py

Alternatively, the py_progs folder contains some programs for reading outputs. Add the py_progs folder to your $PYTHONPATH and import the module:

    import py_read_output as rd

**Read a spectrum:** Reads into an astropy.table.table.Table object

    spectrum = rd.read_spectrum(filename)

one can then plot a spectrum as above

    plot(spectrum["Lambda"], spectrum["A10P0.50"])

**Read a wind file:** Returns masked arrays

    x,z,ne = rd.read_pywind("sv.ne.dat")

contour plots can then be created with 

    contourf(z,x,ne)      # note that contourf takes z as first argument

**Read a parameter file:** Reads into a dictionary object

    pf = rd.read_pf("sv")

View the disk mdot rate

    print pf['disk.mdot(msol/yr)']











    