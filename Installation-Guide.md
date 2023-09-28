### Dependencies
* TaskSim (included in MUSA distribution)
* Nanox (included in MUSA distribution)
* Mercurium (included in MUSA distribution)
* Dimemas (included in MUSA distribution)
* [DynamoRIO](https://github.com/DynamoRIO/dynamorio)
* [Extrae](https://tools.bsc.es/downloads)
* MPI (tested with [OpenMPI](https://www.open-mpi.org/) and [Intel MPI](https://www.intel.com/content/www/us/en/developer/tools/oneapi/mpi-library.html#gs.bfmd71))
* [Ramulator](https://github.com/CMU-SAFARI/ramulator) (optional - required for detailed simulation with accurate memory model)

### Manual Installation
We provide a build.sh script to automate the installation of the MUSA framework.  The user needs to edit build.sh with the path to the [software dependencies](###Dependencies).  The following paths need to be set in build.sh:
```
export INSDIR= # PATH to MUSA root directory                                                       
export PAPI= # PATH to PAPI installation directory                                                                          
export MPI= # PATH to MPI library installation directory                                                                    
export EXTRAE= # PATH to EXTRAE installation directory
export RAMULATOR= # PATH to RAMULATOR library
```

Once you set up your variable, simply execute the build.sh script and setup your PATH variable to include Mercurium compiler and MUSA executables.  The build script will create additional install and build folders.  The install folder will contain the final compiled version of the MUSA framework.
```
cd MUSA
./build.sh
export PATH=${MUSA_ROOT}/install/mcxx/bin:${PATH}
export PATH=${MUSA_ROOT}/install/bin:${PATH}
```

### Install with EasyBuild or SPACK packages
We provide EasyBuild and SPACK packages of MUSA, DynamoRIO, Extrae and Ramulator for distribution on HPC platforms. These packages assume that OpenMPI and GCC 11.0 are available on the system. Please contact Dimitrios Chasapis (dimitrios.chasapis@bsc.es) if you wish to obtain them.

For DEEP System users, these packages should be already available.

<!---
### Configuring your MUSA installation
At this point you have compiled a default version of MUSA.  To enable or disable features please see below a list of common configuration options for TaskSim (MUSA's core simulator framework).  You will need to edit build.sh or corresponding package and edit TaskSim's configure options.

| Option Name |      Value Type      |  Meaning |
|----------|:-------------:|:------:|
| --prefix |  String | Path to TaskSim's installation directory | 

TODO: add more options
-->