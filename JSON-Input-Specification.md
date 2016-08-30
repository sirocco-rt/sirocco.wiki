This is the development page for the alternate .JSON input file format for Python. 
# TOP LEVEL GROUPS
* `simulation_parameters`: Used for simulation-wide physics switches and numerical details.
* `spectrum`: Used for setting the properties for the output spectra
* `reverberation`: Optional. Used for setting the properties for any reverb outputs.
* `diagnostics`: Optional. Used for setting advanced diagnostics.
* `compact_object`: Root of the simulation geometry. Describes the central object.

**ALTERNATE TOP-LEVEL GROUPS:**
* **ionisation**: Break the simulation_parameters entries specific to ionisation cycles out into a separate group. Conceptually good but this group would be small; probably only ionisation mode and adiabatic transfer setting. Potentially `ionisation_cycles` too, but it feels like that should be in the same group as `photons_per_cycle`

# SIMULATION PARAMETERS
* `photons_per_cycle`: Int
* `ionisation_cycles`: Int
* `spectral_cycles`: Int
* `adiabatic_transfer`: Bool, default *true*. Replacement for `Thermal_balance_options(0=everything.on,1=no.adiabatic)`
* `ionisation_mode`: Char. Can be either a filename for a fixed concentration, or
    * 1 ="OTS"/"On The Spot"
    * 2 = "LTE"/"Local Thermodynamic Equilibrium"
    * 3 = "recalc_bb"/"recalculate_bb"/"ML"/"Mazzali Lucy"
    * 6 = "pairwise_bb"/"MLP"/"ML Pairwise"/"Mazzali Lucy Pairwise"
    * 7 = "pairwise_pow"/"PSM"/"Pairwise Spectral Model"
    * 8 = "matrix_bb"/"MLM"/"Mazzali Lucy Matrix"
    * 9 = "matrix_pow"/"PM"/"Pairwise Matrix" 
    * It is possible to just scan the string for keywords, so "Mazzali Lucy" =~ "Lucy Mazzali". The *python.json* output file produced for each run would expand contractions or legacy terms to the full final description, and add a comment line that detailed the range of options. It could also detail what each actually was?
* `line_transfer_mode`: Char. The *setup2.c* file details that we had previously considered breaking this down, as it encompasses 3 settings; matom mode, scatter mode, and energy transfer mode. If split, the modes would be:
    * `scatter_mode`:  Char
        * "Iso"/"Isotropic"
        * "Aniso"/"Anisotropic"
        * "Broad Aniso"/"Thermally Broadened Anisotropic"
    * `line_mode`: Char
        * "Abs"/"Absorption"/"Pure Absorption"
        * "Scattering"/"Pure Scattering"
        * "Single"/"Single Scattering"
        * "Escape"/"Trapping"/"Radiation Trapping"
    * `macro_atom_mode`: Bool/char, default *false*
        * *false*
        * "Simple"
        * "Full"/*true*

