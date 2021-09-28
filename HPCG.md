## Introduction

## Iput file
``` 
HPCG input
KISTI
256 256 256
60
```
The format of input file: 
* 1st line: comment 
* 2nd line: comment 
* 3rd line: a grid of ```256x256x256``` is recommended for K40, V100 
* 4th line: a simulation of ```1800```s is recommended for rated performance 

## Using HPCG class 
### Test script 
A simple ```test_hpcg.py``` can be implemented as following
```python
#!/usr/bin/env python3 

from hpcg import Hpcg

hpcg = Hpcg(
    prefix = '../run/HPCG',
    sif    = '../images/hpc-benchmarks_20.10-hpcg.sif')

hpcg.run() 
hpcg.summary()
#hpl.summary(sort=1, order='>')
```

### Attributes 

| Attribute | Option   | Default                       |
|-----------|----------|-------------------------------|
| grid      | --grid   | 256 256 256                   |
| time      | --time   | 60                            |
| nodes     | --nodes  | ```$SLURM_NNODES```           |
| ngpus     | --ngpus  | ```nvidia-smi -L \| wc -l```  |
| ntasks    | --ntasks | ngpus                         |
| omp       | --omp    | 4                             |
| sif       | --sif    | hpc-benchmarks_20.10-hpcg.sif |
| prefix    | --prefix | ./                            |

* Parameters can be overridden via the built-in command-line interface.

### Examples
Load required modules: 
```
module load python/3.9.5 gcc/8.3.0 cuda/10.1 cudampi/openmpi-test_2 singularity/3.6.4
```
Display help mesage: 
```
test_hpcg.py -h
```
Use default parameters: 
```
test_hpcg.py 
```
Use command-line interface to set parameters:
```
test_hpcg.py -g 128 128 128 -t 1800 --nodes 1 --ngpus 4 --omp 8
```
* 128x128x128 grid 
* 1800(s) runtime 
* 1 nodes 
* 4 GPUS 
* 8 OpenMP threads 

### Help message
```
usage: test_hpcg.py -g 256 256 256 -t 60 --omp 8 --sif hpc-benchmarks_20.10-hpcg.sif

HPCG benchmark

Optional arugments:
  -h, --help           show this help message and exit
  -v, --version        show program's version number and exit
  -g, --grid           3-dimensional grid
  -t, --time           targeted run time
      --nodes          number of nodes
      --ngpus          number of gpus per node
      --omp            number of omp threads
      --sif            path of singularity images
      --prefix         bin/build/output dir
```
### Test output 
```
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# GPU 0: Tesla V100-PCIE-32GB
# GPU 1: Tesla V100-PCIE-32GB

# Environment: gcc/8.3.0 cuda/10.1 cudampi/openmpi-test_2 singularity/3.6.4 python/3.9.5
# Output: ../run/HPCG/output/20210928_19:49:31/HPCG-n2-g2-t4-256x256x256.out

   Node |   Ngpu |   Thread |   Mpi |        Grid |   Time(s) |   SpMV(GFlops) |   SymGS(GFlops) |   Total(GFlops) |   Final(GFlops)
--------+--------+----------+-------+-------------+-----------+----------------+-----------------+-----------------+-----------------
      2 |      2 |        4 | 2x2x1 | 256x256x256 |      62.0 |          445.3 |           640.3 |           587.7 |           557.2

SpMV:  sparse matrix-vector multiplication
SymGS: symmetric Gauss-Seidel method
Total: total performance
Final: total performance including initialization overhead
```

### Scan script
The following scrips demonstrate how to perform parameter scan over:
* number of nodes 
* grid size
* number of GPUs per node 
* number of OpenMP threads 

```python
#!/usr/bin/env python3 

from hpcg import Hpcg

hpcg = Hpcg(
    prefix = '../run/HPCG',
    sif    = '../images/hpc-benchmarks_20.10-hpcg.sif')

for nodes in [1, 2]:
    for ngpus in [1, 2]: 
        for omp in [1, 2, 4]: 
            for grid in [64, 128, 256]: 
                hpcg.nodes = nodes
                hpcg.ngpus = ngpus
                hpcg.omp   = omp
                hpcg.grid  = [grid, grid, grid]
                
                hpcg.run() 

# hpcg.summary()
hpcg.summary(sort=1, order='>')
```