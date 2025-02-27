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

Compiling can fail for many reasons.  Below are a list of some of the more common ones. 
* `HYPRE_DIR not defined, but it is currently required by NGA2`.  To fix this error add a command to your `.bashrc` (Ubuntu) or `.zprofile` (Mac) file to specify the location of Hypre, e.g,.,
```
export HYPRE_DIR=/Users/<username>/opt/hypre
```
You will need to do a similar thing for `IRL_DIR`, `LAPACK_DIR`, and `FFTW_DIR`.

# Running an example

# Viewing results