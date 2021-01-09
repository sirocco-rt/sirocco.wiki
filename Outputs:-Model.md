**Deprecated See ReadTheDocs**

As Python is run, it repeatedly writes out two binary files that contain essentially all information about the wind as calculated in the ionization phase of the program, along with status of the program at the last point where the file was written.  These files along with the parameter file are sufficient to restart the program, if for example, one wants to check point the program after a certain time, and restart where one left off, or to add spectral cycles to get better spectra.

**.wind_save** - a binary file that contains essentially all information about the wind including ion densities, temperatures, and velocities in each cell, along with status of the program at the last point where the file was written.  

**.spec_save** - a binary file that contains all of the information about the spectra that have created.  This file is not of interest to users directly.  It is used when restarting 

Two routines exist as part of the Python distribution allow the user to gain insight into the actual model

* windsave2table (executed from the command line with "windsave2table rootname" produces a set of standard set ascii tables that that show for each grid cell quanties such as wind velocity, ne, temperatures, and densities of prominent ions.
* py_wind (executed from the command line with "py_wind rootname") that allow the user to query for information about the model interactively.  The results can be written to ascii files for future reference






This file can be read with the routine py_wind, where you can see and print out parameters such as the fraction ionization of CIV in ascii or fits-formats.