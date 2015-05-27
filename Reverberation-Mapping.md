Python's new reverberation mapping option is set up to produce a *.delay_dump* output file containing details of each scattering photon, that can be post-processed by the separate **bindata** utility to produce velocity-resolved transfer function plots. It calculates delays by tracking photon paths through the wind, and converting the distance into a delay relative to photons travelling directly from the central source to each observer.

# Running Python in RV mode
There are 2 optional RV modes included in Python, both accessed by the *reverb.type* keyword, expected to be positioned in-file just after the *spec.type* keyword. Valid options for *reverb.type* are:

0. **No reverberation mapping:** No output file produced.
1. **Photon-based reverberation mapping:** Delay is calculated from distance travelled on a photon-by-photon basis. Photons generated in the wind are assumed to correlate with photons travelling directly from the central source, and have a starting 'path length' of the direct distance to the central source.
2.  **Wind-based reverberation mapping:** In the last cycle of the ionisation phase, the distribution of paths entering each wind cell is recorded, and binned into *reverb.path_bins* bins. During the spectral phase, the paths of photons generated in the wind are drawn from this distribution, with the probability of a given bin weighted by the total flux in it, and the position within a bin randomly generated. The code also outputs the average path to each cell (and the average delay to each observer) in *.vtk* format for use in **VisIt** or **Paraview**, projected from 2d into 3d using *reverb.theta_bins* radial bins. This setting is purely used for visualisation.

The resulting output file may be large for large runs- for ~1e8 photons, it will be on the order of GB. It is encouraged to make use of the **Select_specific_no_of_scatters_in_spectra** setting to limit file size. Singly-scattered photons result in the clearest output transfer functions (though it is possible to exclude multiply-scattered photons in post-processing).

# Postprocessing RV data
The output  *.delay_dump* data file is ASCII column data, with titles included in the file. A FORTRAN-90 command line utility, **bindata**, has been produced to make easy use of it- and can be found on git [here](https://github.com/smangham/bindata). Help on the command line options can be found by running **bindata** without any arguments. A typical call may be:

    bindata -i filename -d 50 100 -v 1450 1650 -p 10 50 -s 1 2 -obs 3 4 -e -a

Where:

* **-i** Input file.
* **-d** Bin dimensions (wavelength, path). *100x100 by default.*
* **-v** Wavelength range.
* **-p** Path range.
* **-s** Scatter range. *All scatters by default.*
* **-obs** Observer range to plot. *Observer 0 by default.*
* **-e** Use extracted photons. *Use non-extracted by default.*
* **-a** Use all scattered photons. *Uses only line scattered photons by default.*

Default output is an *.eps* file as *input_file.eps*. If more than 1 observer is required, they will be output as *input_file.observer.eps*. The output file root can be specified using **-o** instead.

The output plot is produced from binned datafiles generated, fed to **gnuplot**, then deleted. To retain the files, run with the **-m** (for messy) flag. The plots can be altered with the following flags:

* **-nk** No colour key. *Colour key for intensity in ergs/s is plotted by default.*
* **-nl** No log- plot colour key linearly. *Default is logarithmic colour scale.*
* **-nt** No ticks. *By default tick numbers are added to the axis.*

For plots of thin disk geometries, **bindata** supports the option of reweighing them to a power law brightness function (e.g. for comparison with plots from Welsh & Horne). For this to work, in addition to the parameters from above the radius of the disk and reweighing parameters must be specified using:

    bindata -i filename -r 1e16 1e17 -rwp -1.5 -rwb 50 -bl 

Where the flags included are:
* **-r** Minimum and maximum disk radius.
* **-rwp** Power law to reweigh to.
* **-rwb** Radial bins to reweigh using. *By default, 100 bins are used.*
* **-bl** Space bins logarithmically. *Default spacing is linear.*