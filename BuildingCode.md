# Build Configuration
See [Examples](https://github.com/amanotk/pic-nix/wiki/Examples#build-examples) for specific build examples.

## Order of Shape Function
You can specify the order of shape function during the configuration.  
For instance, specifying `-D PICNIX_SHAPE_ORDER=4` will generate a configuration using the 4th-order shape function.  
We currently support shape functions up to 4th order. The 2nd-order will be used by default.  

## MPI Thread Support
By default, we assume that the thread support level of the backend MPI library is `MPI_THREAD_MULTIPLE`.  
You can specify `-D MPI_THREAD_MULTIPLE=OFF` to use a library that support only up to `MPI_THREAD_SERIALIZED` (such as Fujitsu MPI on Fugaku).  

## Using Cache File
CMake can read variables from a cache file.  
The 'cmake' directory provides various cache files for typical systems, including ones for Fugaku at Riken.

For instance, you can specify `cmake/linux-intel.cmake` via the command line to configure with Intel OneAPI and Intel MPI as follows:
```
$ cmake -S . -B build -C camke/linux-intel.cmake
```
If you always want to use specific compiler options, you can prepare your own cache file and specify for configuration.
