## Spectra

Python is intended to produce simulated spectra.  These spectra are all ascii tables intended to be accessible with software packages such as astropy.  

All of the ascii begin with commented headers that contain all of the parameters of associated with a run, along with the date of the run and the specific version of Python used to make the run.  In principle, if one still any of the spectra, one can reproduce the entire run again.

Broad band spectra are created from the last ionization cycle.  Detailed are calculated from all of the spectral cycles.

For a model with root name cv, the following broadband spectra will be created:

* cv.spec_tot - various spectr
* cv.log_spec_tot
* cv.spec_tot_wind
* cv.log_spec_tot_wind

**.spec_tot** - an ascii file that contains various spectra from the ionization-calculation phase of the program on a linear frequency scale . The first few lines of the file (omitting the header are as follows:
```
    # Freq.        Lambda  Emitted  Star+BL  Disk     Wind     HitSurf  Scattered
    3.023938e+14 9913.975 1.07e+33 2.03e+31 1.05e+33 1.05e+30 4.11e+31        0
    3.049952e+14 9829.418  1.1e+33 2.24e+31 1.07e+33 3.97e+30 4.42e+31        0
     3.075965e+14 9746.292 1.09e+33  2.1e+31 1.07e+33 1.22e+30 3.63e+31        0
    3.101978e+14 9664.559 1.11e+33 1.97e+31 1.09e+33 1.33e+30 4.34e+31        0
     3.127991e+14 9584.186 1.08e+33 2.03e+31 1.06e+33 1.27e+30 4.75e+31        0
```
The first two columns are fairly obvious. Lambda is in Angstroms. The remainder indicate the luminosity of the system in specific bands. Emitted is the total emergent spectrum, Star+BL is the emergent spectrum from photons bundles originating on the Star or BL, Disk and Wind are the same for photons originating in the disk and wind respectively. HitSurf represents photons that did not escape the system but ran into a boundary, and Scattered are photons that somewhere along their path out of the system were actually scattered.

**.log_spec_tot** - an ascii file which contains the same information as .spec_tot, but with a logarithmically space frequency intervals. This gives better sampling of the SED in a lot of cases and is much better for plotting things such as the input spectrum.

**.spec_tot_wind ** - identical to .spec_tot but just including photons that were generated in the wind or scattered by the wind

**.log_spec_tot_wind ** A logarithmic version of .spec_tot_wind


* cv.spec_tot
* cv.log_spec_tot
* cv.spec_tot_wind
* cv.log_spec_tot_wind





