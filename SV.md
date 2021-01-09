**This page is deprecated.  Information has been moved to ReadTheDocs**

[Shlosman & Vitello 1993](https://ui.adsabs.harvard.edu/abs/1993ApJ...409..372S/abstract) were among the first to attempt to model cataclysmic variables in terms of a biconical outflow.  Our slightly generalized version of their wind model is incorporated into Python, and is specified with the following parameters.

```
Wind.mdot(msol/yr)                         1e-9
SV.diskmin(units_of_rstar)                 4
SV.diskmax(units_of_rstar)                 12
SV.thetamin(deg)                           20
SV.thetamax(deg)                           65
SV.mdot_r_exponent                         0
SV.v_infinity(in_units_of_vescape          3
SV.acceleration_length(cm)                 7e10
SV.acceleration_exponent                   1.5
SV.v_zero_mode(fixed,sound_speed)                  fixed 
SV.v_zero(cm/s)                                                6e5
```

In the SV model, the wind emerges from the disk between "diskmin" and "diskmax" at angles which range from "thetamin" to "thetamax".  

Streamlines have a poloidal velocity (in the x-z plane) given by 

Momentum conservation 