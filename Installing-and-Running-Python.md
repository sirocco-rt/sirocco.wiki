***This page is deprecated.  See  [ReadTheDocs](http://agnwinds.readthedocs.io/en/dev/) for up to date information */

What machines will python run on? We have run python various versions of linux and on Mac . It is compiled using mpicc, with an option to compile with gcc. It uses the Gnu Scientific Libraries (gsl)

(Developers should also have cproto in their path in order to create new prototypes, and access to indent to insure that routines are formatted in a standard fashion.  They will also want to make sure the py_progs routines are properly installed, as indicated below).


## Installation

Python and the various routines associated are set up in a self-contained directory structure. The basic directory structure and the data files that one needs to run Python need to be retrieved and compiled.

If you want to obtain a stable (!) release, go to the [Releases](https://github.com/agnwinds/python/releases) page.

If you want to download the latest dev version, you can zip up the git repository by clicking on the zip icon to the right of the GitHub page. Aternatively$

    $ git clone https://github.com/agnwinds/python.git

If you anticipate contributing to development we suggest Forking the repository and submitting pull requests with any proposed changes.

Once you have the files, you need to cd to the new directory and set your environment variables

    $ export PYTHON = /path/to/python/
    $ cd $PYTHON
    $ ./configure
    $ make install
    $ make clean

One can run a more rigorous clean of GSL with ```make distclean```, or remove the compiled GSL libraries altogether with ```make rm_lib```.

note that export syntax is for bash- for csh use

    $ setenv PYTHON /path/to/python/

Atomic data is stored in our [data repository](https://github.com/agnwinds/data) with it's own releases page- one should unzip these files and place them in a $PYTHON/data folder.

A development user may want to work on atomic data as part of their work, and pull in changes as they are made, in which case we recommend cloning the data repository:

    $ cd $PYTHON; git clone https://github.com/agnwinds/data data

## Running python

To run python you need to add the following to your $PATH variable:

    $PYTHON/bin

You can then setup your symbolic links by running

    $ Setup_Py_Dir

and run the code by typing, e.g.

    $ py root.pf


Please see the [wiki](https://github.com/agnwinds/python/wiki/Installing-and-Running-Python) and docs folder for how to use the code.

Any comments, email jm8g08@soton.ac.uk or long@stsci.edu.

### Auxiliary programs

There are two programs that are useful for extracting information about models

* windsave2table generates a series of astropy tables that can be used to inspect elements of the various models, including densities of specific ions
* py_wind is a mainly interactive routine that prints similar infomation to the screen.

The two files are run as follows


    $ windsave2table root
    $ py_wind root

Brief descriptions of command line options for running these routines can obtained using a -h switch

### Python scripts

Various python scripts to look at the data are contained in the directory py_progs.  The scripts are largely developed in an astroconda environment, although one can certainly install the individual modules used in other ways.

To use this scripts effectively, one should add this directory to one's PATH and PYTHONPATH

### Directory structure

The python directory structure is fairly simple:

* source: location of source code for various fully debugged version of the code 
* py_progs: location of various python scripts which are useful for examining outputs of the code and various other puposes
* bin: location of executables
* xdata: location for all datafiles that are part of the main distributions
* data: location of extra atomic data files and models that can be useful in specific cases
* bin: The location of the executables. (It is a good idea to put this directory in your path)
* software: This directory contains libraries which are used in in python that must be recompiled when creating an installation on a new machine, currently a version of the GNU scientific library gsl
* Example: A directory with a various examples of python runs. 
* docs: A directory containing the various types of documentation of python (in various stages of construction). To get started with this open the page labelled documentation_overview.html






### Please help by reporting bugs in installation

This can be done by submitting a bug under the [Issues](https://github.com/agnwinds/python/issues) page