## Introduction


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
* number of omp_num_thread
```python
#!/usr/bin/env python3

from qe import Qe

qe = Qe(
    prefix = '../run/QE',
    input  = '../input/QE/Si_512.in')

qe.build()

for nodes in [1, 2]:
    for ngpus in [2]:
        for ntasks in [1, 2, 4, 8]:
            if ntasks < ngpus:
                continue
            for omp in [1, 2, 4]:
                qe.ngpus  = ngpus
                qe.ntasks = ntasks
                qe.omp    = omp

                qe.run()

#  qe.summary()
qe.summary(sort=1, order='<')
```