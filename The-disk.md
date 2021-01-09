**This page is deprecated. See ReadTheDocs instead**

Most systems will contain a disk.   

The parameters describing the disk are typically:

```
Disk.type(none,flat,vertically.extended)                 flat
Disk.radiation(yes,no)                          yes
Disk.rad_type_to_make_wind(bb,models)                   bb
Disk.temperature.profile(standard,readin)             standard
Disk.mdot(msol/yr)                         5
Disk.radmax(cm)                            1e17
```

A disk can be either flat or vertically extended.  A verticall extended disk has a height which follows a power law function of radius, and if this option is selected, additional parameters will need to be provided to describe the power law index and the height of the disk at its outer radius

The temperature profile can either be than of a standard Shakura-Sunyaev disk, or one can provide a temperature profile from a file.  (Disk.mdot will be requested even in this case, since it is generally needed as part of the specification of the wind.)

The format for reading the disk temperature profile into the program is a simple ascii file, with radius in cm in the first column, and temperature in the second column.  (Comment lines beginning with # will be ignored.) Temperatures between radii are linearly interpolated.

Very few checks are provided for determining whether the a user-supplied profile are provided.  If the temperature profile does not cover the full disk, an error message will be printed out, but the program wil continue to run. Regions outside the portion covered will be treated as if they were a portion of a standard steady state disk.  If one desires to prevent a region of the disk from radiating, that region of the disk should have temperatures set to zero.  