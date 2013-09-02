Python has a number of standard models used for testing. The most important ones are described here.

**QSO fiducial model**

This is the fiducial model described be Higginbottom et al. (arXiv:1308.5973). It is the benchmark BALQSO model, and the first published to include a treatment of X-rays.

File: run110e.pf

Key quantities:
* 1e9 solar mass black hole
* mdotwind = mdotacc = 5 msol / yr
* 2-10Kev luminosity = 

**SV Schlosman & Vitello Model**

This model was first described by Schlosman & Vitello 1993, but is also included in the Long & Knigge 2002 paper as one of the first test cases of Python.

File, model with Luxy Mazzali ionization solver: svtest_1.pf
File with PPL ionization solver: svtest_2.pf

**1D Supernova Model**

This was a model developed by S. Sim for comparison with TARDIS, a supernova RT code. 

File: 1d_sn.pf

**YSO macro atom model**

This is Model A from Sim et al. 2005 and is described there. Note that a number of bugs were discovered which cause some key differences from the S05 results.

File: yso.pf

