# Build Examples
Following examples assume that your current directory is the repository top directory.

## GCC
Assume a standard MPI library (such as OpenMPI, MPICH, etc) is installed.  
Then, you can simply build the code via:
```
$ cmake -S . -B build -C camke/linux-gcc.cmake
$ cmake --build build
```

## Intel OneAPI with IntelMPI
You can do as follows in a typical Intel-based supercomputer environment.
```
$ cmake -S . -B build -C camke/linux-intel.cmake
$ cmake --build build
```

## GCC on Fugaku
As of August 2024, the best performance is obtained with GCC-12.2, which can compile only on the computing node.  
Suppose you are in an interactive session on a computing node. You first have to set up your compiler configuration.
```
$ . /vol0004/apps/oss/spack/share/spack/setup-env.sh
$ spack load gcc@12.2.0 fujitsu-mpi%gcc@8.5.0
```
Now you can configure and build the code:
```
$ cmake -S . -B build -C cmake/fugaku-gcc.cmake -D PICNIX_SHAPE_ORDER=4
$ cmake --build build
```
which configures the code with the 4th-order shape function.