## Introduction
GROMACS (2020.2) is built from source with the following configure options: 

```shell
cmake ..                    \
    -DGMX_OPENMP=ON         \
    -DGMX_GPU=ON            \
    -DGMX_SIMD=AVX2_256     \
    -DGMX_DOUBLE=OFF        \
    -DGMX_FFT_LIBRARY=fftw3 \
    -DGMX_BUILD_OWN_FFTW=ON
```
* GROMACS offers two MPI implementation: 
  * Built-in thread-MPI with no multi-node support
  * Standard MPI via ```-DGMX_MPI=ON```

GROMACS singularity image is obtained from [NGC](https://ngc.nvidia.com/catalog/containers/hpc:gromacs): 
```
singularity build gromacs-2020_2.sif docker://nvcr.io/hpc/gromacs:2020.2
```
* Caveats
  * Pascal(sm60), Volta(sm70), or Ampere (sm80) NVIDIA GPU(s)
  * CPU supporting avx2_256 instruction set
  * CUDA driver version >= r450, -or- r418, -or- r440
  * Thread-MPI support only for experimental GPUDirect features. 
  * [Creating Faster Molecular Dynamics Simulations with GROMACS 2020](https://developer.nvidia.com/blog/creating-faster-molecular-dynamics-simulations-with-gromacs-2020/) 

## Using GROMACS class 
### Input 
<p align="center">
  <img src="https://i.postimg.cc/9Mf76Kb9/stmv.png">
</p>

The ```stmv.tpr``` input of aproximately 1 million atoms severs as a standard benchmark for CUDA port of GROMACS. 
* [Bringing GROMACS Up to Speed on Modern Multi-GPU Systems](https://developer.nvidia.com/gtc/2019/video/s9270)
* [Heterogeneous parallelization and acceleration of molecular dynamics simulations in GROMACS](https://aip.scitation.org/doi/10.1063/5.0018516)

### Test script 
A simple ```test_gromacs.py``` can be implemented as following
```python
#!/usr/bin/env python3

from gromacs import Gromacs

gmx = Gromacs(
    prefix = '../run/GROMACS', 
    input  = '../input/GROMACS/stmv.tpr', 
    nsteps = 4000) 

gmx.build()
gmx.run()
gmx.summary()
```

### Parameterized constructor

| Attribute | Option     | Default                      |
|-----------|------------|------------------------------|
| input     | --input    | 'stmv.in'                    |
| nsteps    | --nsteps   | 10000                        |
| tune_pme  | --tune_pme | False                        |
| nodes     | --nodes    | ```$SLURM_NNODES```          |
| ngpus     | --ngpus    | ```nvidia-smi -L \| wc -l``` |
| ntasks    | --ntasks   | ngpus                        |
| omp       | --omp      | 4                            |
| sif       | --sif      | undef                        |
| prefix    | --prefix   | ./                           |

* Parameters can be overridden via the built-in command-line interface.

### Prerequisites
Load required modules (source build): 
```
module load gcc/8.3.0 cuda/10.1 cudampi/openmpi-3.1.5
```
Load required modules (NGC): 
```
module load gcc/8.3.0 cuda/10.1 cudampi/openmpi-3.1.5 singularity/3.6.4
```

### Usage
Display help message:
```
test_groamacs.py -h 
``` 
Use default parameters: 
```
test_gromacs.py 
```
Use command-line line to set parameters: 
```
test_gromacs.py --nodes 2 --ngpus 2 --ntasks 8 --omp 4 --tune_pme 
```
* 2 nodes 
* 2 GPUs per node 
* 8 MPI  tasks per node 
* 4 OpenMP threads 
* Enable PME tuning 

Use GROMACS singularity image from NGC:
```
test_gromacs.py --sif ../images/GROMACS/gromacs-2020_2.sif*
```

### Help message 
```
usage: test_gromacs.py -i stmv.tpr --sif gromacs-2020_2.sif

GROMACS Benchmark

Optional arguments:
  -h, --help           show this help message and exit
  -v, --version        show program's version number and exit
  -i, --input          input file
      --nsteps         number of md steps
      --tune_pme       optimize pme grids and shift workload to GPU
      --nodes          number of node
      --ngpus          number of gpus per node
      --ntasks         number of mpi tasks per node
      --omp            number of openmp thread
      --sif            singulariy image
      --prefix         bin/build/output directory
```

### Test output (source build) 
```
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# GPU 0: Tesla V100-PCIE-32GB
# GPU 1: Tesla V100-PCIE-32GB

# Environment: python/3.9.5 cuda/10.1 gcc/8.3.0 cudampi/openmpi-3.1.5_hwloc singularity/3.6.4
# Output: ../run/GROMACS/output/20210928_20:03:34/stmv-n2_g2_p40_t1.log

   Node |   Ngpu |   Ntask |   Thread |   Perf(ns/day)
--------+--------+---------+----------+----------------
      2 |      2 |      40 |        1 |           16.5
```

### Test output (NGC) 
```
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# GPU 0: Tesla V100-PCIE-32GB
# GPU 1: Tesla V100-PCIE-32GB

# Environment: python/3.9.5 cuda/10.1 gcc/8.3.0 cudampi/openmpi-3.1.5_hwloc singularity/3.6.4
# Using NGC image
# Output: ../run/GROMACS/output/20210928_20:07:31/stmv-n1_g2_p40_t1.log

   Node |   Ngpu |   Ntask |   Thread |   Perf(ns/day)
--------+--------+---------+----------+----------------
      1 |      2 |      40 |        1 |           13.0
```
* Note that NGC version does not offer multi-node support. Thus, the script forces ```--nodes=1```. 

### Scan script 
The following scrips demonstrate how to perform parameter scan over: 
* Number of nodes 
* Number of MPI tasks 
* Number of OpenMP threads 

```python
#!/usr/bin/env python3

from gromacs import Gromacs

gmx = Gromacs(
    prefix = '../run/GROMACS',
    input  = '../input/GROMACS/stmv.tpr',
    nsteps = 4000)

gmx.build()

for nodes in [1, 2]:
    for ntasks in [8, 16, 32, 40]:
        omp = 1
        while omp <= int(40/ntasks):
            gmx.nodes  = nodes
            gmx.ntasks = ntasks
            gmx.omp    = omp

            gmx.run()

            omp *= 2

gmx.summary()
```
* We make sure that combination of MPI tasks and OpenMP thread does not exeed the host's number of physical cores

### Scan output (source build) 
```
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# GPU 0: Tesla V100-PCIE-32GB
# GPU 1: Tesla V100-PCIE-32GB

# Environment: python/3.9.5 cuda/10.1 gcc/8.3.0 cudampi/openmpi-3.1.5_hwloc singularity/3.6.4
...

   Node |   Ngpu |   Ntask |   Thread |   Perf(ns/day)
--------+--------+---------+----------+----------------
      1 |      2 |       8 |        1 |            5.7
      1 |      2 |       8 |        2 |            7.0
      1 |      2 |       8 |        4 |            9.8
      1 |      2 |      16 |        1 |            7.1
      1 |      2 |      16 |        2 |           10.1
      1 |      2 |      32 |        1 |           11.4
      1 |      2 |      40 |        1 |           12.1
      2 |      2 |       8 |        1 |            9.6
      2 |      2 |       8 |        2 |           11.3
      2 |      2 |       8 |        4 |           14.6
      2 |      2 |      16 |        1 |           12.3
      2 |      2 |      16 |        2 |           15.0
      2 |      2 |      32 |        1 |           17.7
      2 |      2 |      40 |        1 |           18.6
```
GROMACS has the following performance characteristic: 
* For small number of nodes and GPUs, it is probably more beneficial to use only MPI parallelization. 

## Performance tuning
<p align="center">
  <img src="https://i.postimg.cc/x1krj3jb/PME.png">
</p>

The above result was obtained with 2 Testla V100s. 
```
test_gromacs.py --nodes 1 --tune_pme 
```
The PME relavent section of output is 
```
DD  step 99 load imb.: force  1.5%
step  600: timed with pme grid 160 160 160, coulomb cutoff 1.200: 2673.8 M-cycles
step  800: timed with pme grid 128 128 128, coulomb cutoff 1.355: 2659.8 M-cycles
step 1000: timed with pme grid 112 112 112, coulomb cutoff 1.549: 3119.8 M-cycles
step 1200: timed with pme grid 120 120 120, coulomb cutoff 1.446: 2817.1 M-cycles
step 1400: timed with pme grid 128 128 128, coulomb cutoff 1.355: 2625.3 M-cycles
step 1600: timed with pme grid 144 144 144, coulomb cutoff 1.205: 2363.2 M-cycles
              optimal pme grid 144 144 144, coulomb cutoff 1.205

NOTE: DLB can now turn on, when beneficial

step 2000: resetting all time and cycle counters
```
By shifting a portion of PME workload to GPU, a perfomance gain of 20% can be archived. 
* Half way through the simulation, i.e ```step 2000```, the timing must be reset after finding an optimal PME grid