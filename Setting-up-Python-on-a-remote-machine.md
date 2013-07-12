# How to get python and how to run it on a new machine.
What machines will python run on? We have run python on Sun Unix, on various version of Redhat linux, and on MAC OSX (Tiger --> Lion). It is compiled using gcc. It uses the Gnu Scientific Libraries (gsl)

## Retrieving the software the first time:
Python and the various routines associated are set up in a self-contained directory structure. The basic directory structure and the data files that one needs to run Python need to be retrieved (and most likely recompiled).
To obtain the necessary files go to this public directory http://www-int.stsci.edu/~long/xpub/Python/ and retrieve the latest version of z.Python.dist.xxxxx.tar.gz and unpack it. This contains a somewhat old version of all of the programs as well as the data files you need. It may be that python will run out of the box, as the version of python in this tar file was compiled on Redhat linux, but it is more likely that some or all of the routines have been updated. For this reason you will probably want to retrieve new versions of python and kpar as described below.

The version described above is very old.  See the next paragraph.  The argument for retrieving what is above is that it sets up the directory structure.

If you have git, you can simply clone the repository branch structure, and then clone the latest release of python into the python/progs directory. 

    $ cd [pathwhereyouwantpythontobe]
    $ git clone https://github.com/agnwinds/python.git -b structure
    $ cd python/progs
    $ git clone https://github.com/agnwinds/python.git 

You can also do this simply using the ZIP function under the [structures](https://github.com/agnwinds/python/tree/structure "Structure") branch, and then download .tar.gz versions of python under [tags](https://github.com/agnwinds/python/tree/structure "Structure") which are then placed in progs/.

### If you want to retrieve a new version of python or kpar

Newer versions of python and of kpar are archived in Python Versions. Note that this page contains both stable and development versions of the software, as the pool of people who have been involved in development has been extremely small. At present the last version that has been well tested (for us) is py58, which coincidentally is the version that is in the .dist file above.

Note - the version of kpar that is in the original distribution runs only on 32 bits machines, so you will definitely want to upgrade to a newer version if you intend to run on a 64 bit machine .

Setting up environment variables
The only environment variables that is needed is to define PYTHON. For bash or sh users simply place the following::

    export PYTHON=$HOME/Python

where $HOME is you would modify $HOME to read something else if you are not installing putting this in your top level directory
You also need to add $PYTHON/bin to your path, e.g::

    PATH = $PATH:$PYTHON/bin

## Directory structure

The python directory structure is fairly simple:

* progs - location of source code for various fully debugged version of the code
* dev - location of source code for development versions of the code.
* bin - location of excutables
* data: location for all datafiles. Files that are mainly for reference should be gzipped to save space. Such files are not recreated in
* the standalone environments for running python (that you will be creating, especially for beowulf type environents).
* data44: The data files needed to run early versions of the programs
* data51: The datafiles need to run intermediate versions of the programs.
Note in data51 the kurucz models are read in as binary files
* data52: The datafiles needed to run macromolecules (This directory assumes that the kurucz models are read as ascii files, which is changed in python_52).
* bin: The location of the executables. (It is a good idea to put this directory in your path)
* software: This directory contains libraries which are used in in python that must be recompiled when creating an installation on a new machine, primarily Bill Pence's cfitsio package and the GNU scientific library gsl
* Example: A directory with a few examples of python runs. (Note that the input files will have changed and so one may not be able to run these examples without some changes in the input files.)

## Compiling python and the libraries which python needs
It may or may not be necessary to recompile python and the associated programs on your machine depending on how closely it matches the linux cluster at STScI . This section describes how to do a clean install on your machine.

* Compile Knox's IO and error logging library kpar
cd progs/kpar and make libkpar.a (i.e. just

   make
in dir kpar). If there is more than one kpar directory, use the one with the highest number, e.g kpar07::

    make

* Compile Bill Pence's cfitsio library
Cfitsio is a a c library for reading and writing fits files. It is used in python by the routine py_wind. Newer versions of the library can be found here

To install the version which is part of the Python directory tree, cd software and then to the highest version number of the cfitsio library. There is a README file with instruction about how to do this, but basically the commands are as follows::

    ./configure
    make
    mv libcfitsio.a ../../lib
    make clean  -  Assure that you have left a clean directory

The last set is required, because although the README indicates you can set the install directory as part of the configuration step, ksl has never succeeded
in accomplishing this.

* Install the GNU scientific libraries if this is necessary.
The GNU scientific libararies are used in python, and must be either installed or available on your machine. If they are already available you may be able to skip this step. The latest version of gal can be retrieved from "here": http://www.gnu.org/software/gsl/. If you need to install gsl yourself, here is the basic procedure

cd software, and then to the highest version of gsl which you see there.

Once in the gsl directory, the basic procedure for installation is:

      ./configure --disable-shared --prefix=/Users/long/Python/gsl
or, if $PYTHON is defined

      ./configure --disable-shared --prefix=$PYTHON/gsl
where --disable-shared eliminates shared libraries, /Users/long/Python/ must be replaced with the appropriate path to your location. ksl thinks we might be able to create binaries that are more resistant to configuration changes if we do not use shared libraries, but has had problems succeeding with shared libraries, in part because there are other shared libraries. --prefix indicates where gsl is going to be installed. If missing there is a default location which requires root priveleges. The remainder of the installation is::

    make
    make check 2&gt;&amp;1  - this is csh version of the command to check that everything is OK, and can probably be skipped
    make install
    make clean - Make sure you have left a pristine directory.  If the install fails, the person before you may not have done this, and so do a clean and try again.
Note that the gsl libraries take a while to compile If you are suspicious that the process of compilation proceeded too quickly., you are probably write and some miscreant did not clean the previous installation

At this point you should check to see that the $PYTHON/gsl directory has been updated.

Note that this has been been the biggest problem we have had installing python, and so if you have problems or solutions please comment on them on this page.

At this point you should be able to recompile python, py_wind or any other
program you would like to be using, so:

* Finally, compile python and associated programs
cd to whichever version of python that you would like to compile in progs or dev, and remove and existing .o files::

      rm *.o 
and make the various routines with:

    make python
    make py_wind
    ... etc
Note that for python and py_wind, the makefile copies two versions of the executable to ../../bin, one with the version number attached and one without.
This is so that one can run multiple versions of the code.

This completes the installation

At this point you should be ready to try Running Python

### Problems

64 bits

If you have tried to install and run python on a 64 bit machine and get errors quicly, including a segmentation fault, this is most likely because you are not using the latest versions of kpar. The solution is to go to
Python Versions and download a more recent version. The older versions of kpar had an error in that they did not quite conform to ansi standards in one line of the code. The 64 bit gcc compiler does not recognize this as a problem during compilation but it generates a segmentation fault when the program is run.

GSL

Most of the installation problems that have been uncovered have involved gsl. This section gives additional information on how such problems might be debugged. If we can understand the various issues surrounding install then, we will of course update the instructions. It's possible that the Makefile needs to be made more robust.

We need a fool proof method to use gsl, since it is not always installed on one's machine.

There is a lot of information on libraries "here":
http://www.faqs.org/docs/Linux-HOWTO/Program-Library-HOWTO.html

It;s possible that if there are problems one can use the LD_LIBRARY_PATH variable to organize the order in which libraries are loaded::

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/user/workdir
gcc -l libName.so -L /home/user/workdir -o testprog testprog.c

or adjusting what I have been trying to do, e.g.::

gcc -L /path/to/the/sofile -lName -o testprog testprog.c

There are tools on linux and Mac OSX for determining what shared libraries are loaded with a file. For linux and for sun the command is ldd and one obtains something like the following::

[long@sierra bin] ? $ ldd -d py
libg2c.so.0 => /usr/lib/libg2c.so.0 (0x40018000)
libm.so.6 => /lib/tls/libm.so.6 (0x009b9000)
libgsl.so.0 => /usr/lib/libgsl.so.0 (0x00a0f000)
libgcc_s.so.1 => /lib/libgcc_s.so.1 (0x00cbb000)
libc.so.6 => /lib/tls/libc.so.6 (0x0088b000)
/lib/ld-linux.so.2 (0x00871000)

when running on py.

For OS - X the command is apparent otool, and hre one obtains the following::

~/Python/bin : otool -L py
py:
/usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 88.3.9)
/usr/local/lib/libg2c.0.dylib (compatibility version 1.0.0, current version 1.0.0)

For OS-X, I believe I had succeeded in loading the gls libraries not as a shared library, which presumably explains why it is missing.

### Please help by describing any problems with installation that you have had below:

From nickh Tue Aug 17 06:20:11 -0400 2010
From: nickh
Date: Tue, 17 Aug 2010 06:20:11 -0400
Subject: Installing on Ubuntu
Message-ID:

< ?100817062011-0400 @ www.stsci.edu >
I've found that the easiest way to install on Ubuntu is to use the synoptic package manager to install libgsl10-dev, and then disable the hard link to the gsl library in the makefile. Make then uses the installed gsl library. Seems to work well for me!

Nick H