== Mac Os X

**Xcode**

Before you can make available the external libraries that are required to run the code, you will need to make sure you have Xcode installed (for users with Mac Os X platform). A simple test is to open a terminal window (=>/Applications/Utilities/Terminal.app) and type **make**. If you see the message


##make: *** No targets specified and no makefile found.  Stop.##

then you can proceed to the next step. If the terminal tells you _command not found_, then you need to install Xcode. You can download it for free in the [[http://itunes.apple.com/us/app/xcode/id448457090?mt=12|Mac App Store]].

**Compilers**

Now that Xcode is working on your machine, you need to download and install the free, open source GNU compilers. These are available [[http://hpc.sourceforge.net/#fortran|here]], as well as other valuable information regarding high performance computing on Mac OS X.

Download the appropriate binaries for your version of OS X: _gcc-snwleo-intel-bin.tar.gz_ and _gfortran-snwleo-intel-bin.tar.gz_ for Snow Leopard, or _gcc-lion.tar.gz_ and _gfortran-lion.tar.gz_ for Lion. Once they have finished downloading, go to the directory where they have downloaded (this assumes that is the Downloads folder in your home directory). In the terminal window, type:

##cd ~/Downloads##

Now you need to unpack the file you just downloaded. Do this by typing (NOTE: if you downloaded the binaries using Safari, then this step will likely already be done for you)

##gunzip gcc-lion.tar.gz##

Now in the downloads folder you will see the same binary files, but now with the file extension .tar rather than ##.tar.gz.## You want to install the contents of this tarball in your /usr/local directory. To do this, simply type

##sudo tar -xvf gcc-lion.tar -C /##

Now if you type

##ls /usr/local/bin/##

you should see the _gfortran_, _g++_, and _gcc_ executables.

== Ubuntu
Install the GNU compilers by typing

##sudo apt-get install build-essential##

If you have issues with that command.  Make sure that your Ubuntu system can access the internet and that all the software repositories are enabled (System->Administration->Software Sources). Once this is configured properly, apt-get will download all the necessary packages automatically. Also, you may need to run a apt-get update. To do so type ##sudo apt-get update##.

Install the zlib library by typing

##sudo apt-get install zlib1g-dev##

== External Libraries (Both Mac and Ubuntu Users)

NGA requires 7 sets of external libraries. These are:

# Lapack & Blas - Linear Algebra Package
# FFTW - Fast Fourrier Transform
# OPENMPI - Message Passing Interface
# Hypre - Large scale Poisson/Laplacian solver
# HDF5 - File format for large data files
# SZIP - Compression for writing large data files
# SILO - Libraries to write .silo files - uses HDF5 and SZIP

These libraries must be compiled locally on your machine and are available for free download from the web. As of the writing of this document, the versions of the libraries that are being used with NGA are:

* Lapack & Blas : 3.3.1
* FFTW : 3.3
* OPENMPI : 1.4.3
* Hypre : 2.10.0b
* HDF5: 1.8.11
* SZIP: 2.1
* SILO: 4.9.1

The compilation of several of these libraries may not be intuitive. This page is intended to guide you through the installation process.

==Building the Libraries (Both Mac and Ubuntu Users)

===Lapack & Blas

Download and unpack the [[http://www.netlib.org/lapack/#_strong_lapack_version_3_3_1_strong|lapack-3.3.1.tgz]] file, as you did for the compilers above. This is done by moving to the ~~/Downloads directory (or wherever your browser is set to download things to) and typing

##tar -zxvf lapack-3.3.1.tgz##

Now move into the directory that has been created:

##cd lapack-3.3.1/##

In the directory, if there is no _make.inc_ file, copy the _make.inc.example_ file to _make.inc_:

##cp make.inc.example make.inc##

Open the _make.inc_ file and change the Fortran compiler environment variables to match the compilers that you downloaded above. To do this, use the following. Note that below the flags use uppercase letter 'o' not zero. 

{{{
#!Text
FORTRAN  = gfortran
OPTS     = -O3 -ftree-vectorize
DRVOPTS  = $(OPTS)
NOOPT    =
LOADER   = gfortran
LOADOPTS = -O3 -ftree-vectorize
}}}

The CFD package wants the lapack and blas libraries in the form _libblas.a_ and _liblapack.a_. Change the lines in _make.inc_ accordingly:

{{{
#!Text
BLASLIB      = ../../libblas.a
LAPACKLIB    = liblapack.a
}}}

Now, you are ready to compile. The compilation is done in two steps:

{{{
#!Text
make blaslib
make lapacklib
}}}

Create the directory where you want to install the Lapack & Blas libraries:


##mkdir /Users/<username>/opt/lapack##

If you do not have a directory "opt" you will need to make this before you make the above directory. To do so type ##mkdir /Users/<username>/opt## then proceed with above.

and copy the libraries to it

{{{
#!Text
cp libblas.a /Users/<username>/opt/lapack
cp liblapack.a /Users/<username>/opt/lapack
}}}

===FFTW

Download [[http://www.fftw.org/download.html|fftw-3.3.tar.gz]], or something similar (**but not an alpha version!**). Unpack it and go in the new directory, where you should see a configure file. Installing FFTW involves four steps:

* defining the compilers and the optimization flags (type directly into terminal)

{{{
#!Text
export CC=gcc
export CXX=g++
export F77=gfortran
export CFLAGS="-O3 -ftree-vectorize"
export CXXFLAGS="-O3 -ftree-vectorize"
export FFLAGS="-O3 -ftree-vectorize"
}}}

* testing and configuring the system

{{{
#!Text
./configure --prefix=/Users/<username>/opt/fftw/
}}}

* compiling the libraries

##make##

* installing the libraries


##make install##


To make sure the FFTW libraries are correctly installed, look for the two files _fftw3.h_ and _fftw3.f_ in the include directory where you installed FFTW.

===OPENMPI

Download the file [[http://www.open-mpi.org/software/ompi/v1.4/|openmpi-1.4.3.tar.gz]], unpack it, and go into the new folder. Installing OPENMPI involves four steps just like FFTW:

* defining the compilers and the optimization flags

{{{
#!Text
export CC=gcc
export CXX=g++
export F77=gfortran
export CFLAGS="-O3 -ftree-vectorize"
export CXXFLAGS="-O3 -ftree-vectorize"
export FFLAGS="-O3 -ftree-vectorize"
}}}

* testing and configuring the system

{{{
#!Text
./configure --prefix=/Users/<username>/opt/openmpi/
}}}

* compiling the libraries

##make##


* installing the libraries

##make install##

To make sure that the MPI compilers/libraries were created properly, look in the directory where you installed OPENMPI. In the _bin_ subdirectory, you should find
* mpicc
* mpicxx
* mpif77
* mpif90

If they are there then you are all set. If not, go back to the configure step and make sure no errors were detected.

===Hypre

Download [[https://computation.llnl.gov/project/linear_solvers/download/hypre-2.10.0b.tar.gz]]. ** Note that the CFD code is not compatible with Hypre versions older than 2.0.

Unpack the file and go into the source directory (from the downloads directory, do _cd hypre-2.10.0b/src/_). This package needs access to the MPI compilers you just installed above. To give this access, type

##export PATH=$PATH:/Users/<username>/opt/openmpi/bin##

Installing Hypre involves four steps:

* defining the compilers and optimization flags

{{{
#!Text
export CC=mpicc
export CXX=mpicxx
export F77=mpif90
export CFLAGS="-O3 -ftree-vectorize"
export CXXFLAGS="-O3 -ftree-vectorize"
export FFLAGS="-O3 -ftree-vectorize"
}}}

* testing and configuring the system
{{{
#!Text
./configure --prefix=/Users/<username>/opt/hypre
}}}

* compiling the libraries

##make##

* installing the libraries

##make install##

===HDF5

Download [[https://portal.hdfgroup.org/display/support/Downloads|hdf5-1.8.21.tar.gz]], or something similar. Unpack it and go in the new directory, where you should see a configure file. Installing HDF5 involves three steps:

* defining the compilers and the optimization flags (type directly into terminal)

{{{
#!Text
export CC=gcc
export CXX=g++
export F77=gfortran
export CFLAGS="-O3 -ftree-vectorize"
export CXXFLAGS="-O3 -ftree-vectorize"
export FFLAGS="-O3 -ftree-vectorize"
}}}

* testing and configuring the system

{{{
#!Text
./configure --prefix=/Users/<username>/opt/hdf5/
}}}

* compiling the libraries

##make##

* installing the libraries


##make install##


To make sure the HDF5 libraries are installed in the directory where you installed.

===SZIP

Download [[https://support.hdfgroup.org/ftp/lib-external/szip/2.1.1/src/szip-2.1.1.tar.gz|szip-2.1.1.tar.gz]], or something similar. Unpack it and go in the new directory, where you should see a configure file. Installing SZIP involves three steps:

* defining the compilers and the optimization flags (type directly into terminal)

{{{
#!Text
export CC=gcc
export CXX=g++
export F77=gfortran
export CFLAGS="-O3 -ftree-vectorize"
export CXXFLAGS="-O3 -ftree-vectorize"
export FFLAGS="-O3 -ftree-vectorize"
}}}

* testing and configuring the system

{{{
#!Text
./configure --prefix=/Users/<username>/opt/szip/
}}}

* compiling the libraries

##make##

* installing the libraries


##make install##


To make sure the SZIP libraries are installed in the directory where you installed.

===SILO

Download [[https://wci.llnl.gov/simulation/computer-codes/silo/downloads|silo-4.9.1-tar.gz]], or something similar. Unpack it and go in the new directory, where you should see a configure file. Installing SILO involves three steps:

* defining the compilers and the optimization flags (type directly into terminal)

{{{
#!Text
export CC=gcc
export CXX=g++
export F77=gfortran
export CFLAGS="-O3 -ftree-vectorize"
export CXXFLAGS="-O3 -ftree-vectorize"
export FFLAGS="-O3 -ftree-vectorize"
}}}

* testing and configuring the system

{{{
#!Text
./configure --enable-fortran --with-hdf5=/Users/<username>/opt/hdf5/include/,/Users/<username>/opt/hdf5/lib --with-szlib=/Users/<username>/opt/szip/ --prefix=/Users/<username>/opt/silo/ --disable-silex
}}}

* compiling the libraries

##make##

* installing the libraries


##make install##


To make sure the SILO libraries are installed in the directory where you installed.


That's it for all required compilers/libraries. You may now install the [[CFD Package|Installation of the CFD package]]
