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