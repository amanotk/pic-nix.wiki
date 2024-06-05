# Serial Performance
## Problem Description
This is intended to measure pure serial performance with and without vectorization.  
The number of particle pushes per core per sec is measured under the following conditions:
  - An unmagnetized pair plasma with the `thermal` example.  
  - One process and one thread without dynamic load balancing.  
  - Only one chunk for the entire domain with the default size of 16^3.  

## Performance Measurement
- [[Fugaku|BenchmarkFugaku#serial-performance]]  
- Kyoto  

# Parallel Weak-Scaling Performance
## Problem Description
This is intended to measure inter-node weak scaling performance without dynamic load balancing.  
The number of particle pushes per core per sec is measured under the following conditions:
  - An unmagnetized pair plasma with the `thermal` example.  
  - Number of threads per process: 4.  
  - Number of particles per cell: 32.  
  - Shape function: 2nd order.  
  - Interpolation method: MC.  
  - Vectorization mode: On.  

Two different chunk sizes (referred to as small or large) are adopted.  
  - Small: Number of chunks per core = 8 (chunk size of 8^3 cells).  
  - Large: Number of chunks per core = 1 (chunk size of 16^3 cells).  

Since the entire domain size is fixed, the numbers of chunks per core are different.

## Performance Measurement
- [[Fugaku|BenchmarkFugaku#parallel-weak-scaling-performance]]
- Kyoto