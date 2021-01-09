**This is deprecated.  The information has been transferred to ReadTheDocs**


[Knigge, Woods & Drew (1995)](https://ui.adsabs.harvard.edu/abs/1995MNRAS.273..225K/abstract) developed a parameterization for a bi-conical flow, which in slightly modified form is built into Python.  The variables that must be defined are as follows:
 
```
Wind.mdot(msol/yr)        1e-9
KWD.d(in_units_of_rstar)        16.0
KWD.mdot_r_exponent        1.0
KWD.v_infinity(in_units_of_vescape)        3.0
KWD.acceleration_length(cm)        10000000000.0
KWD.acceleration_exponent                       1.5
KWD.v_zero(multiple_of_sound_speed_at_base)                    1
KWD.rmin(in_units_of_rstar)                       1
KWD.rmax(in_units_of_rstar)                 55.6329
```

