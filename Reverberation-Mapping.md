Python's new reverberation mapping option is set up to produce a *.delay_dump* output file containing details of each scattering photon, that can be post-processed by the separate **bindata** utility to produce velocity-resolved transfer function plots. It calculates delays by tracking photon paths through the wind, and converting the distance into a delay relative to photons travelling directly from the central source to each observer.

# Running Python in RV mode
There are 3 optional RV modes included in Python. They are
* **Photon-based reverberation mapping:** Delay is calculated from distance travelled on a photon-by-photon basis. Photons generated in the wind are assumed to correlate with photons travelling directly from the central source, and have a starting 'path length' of the direct distance to the central source.
*  **Wind-based reverberation mapping:** Once a sufficient proportion of the cells have converged (`geo.reverb_fraction_converged`, 0.9 by default), in all following cycles of the ionisation phase the distribution of paths of photons undergoing continuum absorption in each wind cell is recorded and binned. During the spectral phase, the paths of photons generated in the wind are drawn from this distribution, with the probability of a given bin weighted by the total flux in it, and the position within a bin randomly generated.
* **Macro-atom based reverberation mapping:** As with the wind-model, this records the distribution of paths of photons undergoing continuum absorption in each wind cell. It also records the distribution of paths of photons that excite macro-atoms to the upper levels of a range of specified macro-atom lines (i.e. for Ha, activations of Hydrogen matom level 3). When a photon is released in one of the specified macro-atom lines, it draws its initial path from this distribution. In most cases, this gives very similar results to the wind-based mode.

The resulting output file may be large for large runs- for ~1e8 photons, it will be on the order of GB. It is encouraged to make use of the **Select_specific_no_of_scatters_in_spectra** setting to limit file size. Singly-scattered photons result in the clearest output transfer functions (though it is possible to exclude multiply-scattered photons in post-processing).

# PARAMETERS
The full list of parameters and options follows. It is shown hierarchically- everything at the top level *must* be included, if an option is selected all mandatory parameters it enables are shown under it.

* `reverb.type int`:
    * `0` **Off**
    * `1` **Photon**
    * `2` **Wind**
        * `reverb.path_bins`: **Int**. The path distributions in each wind cell have this many bins. Should be on the order of 1000-10000. Higher values may lead to memory issues, lower values result in a characteristic 'striping' effect.
    * `3` **Matom**
        * `reverb.path_bins int`: As above.
        * `reverb.matom_lines int`: Number of macro-atom lines to track.
        * `reverb.matom_line int:int:int:int`: Element:Ion:Upper level:Lower level of the transitions to track.  
* `reverb.disk_type int`: Controls how the starting paths for photons generated in the disk are chosen.
    * `0` **Correlated:** Disk photons are generated with paths equal to their distance from the origin. This assumes that disk emission is correlated with the central source. Use this unless there is a very good reason not to.
    * `1` **Uncorrelated:** Disk photons are generated with paths of 0. This assumes disk emission is entirely uncorrelated with the central source. 
    * `2` **Ignored:** Disk photons are generated as option 0, correlated, but are ignored when generating wind path distributions.
        * *Exists for diagnostic/exploratory purposes*
        * *WIND OR MATOM MODE ONLY*
    * `reverb.filter_lines int`: Whether or not to shrink the size of the output `.delay_dump` file by excluding some photons.
        * ` 0` **Off**
        * `-1` **Filter continuum:** Does not include continuum photons (last scattered resonance of '-1') in the output`.delay_dump` file. If you are only interested in specific lines, this **dramatically** shrinks the output file.
        * `>0` **Filter lines:** Include only photons from the lines listed in the output `.delay_dump` file. Followed by that number of `reverb.filter_line` entries as below. Automatically includes entries from `reverb.matom_lines` if present.
            * `reverb.filter_line`: **Int**. Uses the Python internal line number.
            * *TO DO: Switch to use either frequency or Element:Ion:Upper:Lower notation.*
* `reverb.visualisation int`: A range of options for visualising reverberation data are available. These options are only available in **Wind** or **Matom** mode.
    * `0` **Off**
    * `1` **VTK:** Outputs to a `.vtk` 3d visualisation file, openable with software like **VisIt** or **Paraview**. This shows the average flux and typical paths to the observers for each cell within the model. 
        * `reverb.angle_bins int`: The cylindrically-symmetric wind is transformed into a 3d model with this angular resolution. 100 is a reasonable value.
    * `2` **Dump cells:** Outputs a breakdown of the wind path distributions within a list of cells.
        * `reverb.dump_cells int`: Number of cells to dump.
        * `reverb.dump_cell float:float`: X and Z position of each cell to dump, i.e. `1e15:7.1e14`

# POSTPROCESSING
The output  `.delay_dump` data file is ASCII column data, with titles included in the file. A FORTRAN-90 command line utility, **bindata**, has been produced to make easy use of it- and can be found on git [here](https://github.com/smangham/bindata/wiki). Help on the command line options can be found by running **bindata** without any arguments.