On E3SM-supported machines (Cori, Perlmutter, Anvil, Chrysalis, Compy, and Chicoma), MALI dependencies are maintained in the compass python package, and instructions for compiling MALI on those machines are described on a [separate page](https://github.com/MALI-Dev/E3SM/wiki/Compiling-MALI).  **Running MALI on other machines is not supported, but this page describes instructions and advice for how users of other machines can try to compile and run MALI on their own.**


## MALI dependencies
MALI has the following dependencies:
* [Albany](https://github.com/sandialabs/Albany): Albany is a multiphysics code that includes a thermomechanically-coupled 3d first-order ice-flow velocity solver.   Generally speaking, MALI requires Albany velocity solver.  (It is possible to run with MALI without Albany with a shallow-ice approximation velocity solver, but this is primarily used for testing and is not scientifically supported.)  
* [SCORPIO](https://e3sm.org/scorpio-parallel-io-library/): SCORPIO is a parallel I/O interface library required for 
* [NetCDF](https://www.unidata.ucar.edu/software/netcdf/)/[Parallel-NetCDF](https://parallel-netcdf.github.io/): low-level I/O libraries used by SCORPIO.  One or both are required; Parallel-NetCDF is required for parallel I/O.


## Compiling MALI dependencies
Each of the dependencies can be compiled manually, but the recommended method is to use the [spack](https://spack.io/) package manager.  In particular, _Albany_ requires a specific build of the [Trilinos](https://trilinos.github.io/) collection of reusable scientific software libraries, which itself requires a number of additional third party libraries.  Building this software stack manually and consistently, can be time-consuming and error prone.  Spack allows users to apply a verified recipe for Albany and all of its dependencies, as well as the other MALI dependencies.

The spack recipes required for MALI are maintained on the `develop` branch of a fork of the `spack` repository hosted by the `E3SM-Project` Github organization at https://github.com/E3SM-Project/spack.

Information about setting up and running spack to compile Albany can be found here: https://github.com/sandialabs/Albany/wiki/Building-Albany-using-Spack

### Configuring spack for your machine

<additional instructions/advice beyond the previous link could be added here>

### Building Albany using spack

```
spack --insecure install --dirty --keep-stage albany%gcc@8.3.0+mpas ^openmpi@3.1.4 %gcc@8.3.0
```

<to be added: explanation of the above compilers, versions, variants, etc.>

Note that the Albany build will include NetCDF and Parallel-NetCDF, so those libraries do not need to built in a separate step

### Building SCORPIO using spack

```
spack install scorpio@1.4.1+pnetcdf~timing+internal-timing~tools+malloc  %gcc@8.3.0 ^openmpi@3.1.4%gcc@8.3.0
```

### Using the compiled spack libraries for compiling MALI
Once the MALI dependencies have been compiled once using spack, they can be use for compiling MALI indefinitely, and only need to be rebuilt if the user has a need for a newer version of Albany or other dependencies.  However, the spack-built libraries need to be made accessible to your environment before compiling MALI.  They also need to be accessible to the environment for running MALI, because by default everything will be built with dynamic (runtime) linking.

Spack will generate module files for each of the packages built.  These add the required paths and environment variables for each to your environment.  Additionally, MALI requires a few environment variables to be set for it to find and link its dependencies properly:
* `NETCDF`: path to your NetCDF installation (if used)
* `PNETCDF`: path to your Parallel-NetCDF installation (if used)
* `PIO`: path to your PIO installation
* `MPAS_EXTERNAL_LIBS`: List of libraries and paths for the Albany installation and its own dependencies (e.g. Trilinos).  This environment variable should be set to the contents of the file `export_albany.in` that is generated in Albany's installation directory.  It may also be necessary to add `-lmpi_cxx -lstdc++` to the list.

Once these environment variables are set, one can proceed to build MALI following the [standard instructions](https://github.com/MALI-Dev/E3SM/wiki/Compiling-MALI).  It is recommended to create a shell script to set these environment variables that can be used on each new session where MALI is to be compiled or run.  Also remember to include that load script in batch jobs run on compute nodes.



