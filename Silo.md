## HDF5

Download [hdf5-1.8.21.tar.gz](https://portal.hdfgroup.org/display/support/Downloads), or something similar. Unpack it and go in the new directory, where you should see a configure file. Installing HDF5 involves three steps:

- defining the compilers and the optimization flags (type directly into terminal)
```text
export CC=gcc
export CXX=g++
export F77=gfortran
export CFLAGS="-O3 -ftree-vectorize"
export CXXFLAGS="-O3 -ftree-vectorize"
export FFLAGS="-O3 -ftree-vectorize"
```

- testing and configuring the system
```text
./configure --prefix=/Users/<username>/opt/hdf5/
```

- compiling the libraries

  `make`

- installing the libraries

  `make install`

To make sure the HDF5 libraries are installed in the directory where you installed.

---

## SZIP

Download [szip-2.1.1.tar.gz](https://support.hdfgroup.org/ftp/lib-external/szip/2.1.1/src/szip-2.1.1.tar.gz), or something similar. Unpack it and go in the new directory, where you should see a configure file. Installing SZIP involves three steps:

- defining the compilers and the optimization flags (type directly into terminal)
```text
export CC=gcc
export CXX=g++
export F77=gfortran
export CFLAGS="-O3 -ftree-vectorize"
export CXXFLAGS="-O3 -ftree-vectorize"
export FFLAGS="-O3 -ftree-vectorize"
```

- testing and configuring the system
```text
./configure --prefix=/Users/<username>/opt/szip/
```

- compiling the libraries

  `make`

- installing the libraries

  `make install`

To make sure the SZIP libraries are installed in the directory where you installed.

---

## SILO

Download or clone the latest version from [github](https://github.com/LLNL/Silo).

- set environment variables
```text
export CC=gcc
export CXX=g++
export FC=gfortran

export CFLAGS="-O3 -ftree-vectorize"
export CXXFLAGS="-O3 -ftree-vectorize"
export FCFLAGS="-O3 -ftree-vectorize"
```

In the Silo directory, create a separate build directory
```text
mkdir build
cd build
```

Then update and run
```text
cmake .. \
    -DCMAKE_C_COMPILER=gcc \
    -DCMAKE_CXX_COMPILER=g++ \
    -DCMAKE_Fortran_COMPILER=gfortran \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=/Users/<username>/opt/silo \
    -DSILO_ENABLE_FORTRAN=ON \
    -DSILO_ENABLE_HDF5=ON \
    -DSILO_HDF5_DIR=/Users/<username>/opt/hdf5 \
    -DSILO_HDF5_SZIP_DIR=/Users/<username>/opt/szip \
    -DSILO_ENABLE_SILEX=OFF
```

Build and install using
```text
cmake --build . --parallel
cmake --install .
```

### Old make version for reference if needed. 
Download [silo-4.9.1.tar.gz](https://wci.llnl.gov/simulation/computer-codes/silo/downloads), or something similar. Unpack it and go in the new directory, where you should see a configure file. Installing SILO involves three steps:

- defining the compilers and the optimization flags (type directly into terminal)
```text
export CC=gcc
export CXX=g++
export F77=gfortran
export CFLAGS="-O3 -ftree-vectorize"
export CXXFLAGS="-O3 -ftree-vectorize"
export FFLAGS="-O3 -ftree-vectorize"
```

- testing and configuring the system
```text
./configure --enable-fortran --with-hdf5=/Users/<username>/opt/hdf5/include/,/Users/<username>/opt/hdf5/lib --with-szlib=/Users/<username>/opt/szip/ --prefix=/Users/<username>/opt/silo/ --disable-silex
```

- compiling the libraries

  `make`

- installing the libraries

  `make install`

To make sure the SILO libraries are installed in the directory where you installed.