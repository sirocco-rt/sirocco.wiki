With more us of us working on python we need to talk about some coding standards, etc  We do not need to do https://github.com/agnwinds/python/wiki/Coding-Standards/_editthings the way ksl has always done them, but we do need to agree that this is what we will do.   Issues include documentation of code, how do we add and then remove test code, how long do we keep old code around, etc.  It is a good time to do this if we are also going to use something like github.


## Documentation within the code itself

Generally, each file used in python should begin with a Doxygen header that indicates the general purpose of a file.  Each function should have it's own Doxygen header.

Knox and Nick have tended to comment old code out, with the words old to leave remnant code around.  It's possible that github will get rid of this

## Style

Knox used a the **beautifier** on linux to put the code into a common appearance.  I don't believe Nick does this, and Knox has not done it recently. We probably should do this again, but we need a "beautifier" routine that works on all systems and produces the same results.  Note that different editors have differnt conventions, so we need to do something.   

## Parameter naming conventions and parameter documentation

A typical kewyord for an input parameter is

Central_object.mass

When input parameters are added or changed in Python, they should adhere to the following standard

* Capitalize the first letter of the keyword.  The remainder of the keyword should all be lower case, with possible exception of abbreiviations, e.g. SV with everything (except possibly a well known abbreviaition, e.g SV) lower case
* Use a period to separate the "subsystem", e.g a disk from the detailed variable. Disk.mdot  (Note that the documentation for keywords organizes things by subsystem.

When new keywords are added they need to be documented in the .yaml files (Mandy or someone to explain this further)

## Standard and  and diagnostic logging

Python writes a lot of information to the screen and to log file as part of its normal operation.  

The general philosopy is to write only the most important information to the screen (for the first thread only), to write the remaining information likely to be of general interest to the diag files (for all threads), and to write diagnostic information to describe specific data for solving bugs to a specific diagnostic file.  

Facilities for logging are can be found in xlog.c, and consist of Log, Log_silent, Eroror, and Error_silent commands.
 

Often when one is trying to diagnoses a problem, one needs to write special messages out in specific formats.  In general, one SHOULD NOT write these to the log file or to the screen using printf statments, or if one insists on doing this, one should remove these extra diagnostics prior to committing changes back to branches others are using, e.g dev.

Instead, there are tools/subroutines in diag.c that are intended to make it easy to write out diagnostics to a specific file, e.g python.ext.txt, when python is invoked with the -d.  When this switch is used, one can use fprinf(eptr, whatever) to write to this file.  There are various routines in diag.c which are set up to write specific sets of information, which can in many cases be adapted to a diagnostic output of interest.  If one is absent one can write a new one. Essentially all of these assume the output can be written in the form 

Keyword  data ....

so that one can have multiple diagnostics in a single file, and easily grep one of interest out of the file.  When python is run with the -d option, a file, python.ext.txt is open, associated with a global ptr "eptr" to which one can write with fprintf(eptr,...)  