## Introduction
HPCG is standard HPC benchmark that perform multigrid preconditioned conjugate gardient (CG) in double precision floating points (FP64).  
The CUDA ports of HPCG are optimized by NVIDIA and bundled within [HPC-Benchmarks](https://ngc.nvidia.com/catalog/containers/nvidia:hpc-benchmarks) 
```
singularity pull --docker-login hpc-benchmarks:20.10-hpcg.sif docker://nvcr.io/nvidia/hpc-benchmarks:20.10-hpcg
```
* Caveats 
  * Ampere (sm80) GPUs. Optimization for other GPUs are not guaranteed  
  * CUDA driver version >= 450.36

## Iput file
``` 
HPCG input
KISTI
256 256 256
60
```
The format of input file is as following: 
* 1st line: comment (not used)
* 2nd line: comment (not used) 
* 3rd line: grid size. ```256x256x256``` is recommended for K40, V100 
* 4th line: run time in sec. ```1800``` is recommended for rated performance 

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

### Parameterized constructor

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

### Prerequisites
Load required modules: 
```
module load python/3.9.5 gcc/8.3.0 cuda/10.1 cudampi/openmpi-test_2 singularity/3.6.4
```

### Usage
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
* Number of nodes 
* Number of OpenMP threads 
* Grid size of 64, 128 and 256

```python
#!/usr/bin/env python3

from hpcg import Hpcg

hpcg = Hpcg(
    prefix = '../run/HPCG',
    sif    = '../images/hpc-benchmarks_20.10-hpcg.sif')

for nodes in [1, 2]:
    for omp in [1, 2, 4]:
        for grid in [64, 128, 256]:
            hpcg.nodes = nodes
            hpcg.omp   = omp
            hpcg.grid  = [grid, grid, grid]

            hpcg.run()

hpcg.summary()
```
### Scan output 
```bash
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# GPU 0: Tesla V100-PCIE-32GB
# GPU 1: Tesla V100-PCIE-32GB

# Environment: python/3.9.5 gcc/8.3.0 cuda/10.1 cudampi/openmpi-test_2 singularity/3.6.4
...

   Node |   Ngpu |   Thread |   Mpi |        Grid |   Time(s) |   SpMV(GFlops) |   SymGS(GFlops) |   Total(GFlops) |   Final(GFlops)
--------+--------+----------+-------+-------------+-----------+----------------+-----------------+-----------------+-----------------
      1 |      2 |        1 | 2x1x1 |    64x64x64 |      57.8 |          169.4 |           133.3 |           131.0 |           125.1
      1 |      2 |        1 | 2x1x1 | 128x128x128 |      60.0 |          223.0 |           279.7 |           261.1 |           255.0
      1 |      2 |        1 | 2x1x1 | 256x256x256 |      61.8 |          223.3 |           321.1 |           294.8 |           278.3
      1 |      2 |        2 | 2x1x1 |    64x64x64 |      57.5 |          169.4 |           132.6 |           130.5 |           124.5
      1 |      2 |        2 | 2x1x1 | 128x128x128 |      60.0 |          222.9 |           279.5 |           261.1 |           255.5
      1 |      2 |        2 | 2x1x1 | 256x256x256 |      61.8 |          223.3 |           321.1 |           294.8 |           279.1
      1 |      2 |        4 | 2x1x1 |    64x64x64 |      59.5 |          169.1 |           133.6 |           131.2 |           125.5
      1 |      2 |        4 | 2x1x1 | 128x128x128 |      60.1 |          222.9 |           279.3 |           260.9 |           255.9
      1 |      2 |        4 | 2x1x1 | 256x256x256 |      61.8 |          223.3 |           321.1 |           294.7 |           279.5
      2 |      2 |        1 | 2x2x1 |    64x64x64 |      58.3 |          332.4 |           255.4 |           251.4 |           235.0
      2 |      2 |        1 | 2x2x1 | 128x128x128 |      60.2 |          443.6 |           550.7 |           514.1 |           491.7
      2 |      2 |        1 | 2x2x1 | 256x256x256 |      62.1 |          445.3 |           640.1 |           587.6 |           554.8
      2 |      2 |        2 | 2x2x1 |    64x64x64 |      58.4 |          332.1 |           255.8 |           251.8 |           235.9
      2 |      2 |        2 | 2x2x1 | 128x128x128 |      60.0 |          443.7 |           552.3 |           515.8 |           495.0
      2 |      2 |        2 | 2x2x1 | 256x256x256 |      62.0 |          445.3 |           640.1 |           587.7 |           556.3
      2 |      2 |        4 | 2x2x1 |    64x64x64 |      58.4 |          332.4 |           255.8 |           251.8 |           235.7
      2 |      2 |        4 | 2x2x1 | 128x128x128 |      60.3 |          443.7 |           552.6 |           516.3 |           496.2
      2 |      2 |        4 | 2x2x1 | 256x256x256 |      62.0 |          445.3 |           640.1 |           587.7 |           556.9

SpMV:  sparse matrix-vector multiplication
SymGS: symmetric Gauss-Seidel method
Total: total performance
Final: total performance including initialization overhead
 ```