# Getting NGA2
The easiest way to get NGA2 is to use `git` to clone the code to your computer.  Navigate into the directory you want NGA2 to be and run the following command.
```
git clone https://github.com/markowkes/NGA2.git
```

Note that if you are going to be developing code (typically graduate students) you should make a fork of NGA2 on github and then clone your own repo to your computer.  

## Selecting a branch
NGA2 has multiple [branches](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell) which allow for the development of new functionality without breaking existing code.  Unfortunately, the main branch often becomes outdated and you should use the develop branch.  To switch branches cd into the NGA2 directory and run
```
git checkout develop
```

# Compiling an example
NGA2 comes with many examples.  Note that not all the examples will likely run as they become outdated.  Choose an example that was recently updated to start with.  You can see when each of the examples was updated [here](https://github.com/markowkes/NGA2/tree/develop/examples).

Once you have chosen an example, cd into that directory on your computer, e.g., `cd examples/zalesak`

To compile NGA2 and this example type 
```
make -j 8
```
where the flag `-j 8` specifies using 8 processors to compile (adjust based on your computer).

If everything works you should see `COMPILATION SUCCESSFUL` and if you list the files in the directory (`ls`) you should see a file with a name something like `nga.dp.gnu.opt.mpi.exe` (the name will vary based on the settings in the GNUmakefile).

Compiling can fail for many reasons.  Below is a list of some of the more common ones. (if you encounter something else please let me know so I can add it to this list.)
* `HYPRE_DIR not defined, but it is currently required by NGA2`.  To fix this error add a command to your `.bashrc` (Ubuntu) or `.zprofile` (Mac) file to specify the location of Hypre, e.g,., `export HYPRE_DIR=/Users/<username>/opt/hypre`
You will need to do a similar thing for `IRL_DIR`, `LAPACK_DIR`, and `FFTW_DIR`.
* `undefined reference to 'std::cout'`  This error can be fixed by including the `-lstdc++` library by editing `NGA2/tools/GNUMake/comps/gnu.mak` and adding `-lstdc++` to the end of the line that defines `XTRALIBS`.
* `cannot find -lquadmath: No such file or directory`.  This error can be fixed by removing `-lquadmath` from the line of code in `NGA2/tools/GNUMake/comps/gnu.mak` that defines the `XTRALIBS`.

# Running an example
To run an example you need to execute the program with the same number of processors specified in the input file. Run `more input` to see the input file and look for a line like `Partition : 8 1 1`.  This means to partition the domain using 8 processors (8 in the x direction and 1 in each of the y and z directions).  Note that these numbers are multiplied to determine the total number of processors.  To start a simulation with 8 processors you would run
```
mpiexec -np 8 nga.dp.gnu.opt.mpi.exe -i input
```
This will start a simulation but **not provide any output**.  

## Monitoring a simulation
As the simulation runs it will create monitor files to see how a simulation is progressing you can look at these files.  For example, you can open another terminal and cd into the same example directory. Then to look at the end of the simulation monitor file you could run
```
more monitor/simulation 
```
To view the end of the file and watch it update you could run
```
tail -f monitor/simulation 
```

# Viewing results
* [Paraview](https://www.paraview.org/download/) is software that can be used to view the simulation results. Download, install, and launch Paraview. 

* Select **Open** and navigate to the example you ran and into the **ensight** folder.  You should see *.case files.  Depending on the simulation you might see `nga.case` which contains fields on the full domain such as velocity and pressure, `vofplic.case` which contains the gas-liquid interface, or other `*.case` files. Open one of the case files.

* You should now see all the variables within the case file listed on the left.  Click **Apply**  

* A simple way to view the results is to make a slice and plot a variable on that plane.  Select the **slice** icon, make a plane, and change the **Coloring** to one of the variables. 

* **You can view results while the simulation is running or after.**  If the simulation is running you can get updated results by right-clicking on the .case file and selecting **Reload Files**