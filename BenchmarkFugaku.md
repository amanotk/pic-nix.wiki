# June 2024
## GCC-12.2 on computing node
- [[Revision|https://github.com/amanotk/pic-nix/tree/73a45e1368c22b9f736d23b13b3264d907dac1e3]]

### Serial Performance
- No significant dependence on chunk size has been seen (not shown).
- WT is only slightly slower than MC.
- Vector version performs better for around PPC >= 8.

| PPC        | 4          | 8          | 16         | 32          | 64         | 
| ---------- | ---------- | ---------- | ---------- | ----------- | ---------- | 
| MC2-Scalar | 3.8066e+05 | 3.8707e+05 | 3.9056e+05 | 3.9243e+05  | 3.9280e+05 | 
| MC3-Scalar | 2.2491e+05 | 2.2846e+05 | 2.3036e+05 | 2.3138e+05  | 2.3170e+05 | 
| MC4-Scalar | 1.1880e+05 | 1.1945e+05 | 1.1982e+05 | 1.2011e+05  | 1.2020e+05 | 
| MC2-Vector | 3.2416e+05 | 5.5620e+05 | 8.6477e+05 | 1.1956e+06  | 1.4717e+06 | 
| MC3-Vector | 1.7400e+05 | 2.7963e+05 | 4.3615e+05 |  6.1268e+05 | 7.6635e+05 | 
| MC4-Vector | 1.3074e+05 | 2.1141e+05 | 3.0737e+05 | 3.9809e+05  | 4.6597e+05 | 
| WT2-Vector | 3.2167e+05 | 5.5136e+05 | 8.5648e+05 | 1.1824e+06  | 1.4535e+06 | 
| WT3-Vector | 1.7176e+05 | 2.7558e+05 | 4.2893e+05 | 6.0117e+05  | 7.5032e+05 | 
| WT4-Vector | 1.2964e+05 | 2.1010e+05 | 3.0505e+05 | 3.9569e+05  | 4.6356e+05 | 

### Parallel Weak-Scaling Performance
- Slight degradation from 1 to 8 nodes for the small chunk.
- Otherwise excellent scaling has been observed.

| # Nodes | 1          | 8          | 24         | 96         | 384        | 1536       | 6144       | 
| ------- | ---------- | ---------- | ---------- | ---------- | ---------- | ---------- | ---------- | 
| Small   | 1.0838e+06 | 8.7271e+05 | 8.5949e+05 | 8.4357e+05 | 8.6001e+05 | 8.7774e+05 | 8.7755e+05 | 
| Large   | 1.1246e+06 | 1.1472e+06 | 1.1496e+06 | 1.1154e+06 | 1.1526e+06 | 1.1611e+06 | 1.1727e+06 | 

The number of chunks dimensions used are as follows.

| # Nodes | 1         | 8            | 24           | 96           | 384          | 1536          | 6144            | 
| ------- | --------- | ------------ | ------------ | ------------ | ------------ | ------------- | --------------- | 
| Small   | (8, 8, 6) | (16, 16, 12) | (16, 16, 36) | (32, 32, 36) | (64, 64, 36) | (64, 64, 144) | (128, 128, 144) | 
| Large   | (4, 4, 3) | (8, 8, 6)    | (8, 8, 18)   | (16, 16, 18) | (32, 32, 18) | (32, 32, 72)  | (64, 64, 72)    | 