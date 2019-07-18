Determining whether Python has run successfully from a a scientific point of view depends very specifically on one's goals.  Did the spectra turn out to be what one expected?  Here by evaluation we mean, did my run complete without significant errors and did the ionization structure converge to a "steady state" given the number of ionization cycles, the number of photons, and the frequency distributions of the photons we chose.  

# Errors

Python is designed to continue to run unless something catastrophic happens.  As it runs, it logs error messages that can be found in the .diag files.  These messages are a combinations of warnings, and/or unusual occurances, that if they start occurring often suggest a real problem.

These error messages are all of the form:

```
Error: wind2d: Cell   0 ( 0, 0) in domain 0 has 1 corners in wind, but zero volume
```

that is they begin with the word Error. followed by the subroutine in the code where the error occurred followed by what is hopefully a helpful.  If one is concerned about a particular message, one can hopefully determine what is happening by looking for that message in the log files.

Python keeps a count of the number of times a particular message has occurred and at the end of the program 