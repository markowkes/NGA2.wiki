## OpenMPI

### The latest version of OpenMPI (currently `openmpi/5.0.5`) is not working.  Use default version - currently `openmpi/4.0.6`

## Lapack and FFTW
Load the Lapack and FFTW modules using 
```
module load netlib-lapack/3.8.0
module load fftw/3.3.8
```

## Hypre
Download and compile Hypre following the instructions on the [prerequisite](https://github.com/markowkes/NGA2/wiki/Prerequisites) page 

## IRL
1. Download the latest version of [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page), unzip, and move into directory in your opt folder. You do not need to compile!
2. Download IRL from [GitHub](https://github.com/robert-chiodi/interface-reconstruction-library)
4. Download the code from [FindEigen3.cmake](https://github.com/markowkes/NGA2/wiki/FindEigen3.cmake) and save it to the file IRL/cmake/Modules/FindEigen3.cmake
5. In the IRL main directory, make a new directory called build, and compile IRL using
    * `cmake -D EIGEN_INCLUDE_DIR=/home/x-mowkes/opt/eigen -D CMAKE_INSTALL_PREFIX=/home/x-mowkes/opt/IRL -D CMAKE_CXX_COMPILER="gcc" -D CMAKE_Fortran_COMPILER="gfortran" -D IRL_BUILD_FORTRAN=ON ..`
   * `make -j 8`
   * `make install`

## Add the paths to the libraries to your `~/.bashrc` file.  It should look something like this:
```
# Load Lapack and FFTW
module load netlib-lapack/3.8.0
module load fftw/3.3.8

# Paths to Lapack and FFTW
export LAPACK_DIR=$NETLIB_LAPACK_HOME
export FFTW_DIR=$FFTW_HOME

# Path to HYPRE and IRL
export HYPRE_DIR=/home/x-mowkes/opt/openmpi4.0.6/hypre-3.0.0
export IRL_DIR=/home/x-mowkes/opt/openmpi4.0.6/IRL
```

# Run a simulation 
For example, 
1. Change directory to `NGA2/examples/zalesak`
2. Compile using `make -j 8`
3. Setup your `run` file, something like
```
#!/bin/bash
##
## example-array.slurm.sh: submit an array of jobs with a varying parameter
##
## Lines starting with #SBATCH are read by Slurm. Lines starting with ## are comments.
## All other lines are read by the shell.
##
## Basic parameters
##
#SBATCH --account=mch240084      # specify the account to use if using a priority partition
#SBATCH --partition=debug              # queue partition to run the job in
#SBATCH --nodes=1                      # number of nodes to allocate
#SBATCH --ntasks-per-node=4        # number of descrete tasks - keep at one except for MPI
##SBATCH --cpus-per-task=2               # number of cores to allocate
##SBATCH --mem=1000G                        # ammount of Memory allocated
#SBATCH --time=00:10:00               # maximum job run time in days-hours:minutes:secconds
#SBATCH --job-name=Zalesak                   # job name
#SBATCH --output=NGA2-%j.out         # standard output from job
#SBATCH --error=NGA2-%j.err          # standard error from job
#SBATCH --mail-user=name.last@montana.edu    # enter your email to recieve email notifications
#SBATCH --mail-type=ALL                 # specify conditions on which to recieve emails

## Run 'man sbatch' for more information on the options above.
date                            # print out the date
module list

echo "Running NGA2"
mpiexec -np 4 nga.dp.gnu.opt.mpi.exe -i input
```
4. Submit a job using `sbatch run`

# Visualize the results with Paraview
1. Start an interactive job by going to [[text](https://ondemand.anvil.rcac.purdue.edu/)](https://ondemand.anvil.rcac.purdue.edu/)
2. In the top menu, click on `Interactive Apps` => `Desktop`
3. Fill in the parameters and click Launch
4. Launch a terminal 
5. Load the Paraview module with `module load paraview`
6. Launch Paraview using `paraview`
