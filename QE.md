## Introduction
QE is built with NVIDIA HPC toolkit (21.5) using the following configure options: 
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
* CUDA-related parameters are automatically figured out by the script. 
* Unless *CC* is set to *nvcc*, QE will either crash during startup or fail to utilize OpenMP thread.    
* Both *pw.x* and *neb.x* are built.

## Inputs 
| Input         | N   | DFT | Scalability | ecutwfc | ecutrho | ecutfock | nimage | kpoints | nqx1 | nqx2 | nqx3 | Parallelization  |
|---------------|-----|-----|-------------|---------|---------|----------|--------|---------|------|------|------|------------------|
| Ausurf_112.in | 112 | PBE | ~O(N^3)     | 30      | 120     | -        | -      | 2       | -    | -    | -    | -npool           |
| Si_512.in     | 512 | PBE | ~O(N^3)     | 40      | 160     | -        | -      | 1       | -    | -    | -    | -                |
| Si_64.in      | 64  | HSE | ~O(N^5)     | 30      | 120     | 120      | -      | 4       | 1    | 1    | 1    | -npool           |
| Si_neb.in     | 64  | PBE | ~O(N^3)     | 40      | 160     | -        | 16     | 4       | -    | -    | -    | -npool, -nimage  |
* HSE requires one MPI tasks for GPU for best performance.
* NEB requires at least one image per GPU. Thus number of images must be less than or equal number of GPU.

## Using QE class
A simple test_qe.py can be implemented as following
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
* At least prefix should be set via the constructor.
* Other parameters can be overridden via the built-in command-line interface.
## Command-line interface 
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
## Examples 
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
./test_qe.py --nodes 2 --ngpus 2 --ntasks 4 --omp 4
```
use singularity version from NGC: 
```
./test_qe.py --sif ../images/QE/QE-6.7.sif
```
## Result 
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
## Parameter scan script 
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
        for ntasks in [1, 2, 4, 8]:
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
* The summary() method accept parameters to sort the timing from fastest to slowest. 