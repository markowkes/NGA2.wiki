## OpenMPI
Load the latest OpenMPI module by 
1. searching for OpenMPI modules using `ms OpenMPI`,
2. finding the latest version, and
3. loading the latest version with a command like `module load OpenMPI/...` where the `...` is replaced by the latest version

**Note the GCC version that OpenMPI was compiled with; all other modules should use this same version of GCC**  The commands below correspond to using GCCcore-13.3.0

## FFTW
Load the FFTW module with a matching GCC version by searching for the module and loading it, e.g., `module load FFTW/3.3.10-GCC-13.3.0`

## Hypre
Download and compile Hypre following the instructions on the [prerequisite](https://github.com/markowkes/NGA2/wiki/Prerequisites) page 

## IRL
1. Load CMake using `module load CMake/3.29.3-GCCcore-13.3.0`
2. Load Eigen using `module load Eigen/3.4.0-GCCcore-13.3.0`
3. Download IRL from [GitHub](https://github.com/robert-chiodi/interface-reconstruction-library)
4. Download the code from [FindEigen3.cmake](https://github.com/markowkes/NGA2/wiki/FindEigen3.cmake) and save it to the file IRL/cmake/Modules/FindEigen3.cmake
5. In the IRL main directory, make a new directory called build, and compile IRL using
    * `cmake -D EIGEN_INCLUDE_DIR=/mnt/shared/moduleapps/eb/Eigen/3.4.0-GCCcore-13.3.0/share/eigen3/cmake -D CMAKE_INSTALL_PREFIX=/home/<netid>/opt/OpenMPI-5.0.3-GCC-13.3.0/IRL -D CMAKE_CXX_COMPILER="gcc" -D CMAKE_Fortran_COMPILER="gfortran" -D IRL_BUILD_FORTRAN=ON ..`
   * `make -j 8`
   * `make install`

## Add the paths to the libraries to your `~/.bash_profile` file.  It should look something like this:
```
# NGA2
module load OpenMPI/5.0.3-GCC-13.3.0
module load FFTW/3.3.10-GCC-13.3.0
export FFTW_DIR=/mnt/shared/moduleapps/eb/FFTW/3.3.10-GCC-13.3.0
export LAPACK_DIR=/home/<username>/opt/OpenMPI-5.0.3-GCC-13.3.0/lapack-3.12.1
export HYPRE_DIR=/home/<username>/opt/OpenMPI-5.0.3-GCC-13.3.0/hypre-2.33.0
export IRL_DIR=/home/<username>/opt/OpenMPI-5.0.3-GCC-13.3.0/IRL_debug
```
