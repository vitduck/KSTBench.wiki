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
* The three CUDA-related parameters are automatically figured out during build phase by QE class. 
* Unless *CC* is set to *nvcc*, QE crashes during startup at worst or fail to utilize OpenMP thread at best.  
  * This is a known issue of the QE toolchains with the introduction of NVIDIA HPC Toolkit.
  * cuSOLVER prior to CUDA 11.x may fail to diagonalize large matrices. 
* Both *pw.x* and *neb.x* binaries are built.

## Using QE class
### Inputs 
| Input         | DFT | ecutwfc | ecutrho | ecutfock | nimage | kpoints | nqx1 | nqx2 | nqx3 | Parallel         |
|:-------------:|:---:|:-------:|:-------:|:--------:|:------:|:-------:|:----:|:----:|:----:|:----------------:|
| Ausurf_112.in | PBE | 30      | 120     | -        | -      | 2       | -    | -    | -    | -npool           |
| Si_512.in     | PBE | 40      | 160     | -        | -      | 1       | -    | -    | -    | -                |
| Si_64.in      | HSE | 30      | 120     | 120      | -      | 4       | 1    | 1    | 1    | -npool           |
| Si_neb.in     | NEB | 40      | 160     | -        | 16     | 4       | -    | -    | -    | -npool, -nimage  |

### Test scritp
A simple *test_qe.py* can be implemented as following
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
### Attributes 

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
| sif       | --sif    | Undef                        |
| prefix    | --prefix | ./                           |

* Parameters can be overridden via the built-in command-line interface.


### Examples 
Load required modules (source build):
```
module load python/3.9.5 nvidia_hpc_sdk/21.5
```
Load required modules (NGC):
```
module load python/3.9.5 pgi/19.1 mpi/openmpi-3.1.5 singularity/3.6.4
```
Display help message:
```
test_qe.py -h
```
Use default parameters:
```
test_qe.py
```
Use command-line interface to set parameters:
* 2 nodes 
* 2 GPUs per node 
* 4 MPI taks per node, i.e 2 MPI tasks per GPU 
* 4 OpenMP threads
```
test_qe.py --nodes 2 --ngpus 2 --ntasks 4 --omp 4
```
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
Output file name, for example *Si_512-n2_g2_p2_t1_k1_i1.out* is indexed by: 
* number of nodes 
* number of GPUs per nodes 
* number of MPI tasks per node 
* number of OpenMP threads 
* npool 
* nimage 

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
QE NGC image does not work with NVIDIA HPC (21.5). Source built OpenMPI is used here instead. 

### Scan script 
The following scrips demonstrate how to perform parameter scan over
* number of nodes 
* number of GPU per node 
* number of MPI tasks per node 
* number of OpenMP threads
```python
#!/usr/bin/env python3

from qe import Qe

qe = Qe(
    prefix = '../run/QE',
    input  = '../input/QE/Si_512.in')

qe.build()

for nodes in [1, 2]:
    for ngpus in [1, 2]:
        for ntasks in [1, 2, 4]:
            if ntasks < ngpus:
                continue
            for omp in [1, 2, 4]:
                qe.nodes  = nodes
                qe.ngpus  = ngpus
                qe.ntasks = ntasks
                qe.omp    = omp

                qe.run()

#  qe.summary()
qe.summary(sort=1, order='<')
```
We skips the case in which number of tasks is less than number of GPUs per node. 
* The ```summary()``` method can accept additional parameters to sort the timing from fastest to slowest. 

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
      2 |      2 |       2 |        4 |       1 |        1 |     194.7
      2 |      2 |       2 |        2 |       1 |        1 |     199.1
      2 |      2 |       4 |        4 |       1 |        1 |     201.8
      2 |      2 |       4 |        2 |       1 |        1 |     204.0
      2 |      2 |       2 |        1 |       1 |        1 |     207.2
      2 |      2 |       4 |        1 |       1 |        1 |     207.7
      2 |      1 |       1 |        1 |       1 |        1 |     254.8
      2 |      1 |       1 |        2 |       1 |        1 |     259.2
      2 |      1 |       2 |        4 |       1 |        1 |     260.1
      2 |      1 |       2 |        2 |       1 |        1 |     264.4
      2 |      1 |       4 |        4 |       1 |        1 |     266.7
      2 |      1 |       4 |        2 |       1 |        1 |     272.6
      2 |      1 |       2 |        1 |       1 |        1 |     272.7
      2 |      1 |       1 |        4 |       1 |        1 |     274.5
      2 |      1 |       4 |        1 |       1 |        1 |     275.8
      1 |      2 |       4 |        4 |       1 |        1 |     354.1
      1 |      2 |       4 |        2 |       1 |        1 |     360.0
      1 |      2 |       2 |        1 |       1 |        1 |     360.5
      1 |      2 |       2 |        2 |       1 |        1 |     364.2
      1 |      2 |       4 |        1 |       1 |        1 |     367.0
      1 |      2 |       2 |        4 |       1 |        1 |     380.5
      1 |      1 |       1 |        1 |       1 |        1 |     412.6
      1 |      1 |       1 |        2 |       1 |        1 |     413.6
      1 |      1 |       1 |        4 |       1 |        1 |     416.0
      1 |      1 |       2 |        1 |       1 |        1 |     461.3
      1 |      1 |       2 |        2 |       1 |        1 |     465.1
      1 |      1 |       4 |        2 |       1 |        1 |     468.4
      1 |      1 |       4 |        4 |       1 |        1 |     468.9
      1 |      1 |       4 |        1 |       1 |        1 |     476.1
      1 |      1 |       2 |        4 |       1 |        1 |     481.6
```
QE-GPU has the following performance characteristics:
* Best performance is obtained when assigning one MPI process per GPU. 
* Performance gain from OpenMP threading is rather minimal.   

### CPU-GPU Affinity