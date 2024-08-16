# Configuration File
The application supports both TOML and JSON formats for the configuration file.  
While both formats are acceptable, TOML is the default and recommended format due to its human-readable nature.

## `application` section
This section in the configuration file is used to specify various settings and options for the application. This section is mandatory.

* `basedir` (string, optional, default ".")  
  Specifies the base directory for the application under which all output will be saved.  
  If not empty and the directory doesn't exist, it will be created during initialization.
* `iomode` (string, optional, default "mpiio")  
  Specifies IO mode for diagnostics. Either `mpiio` or `posix`.

Example:
```toml
[application]
  basedir = 'data'
  iomode = 'posix'
```

### `application.log` (table, optional)
Configuration for logging settings. The log file is stored in MessagePack format (.msgpack extension). The file is automatically flushed when either the `interval` steps are reached or the `flush` time has elapsed. The actual log file path will be `<basedir>/<path>/<prefix>.msgpack`.

* `interval` (integer, optional, default 100)  
  Specifies how often (in steps) the log file should be written.
* `prefix` (string, optional, default "log")  
  Specifies the prefix for the log file name. The final log file will be named `<prefix>.msgpack`.
* `path` (string, optional, default ".")  
  Specifies the directory (relative to `basedir`) where log files will be stored.
* `flush` (float, optional, default 10.0)  
  Specifies the maximum time (in seconds) between log flushes.  
  If this time is exceeded, logs will be flushed regardless of the `interval` setting.

Example:
```toml
[application.log]
prefix = "simulation"
path = "log"
interval = 50
flush = 5.0
```

### `application.mpistream` (table, optional)
Configuration for MPI stream redirection. This section controls how stdout and stderr from MPI processes are redirected and managed.

* `path` (string, optional, default "")  
   Specifies the directory path where redirected output files will be stored.  
   If not specified or empty, stdout/stderr will be redirected to `/dev/null` except for the root rank.

* `max_files_per_dir` (integer, optional, default 1024)  
   Specifies the maximum number of files allowed in a single directory.  
   If the number of MPI processes exceeds this value, recursive subdirectories will be created automatically.

Example:

```toml
[application.mpistream]
path = "mpi_output"
max_files_per_dir = 2048
```

### ``application.rebalance`` (table, optional)
Configuration for load balancing operations. This section controls how often the application performs dynamic load balancing.

* `interval` (integer, optional, default 10)  
   Specifies how often (in steps) the application should check and potentially perform load balancing.  
   Load balancing will be considered every `interval` steps.  
* `loglevel` (integer, optional, default 1)  
   Specifies the verbosity level for logging rebalance operations.  
   Higher values result in more detailed logging of rebalancing activities.  

Example:

```toml
[application.rebalance]
interval = 20
loglevel = 2
```

### `application.option` (table, optional)
Configuration for various simulation options.

* `vectorization` (table or string, optional, default "scalar")  
  Controls the vectorization mode for different parts of the simulation.  
  If specified as a string, it can be either "scalar" or "vector".  
  If specified as a table, it can have the following keys and values can be either "scalar" or "vector":  
    * `position` (string): Vectorization mode for position updates.  
    * `velocity` (string): Vectorization mode for velocity updates.  
    * `current` (string): Vectorization mode for current deposition.  
    * `moment` (string): Vectorization mode for moment calculation.  
* `seed_type` (string, optional, default "random")  
  Specifies the type of seed for the random number generator.  
  Valid values:
    * "random": Use a randomly generated seed.
    * "fixed": Use the chunk ID as the seed.
* `interpolation` (string, optional, default "mc")  
  Specifies the interpolation method for field-particle interactions.
  Valid values:  
    * "mc": Use momentum-conserving interpolation.
    * "wt": Use energy-conserving (weight) interpolation.
* `friedman` (float, optional, default 0.0)
  Sets the coefficient for the Friedman filter used in field updates.
* `cell_load` (float, optional, default 1.0)
  Specifies the computational load factor for each cell.

Example:

```toml
[application.option]
vectorization = "vector"
seed_type = "fixed"
interpolation = "wt"
friedman = 0.1
cell_load = 2.0
```

## `diagnostic` section

The `diagnostic` section in the configuration file allows you to specify various diagnostic outputs for your simulation.

### General Structure
The diagnostic section in the configuration file is specified as an array of diagnostics, allowing multiple diagnostic configurations to be defined. Each diagnostic is represented by a separate `[[diagnostic]]` entry.

Example:
```toml
[[diagnostic]]
name = "diagnostic_name1"
prefix = "diagnostic_prefix1"
interval = 100

[[diagnostic]]
name = "diagnostic_name2"
prefix = "diagnostic_prefix2"
interval = 1000
```

Each entry will be processed based on the `name` (specifies the type of diagnostic), and the result will be saved to the directory specified by `prefix`. In other words, you may have multiple entries with the same diagnostic type but with different parameters.

### Common Parameters
These parameters are applicable to all diagnostic types:

  * `interval` (integer, optional): Specifies how often the diagnostic should be performed, in simulation steps.
  * `begin` (integer, optional, default: 0): The step at which to start the diagnostic.
  * `end` (integer, optional, default: maximum integer value): The step at which to end the diagnostic.
  * `prefix` (string, optional): A prefix for the output files.

### `history`
The history diagnostic tracks the time evolution of various global quantities, such as the time step, simulation time, divergence errors of E and B fields, electromagnetic energy, and particle energy for each species.

Example:
```toml
[[diagnostic]]
name = "history"
interval = 100
```

### `load`
The load diagnostic provides information about the computational workload distribution.

Example:
```toml
[[diagnostic]]
name = "load"
interval = 1000
prefix = "load"
```

### `resource`
The resource diagnostic provides information about computational resource usage.  
You may specify the parameters:  
  * `node` (string, optional): Specifies the level of detail for node-level statistics.
  * `rank` (string, optional): Specifies the level of detail for rank-level statistics.

Output options for `node` and `rank`:
  * `"stats"`: Provides statistical summary (min, max, mean, quartiles).
  * `"full"`: Provides both statistical summary and full data for each node/rank.

Example:
```toml
[[diagnostic]]
name = "resource"
interval = 1000
node = "full"
rank = "stats"
```

### `field`
The field diagnostic outputs electromagnetic field and moment data.

Example:
```toml
[[diagnostic]]
name = "field"
interval = 100
prefix = "field_output"
```

### `particle`
The particle diagnostic outputs randomly selected particle data for all species.

Parameters specific to this diagnostic:
  * `fraction` (float, optional, default: 0.01): Fraction of particles to output.

Example:
```toml
[[diagnostic]]
name = "particle"
interval = 1000
fraction = 0.01
prefix = "particle_output"
```

### `pickup_tracer`
This diagnostic marks particles as tracers based on specified criteria.

Parameters specific to this diagnostic:
- `species` (integer, optional, default: 0): Particle species to pick tracers from.
- `xmin`, `xmax`, `ymin`, `ymax`, `zmin`, `zmax` (float, optional): Spatial bounds for picking tracers.
- `fraction` (float, optional): Fraction of particles within the specified bounds to mark as tracers.

Example:
```toml
[[diagnostic]]
name = "pickup_tracer"
interval = 1000
species = 0
xmin = 0.0
xmax = 1.0
ymin = 0.0
ymax = 1.0
zmin = 0.0
zmax = 1.0
fraction = 0.001
```

### `tracer`
This diagnostic outputs data for particles marked as tracers.

Parameters specific to this diagnostic:
- `species` (integer, optional, default: 0): Particle species to output tracer data for.

```toml
[[diagnostic]]
name = "tracer"
interval = 100
species = 0
prefix = "tracer_output"
```

## `parameter` section
### Grid and Chunk
The number of grids and chunks can be specified by the following options:
- `Nx`: The number of grids in the x-direction (for the entire domain).
- `Ny`: The number of grids in the y-direction (for the entire domain).
- `Nz`: The number of grids in the z-direction (for the entire domain).
- `Cx`: The number of chunks in the x-direction.
- `Cy`: The number of chunks in the y-direction.
- `Cz`: The number of chunks in the z-direction.

Consequently, the chunk size is given by (`Nx/Cx`, `Ny/Cy`, `Nz/Cz`).  
The number of chunks `Cx`, `Cy`, `Cz` can be arbitrary integers (i.e., not necessarily be power of 2) as long as the chunk sizes are integers.
