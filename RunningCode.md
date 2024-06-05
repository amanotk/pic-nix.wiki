# Configuration
## Application Section
### `basedir`
All the output will be saved under the directory.

### `log`
Configuration for logging.

### `mpistream`
For debugging. To be written.

### `rebalance`
Configuration for the dynamic load balancing.
Example:
```
"rebalance": {
    "interval": 100,
    "loglevel": 1
}
```
will perform the rebalance every 100 time steps.  
The `loglevel` controls the amount of logs for the rebalance.

### `option`
Global options. 
Example:
```
"option": {
    "interpolation": "mc",
    "vectorization": "vector"
}
```
- `interpolation`: is the method of interpolation from the field to particles. Either `mc` or `wt` (`mc` by default).
- `vectorization`: is the vectorization mode. Either `vector` or `scalar` (`vector` by default).

# Diagnostic Section
To be written.

# Parameter Section
## Grid and Chunk
The number of grids and chunks can be specified by the following options:
- `Nx`: The number of grids in the x-direction (for the entire domain).
- `Ny`: The number of grids in the y-direction (for the entire domain).
- `Nz`: The number of grids in the z-direction (for the entire domain).
- `Cx`: The number of chunks in the x-direction.
- `Cy`: The number of chunks in the y-direction.
- `Cz`: The number of chunks in the z-direction.

Consequently, the chunk size is given by (`Nx/Cx`, `Ny/Cy`, `Nz/Cz`).  
The number of chunks `Cx`, `Cy`, `Cz` can be arbitrary integers (i.e., not necessarily be power of 2) as long as the chunk sizes are integers.
