We want to release Python publicly, but there are various issues we need to work out.  Some, probably the most serious of these have to do with modifications to Python and so I have started this page here.  There is considerable tension between some of the things that we have been doing for development and some of the things one would want for a program we are releasing and supporting.

(Note: We already have some bug issues for the public release.  This page is intended to be limited to approaches rather than specifics.)

Use of github:  There are alternatives to using github that would split the issues associated with our development and those associated with a public release.  However, an advantage of using github is that we can make and commit changes frequently and there is not reason that users that we are working with should not have access to these.  

Naming of keywords: It's pretty evident that many of our keywords are historical. We need to review and the most egregious cases.  There are problems associated with changing (e.g running .pf files on old versions of the code) and problems of confusion for ourselves and new users (with some of them).

There are places, e.g in the setting of the inner wind and outer wind diameter that these are effectively in units of rstar, which can be odd.  Except for mass accretion and mass loss rates, it might be better to simply use cgs units, because we want our inputs to apply equally well to all sorts of systems.  Action - Decide on this.

One point to make about this is that python (at least with modern versions of readpar) only reads up to the first (.  This means we can change the hints without worries about backward compatibility.

Directory structure:  The directory stucture we need for users with an examples subdirectoryy is needed for users and this is not what we have.  

py_progs is a special case.  it's not obvious to ksl how to change anything in py_progs and it is also not clear to me what programs we want there.  

ksl - my current take on this is

python
* bin - all executables, with python scripts linked from py_progs
* data - All atomic data.  Modify the read files so that paths to individual stellar models, etc are relative to the location of the masterfile
* py_progs - single directory, which must be put in PYTHONPATH, so that only this directory needs to be in PYTHONPATH
* lib - libraries created in the compilation process
* examples -- for users
* software  - all external software needed, except python packages like astro_py which we assume users installed
* test_suite - canned series of tests







We need to figure out how we want to support python and in particular early users.

Our download is fairly large.  Most of this appears to be due to git itself