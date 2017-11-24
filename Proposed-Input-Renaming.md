Our input file parameter naming follows no coherent scheme. Whilst the structure has been recently improved, it would make sense if some general improvements were applied. 

Proposed general changes: 

* Variable names should be clear and descriptive, and clearly show what they belong to. This should be prioritised over brevity.

* `.` is used to split up classes/properties, `_` is used as a space. Something like a given wind type's acceleration is a property of the wind, and any variables describing that are properties of the acceleration.

* Standardise booleans to 0/1, with description tag of `Boolean` (instead of (`y=1` or` 0=n,1=y` or `0=off, anything_else=on`).

* Anything specific to the central object becomes `co.`. Any reference to e.g. `wd_rad` can then become `co.radius`.

* Description strings should always be at the end of the line. (e.g. no `Rad_type_for_disk(1=option_1,2=option_2)_to_make_wind`)

* Ideally, wind components in multi-domain systems would be `wind.?.radius_max` but that's not necessary.

* We should have a clear distinction between parameters that apply to a specific domain, and those that apply to all winds. The current input file doesn't make that very clear. Parameters of interest:
  * `Coord.system`: Domain-specific (Pretty sure)
  * `Wind_radiation`: All winds (Unsure)

  We could potentially have system-wide parameters as `wind.all` or `wind.generic`, leaving domain-specific parameters as they are, or switch to `wind.<domain_number>.parameter` for domain params and keep generic ones as `wind.parameter`. For the purpose of the draft below, I use `wind.all`.

Run-through of the `fiducial_agn.pf` parameter file:

| Current Name             | New Name                 | Other Changes            |
| ------------------------ | ------------------------ | ------------------------ |
| System_type              | co.type                  | Previous is a bit out of place? |
| mstar                    | co.mass                  |                          |
| rstar                    | co.radius                |                          |
| ------------------------ | DISK PARAMETERS          | ------------------------ |
| disk.type                | disk.type                |                          |
| Disk_radiation           | disk.radiation           | Boolean                  |
| Rad_type_for_disk()_to_make_wind | disk.radiation_type.ionization |            |
| Rad_type_for_disk()_in_final_spectrum | disk.radiation_type.spectrum |         |
| disk.mdot                | disk.mdot                |                          |
| Disk.temperature.profile | disk.temperature_profile |                          |
| ------------------------ | AGN PARAMETERS           | ------------------------ |
| QSO_BH_radiation(y=1)    | agn.radiation            | Boolean                  |
| Rad_type_for_agn()_to_make_wind | agn.radiation_type.ionization |              |
| Rad_type_for_agn()_in_final_spectrum | agn.radiation_type.spectrum |           |
| lum_agn                  | agn.luminosity           |                          |
| agn_power_law_index      | agn.power_law.index      |                          |
| geometry_for_pl_source   | agn.power_law.geometry   |                          |
| ------------------------ | ALL WIND PARAMETERS      | ------------------------ |
| Wind_radiation           | wind.radiation           | See above                |
| Number.of.wind.components | wind.all.components     |                          |
| Wind_type                | wind.type                |                          |
| Coord.system             | wind.coordinate_system   | See above                |
| Wind.dim.in_x_or_r.direction | wind.cells.x_or_r    |                          |
| Wind.dim.in.z_or_theta.direction | wind.cells.z_or_theta |                     |
| Wind_ionization          | wind.all.ionization      |                          |
| Line_transfer            | wind.all.line_transfer   |                          |
| Surface.reflection.or.absorption | ???              | This is a pretty broad option |
| Thermal_balance_options  | wind.adiabatic_cooling   | Boolean                  |
| ------------------------ | DOMAIN-SPECIFIC PARAMETERS | ------------------------ |
| wind.radmax              | wind.radius.maximum      |                          |
| wind.t.init              | wind.temperature.initial |                          |
| wind.mdot                | wind.mdot                |                          |
| sv.diskmin               | wind.sv.launch_radius.min | (co.radius)             |
| sv.diskmax               | wind.sv.launch_radius.max | (co.radius)             |
| sv.thetamin              | wind.sv.launch_angle.min |                          |
| sv.thetamax              | wind.sv.launch_angle.max |                          |
| sv.mdot_r_exponent       | wind.sv.launch_radius.mdot_exponent | This is a hard one to describe. Suggestions? |
| sv.v_infinity            | wind.sv.velocity.max     |                          |
| sv.acceleration_length   | wind.sv.acceleration.length |                       |
| sv.acceleration_exponent | wind.sv.acceleration.exponent |                     |
| filling_factor           | wind.filling_factor      |                          |
| ------------------------ | ------------------------ | ------------------------ |
| photons_per_cycle        | model.photons_per_cycle  |                          |
| Ionization_cycles        | model.cycles.ionization  |                          |
| spectrum_cycles          | model.cycles.spectrum    |                          |
| Photon.sampling.approach | model.photon_sampling_type |                        |
| ------------------------ | ------------------------ | ------------------------ |
| spectrum_wavemin         | spectrum.wavelength.min  |                          |
| spectrum_wavemax         | spectrum.wavelength.max  |                          |
| no_observers             | spectrum.observers       |                          |
| angle                    | spectrum.observer.angle  | Manage as spec.obs.<num>.angle/phase? |
| spec.type                | spectrum.type            |                          |
| ------------------------ | ------------------------ | ------------------------ |
| reverb.type              | reverb.type              |                          |