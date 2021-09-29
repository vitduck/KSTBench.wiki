## Introduction
QE is built from source using NVIDIA HPC toolkit (21.5) with the following configure options: 
```bash
./configure                  \
   --enable-openmp           \
   --with-cuda=[...]         \
   --with-cuda-cc=[...]      \
   --with-cuda-runtime=[...] \
   --with-scalapack=yes      \
   CC=nvcc  
```
* ScaLapack only serves as fallback for cuSOLVER which is now the de-facto solver for QE since v6.7
* The three CUDA-related parameters are automatically set during build phase by QE class. 
* Caveats 
  * cuSOLVER prior to CUDA 11.x may fail to diagonalize large matrices. See the discussion in [#30](https://gitlab.com/QEF/q-e-gpu/-/issues/30)
  * Without ```CC=nvcc```, QE crashes during startup or fail to utilize OpenMP threads. This is a known issue of the QE toolchains with  NVIDIA HPC Toolkit.

QE singularity image is obtained from [NGC](https://ngc.nvidia.com/catalog/containers/hpc:quantum_espresso)
```
singularity build QE-6.7.sif docker://nvcr.io/hpc/quantum_espresso:v6.7
```
* Caveats 
  * Pascal(sm60), Volta(sm70), or Ampere (sm80) NVIDIA GPU(s)
  * CPU supporting avx2_256 instruction set
  * CUDA driver version r460, -or- r450(>=.36.06), -or- r440(>=.33.01), -or- r418(>=.40.04)

## Using QE class
### Inputs 
| Input         | DFT | ecutwfc | ecutrho | ecutfock | nimage | kpoints | nqx1 | nqx2 | nqx3 | Parallel         |
|:-------------:|:---:|:-------:|:-------:|:--------:|:------:|:-------:|:----:|:----:|:----:|:----------------:|
| Ausurf_112.in | PBE | 30      | 120     | -        | -      | 2       | -    | -    | -    | -npool           |
| Si_512.in     | PBE | 40      | 160     | -        | -      | 1       | -    | -    | -    | -                |
| Si_64.in      | HSE | 30      | 120     | 120      | -      | 4       | 1    | 1    | 1    | -npool           |
| Si_neb.in     | NEB | 40      | 160     | -        | 16     | 4       | -    | -    | -    | -npool, -nimage  |
* ```Si_512.in``` case will fail if using CUDA SDK 10.1 (see above)

### Test script
A simple ```test_qe.py``` can be implemented as following:
```python
#!/usr/bin/env python3

from qe import Qe

qe = Qe(
    prefix = '../run/QE',
    input  = '../input/QE/Si_512.in')

qe.build()
qe.run()
qe.summary()
```

### Parameterized constructor
 
| Attribute | Option   | Default                      |
|-----------|----------|------------------------------|
| input     | --input  | 'Ausurf_112.in'              |
| npool     | --npool  | 1                            |
| nimage    | --nimage | 1                            |
| neb       | --neb    | False                        |
| nodes     | --nodes  | ```$SLURM_NNODES```          |
| ngpus     | --ngpus  | ```nvidia-smi -L \| wc -l``` |
| ntasks    | --ntasks | ngpus                        |
| omp       | --omp    | 4                            |
| sif       | --sif    | undef                        |
| prefix    | --prefix | ./                           |

* Parameters can be overridden via the built-in command-line interface.

### Prerequisites
Load required modules (source build):
```
module load python/3.9.5 nvidia_hpc_sdk/21.5
```
Load required modules (NGC):
```
module load python/3.9.5 pgi/19.1 mpi/openmpi-3.1.5 singularity/3.6.4
```

### Usage
Display help message:
```
test_qe.py -h
```
Use default parameters:
```
test_qe.py
```
Use command-line interface to set parameters:
```
test_qe.py --nodes 2 --ngpus 2 --ntasks 4 --omp 4
```
* 2 nodes 
* 2 GPUs per node 
* 4 MPI taks per node, i.e 2 MPI tasks per GPU 
* 4 OpenMP threads

Use command-line interface to switch to NEB calculations: 
```
test_qe.py --input ../input/QE/Si_neb.in --neb --nimage 2 
```
Use QE singularity image from NGC:
```
test_qe.py --sif ../images/QE/QE-6.7.sif
```

### Help message
```
usage: test_qe.py -i Si.in --sif QE-6.7.sif

QE Benchmark

Optional arguments:
  -h, --help           show this help message and exit
  -v, --version        show program's version number and exit
  -i, --input          input file
      --npool          k-points parallelization
      --nimage         image parallelization
      --neb            nudge elastic band calculation
      --nodes          number of node
      --ngpus          number of gpus per node
      --ntasks         number of mpi tasks per node
      --omp            number of openmp thread
      --sif            singulariy image
      --prefix         bin/build/output directory
```
### Test output (source build)
```bash
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# GPU 0: Tesla V100-PCIE-32GB
# GPU 1: Tesla V100-PCIE-32GB

# Environment: python/3.9.5 nvidia_hpc_sdk/21.5
# Output: ../run/QE/output/20210926_19:22:19/Si_512-n2_g2_p2_t1_k1_i1.out

   Node |   Ngpu |   Ntask |   Thread |   Npool |   Nimage |   Time(s)
--------+--------+---------+----------+---------+----------+-----------
      2 |      2 |       2 |        1 |       1 |        1 |     217.1
```

### Test output (NGC image)
```bash
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# GPU 0: Tesla V100-PCIE-32GB
# GPU 1: Tesla V100-PCIE-32GB

# Environment: python/3.9.5 pgi/19.1 mpi/openmpi-3.1.5 singularity/3.6.4
# Using NGC image
# Output: ../run/QE/output/20210927_00:06:26/Si_512-n2_g2_p2_t1_k1_i1.out

   Node |   Ngpu |   Ntask |   Thread |   Npool |   Nimage |   Time(s)
--------+--------+---------+----------+---------+----------+-----------
      2 |      2 |       2 |        1 |       1 |        1 |     172.2
```

### Scan script 
The following scrips demonstrate how to perform parameter scan over:
* Number of nodes 
* Number of MPI tasks per node 
* Number of OpenMP threads  

Looping over ```npool``` and ```nimage``` are possible depending on input files.

```python
#!/usr/bin/env python3

from qe import Qe

qe = Qe(
    prefix = '../run/QE',
    input  = '../input/QE/Si_512.in')

qe.build()

for nodes in [1, 2]:
    for ntasks in [2, 4]:
        for omp in [1, 2, 4]:
            qe.nodes  = nodes
            qe.ntasks = ntasks
            qe.omp    = omp
            
            qe.run()

#  qe.summary()
qe.summary(sort=1, order='<')
```
* The ```summary()``` method accept two additional parameters-*sort* and *order*-to sort the timing from fastest to slowest. 

### Scan output (source build)
```bash
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# GPU 0: Tesla V100-PCIE-32GB
# GPU 1: Tesla V100-PCIE-32GB

# Environment: python/3.9.5 nvidia_hpc_sdk/21.5
...

   Node |   Ngpu |   Ntask |   Thread |   Npool |   Nimage |   Time(s)
--------+--------+---------+----------+---------+----------+-----------
      2 |      2 |       2 |        4 |       1 |        1 |     176.6
      2 |      2 |       2 |        2 |       1 |        1 |     180.6
      2 |      2 |       2 |        1 |       1 |        1 |     188.0
      2 |      2 |       4 |        4 |       1 |        1 |     189.2
      2 |      2 |       4 |        2 |       1 |        1 |     190.9
      2 |      2 |       4 |        1 |       1 |        1 |     194.6
      2 |      2 |       8 |        4 |       1 |        1 |     223.4
      2 |      2 |       8 |        2 |       1 |        1 |     224.1
      2 |      2 |       8 |        1 |       1 |        1 |     226.5
      1 |      2 |       4 |        4 |       1 |        1 |     321.9
      1 |      2 |       4 |        2 |       1 |        1 |     325.9
      1 |      2 |       8 |        4 |       1 |        1 |     327.6
      1 |      2 |       8 |        2 |       1 |        1 |     329.3
      1 |      2 |       4 |        1 |       1 |        1 |     332.8
      1 |      2 |       8 |        1 |       1 |        1 |     333.3
      1 |      2 |       2 |        1 |       1 |        1 |     348.3
      1 |      2 |       2 |        2 |       1 |        1 |     351.5
      1 |      2 |       2 |        4 |       1 |        1 |     366.6
```
QE-GPU has the following performance characteristics:
* Best performance is obtained by keeping the ```Ntask/Ngpu``` ratio minimal. 
* OpenMP threading offer marginal performance gain (<5%) 