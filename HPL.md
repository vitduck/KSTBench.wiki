## Introduction
HPL is a standard HPC benchmark that aims to find solution of dense linear system in double precision floating points (FP64).  
HPL-AI is mixed-precision implementation of HPL, reflecting an growing interest in evaluation of ML/AI workload on HPC systems.  
The CUDA ports of HPL/HPL-AI are optimized by NVIDIA and bundled within [HPC-Benchmarks](https://ngc.nvidia.com/catalog/containers/nvidia:hpc-benchmarks) 
```
singularity pull --docker-login hpc-benchmarks:21.4-hpl.sif docker://nvcr.io/nvidia/hpc-benchmarks:21.4-hpl
```
* Caveats 
  * Ampere (sm80) GPUs. Optimization for other GPUs are not guaranteed  
  * CUDA driver version >= 450.36

## Input file 
```
HPL input
KISTI
HPL.out              output file name
file                 device out (6=stdout,7=stderr,file)
1                    number of problem size (N)
120000               Ns
1                    number of Nbs
256                  NBs
0                    PMAP process mapping (0=Row-,1=Column-major)
2                    number of process grids (P x Q)
1 2                  Ps
4 2                  Qs
16.0                 threshold
1                    number of panel fact
1                    PFACTs (0=left, 1=Crout, 2=Right) 
1                    of recursive stopping criterium
4                    NBMINs (>=1)
1                    number of recursive stopping criterium
4                    NDIVs
1                    number of recursive panel fact
1                    RFACTs (0=left, 1=Crout, 2=Right) 
1                    number of broadcast
0                    BCASTs (0=1rg,1=1rM,2=2rg,3=2rM,4=Lng,5=LnM)
1                    number of lookahead depth
1                    DEPTHs (>=0)
2                    SWAP (0=bin-exch,1=long,2=mix)
60                   swapping threshold 
1                    L1 in (0=transposed,1=no-transposed) form
0                    U  in (0=transposed,1=no-transposed) form
1                    qquilibration (0=no,1=yes)
8                    memory alignment in double (> 0)
```
The above input file is automatically generated for 4 Tesla V100s:
* Matrix size of 120000 corresponds to 90% total GPU memory 
* Block size of 256 is a good starting point 
* There are two possible choices for MPI grids, i.e. (1x4) and (2x2). In general isotropic grid offers better performance 
* For very large number of GPUS, tunnig BCAST may be beneficial

## Using HPL class
### Test script 
A simple ```test_hpl.py``` can be implemented as following
```python
#!/usr/bin/env python3 

from hpl import Hpl

hpl = Hpl(
    prefix = '../run/HPL',
    sif    = '../images/hpc-benchmarks_20.10-hpl.sif')

hpl.run() 
hpl.summary() 
#hpl.summary(sort=1, order='>')
```

### Parameterized constructor
| Attribute | Option      | Default                      |
|-----------|-------------|------------------------------|
| size      | --size      | 90% of total GPU memory      |
| blocksize | --blocksize | 256                          |
| pmap      | --pmap      | 0                            |
| theshold  | --threshold | 16.0                         |
| pfact     | --pfact     | 1                            |
| nbmin     | --nbmin     | 4                            |
| ndiv      | --ndiv      | 4                            |
| rfact     | --rfact     | 1                            |
| broadcast | --broadcast | 0                            |
| ai        | --ai        | False                        |
| nodes     | --nodes     | ```$SLURM_NNODES```          |
| ngpus     | --ngpus     | ```nvidia-smi -L \| wc -l``` |
| ntasks    | --ntasks    | ngpus                        |
| omp       | --omp       | 4                            |
| sif       | --sif       | hpc-benchmarks_20.10-hpl.sif |
| prefix    | --prefix    | ./                           |

* Parameters can be overridden via the built-in command-line interface.

### Prerequisites
Load required modules: 
```
module load python/3.9.5 gcc/8.3.0 cuda/10.1 cudampi/openmpi-test_2 singularity/3.6.4
```

### Usage
Display help mesage: 
```
test_hpl.py -h
```
Use default parameters: 
```
test_hpl.py 
```
Use command-line interface to set parameters:
```
test_hpl.py -s 40000 60000 80000 -b 64 128 256 --nodes 2 --ngpus 2 --omp 4
```
* 3 matrix sizes of 40000, 60000 and 80000
* 3 block sizes of 64, 128 and 256
* 2 nodes 
* 2 GPUs per node 
* 4 OpenMP threads  

Use HPL-AI:
```
test_hpl.py --ai 
```
### Help message 
```
usage: test_hpl.py -s 40000 -b 256 --omp 4 --sif hpc-benchmarks_20.10-hpl.sif

HPL Benchmark

optional arugments:
  -h, --help             show this help message and exit
  -v, --version          show program's version number and exit
  -s, --size             list of problem size
  -b, --blocksize        list of block size
      --pmap             MPI processes mapping
      --threshold        Validation threshold
      --pfact            list of PFACT variants
      --nbmin            list of NBMIN
      --ndiv             list of NDIV
      --rfact            list of RFACT variants
      --broadcast        MPI broadcasting algorithms
      --ai               using hpl-ai
      --nodes            number of nodes
      --ngpus            number of gpus per node
      --omp              number of omp threads
      --sif              path of singularity images
      --prefix           output directory
```
### Test output (HPL)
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
# Output: ../run/HPL/output/20210928_19:32:33/HPL-n2-g2-t4.out

   Node |   Ngpu |   Thread |      T/V |      N |   NB |   P |   Q |   Status |   Time(s) |   Perf(Tflops)
--------+--------+----------+----------+--------+------+-----+-----+----------+-----------+----------------
      2 |      2 |        4 | WR00C4C4 | 120000 |  256 |   1 |   4 |   PASSED |      62.2 |           18.5
      2 |      2 |        4 | WR00C4C4 | 120000 |  256 |   2 |   2 |   PASSED |      50.3 |           22.9
```

### Test output (HPL-AI)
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
# Output: ../run/HPL/output/20210928_19:41:06/HPL-n2-g2-t4.out

   Node |   Ngpu |   Thread |      T/V |      N |   NB |   P |   Q |   Status |   Time(s) |   Perf(Tflops) |   Perf_IRS(Tflops)
--------+--------+----------+----------+--------+------+-----+-----+----------+-----------+----------------+--------------------
      2 |      2 |        4 | WR00C4C4 | 120000 |  256 |   1 |   4 |   FAILED |      19.3 |           59.6 |               39.3
      2 |      2 |        4 | WR00C4C4 | 120000 |  256 |   2 |   2 |   PASSED |      12.9 |           89.5 |               71.5

Perf:     half-precision performance
Perf_IRS: mixed-precision performance (Iteractive Residual Solver)
```
Note that the (1x4) grid does not converged (FAILED)

### Scan script 
The following scrips demonstrate how to perform parameter scan over: 
* Number of nodes 
* Number of OpenMP threads
* Block size of 64, 128 and 256 via constructor

The ```matrix_size()``` method automatically sets matrix size to 90% of total GPU memory. 
* For 2 x V100: size =  800000 
* For 4 x V100: size = 1200000

```python
#!/usr/bin/env python3

from hpl import Hpl

hpl = Hpl(
    prefix    = '../run/HPL',
    sif       = '../images/hpc-benchmarks_20.10-hpl.sif',
    blocksize = [64, 128, 256])

for nodes in [1, 2]:
    for omp in [1, 2, 4]:
        hpl.nodes = nodes
        hpl.omp   = omp
        
        hpl.matrix_size()   
        hpl.run()

hpl.summary()
```
### Scan output 
```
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

   Node |   Ngpu |   Thread |      T/V |      N |   NB |   P |   Q |   Status |   Time(s) |   Perf(Tflops)
--------+--------+----------+----------+--------+------+-----+-----+----------+-----------+----------------
      1 |      2 |        1 | WR00C4C4 |  80000 |   64 |   1 |   2 |   PASSED |      40.6 |            8.4
      1 |      2 |        1 | WR00C4C4 |  80000 |  128 |   1 |   2 |   PASSED |      39.6 |            8.6
      1 |      2 |        1 | WR00C4C4 |  80000 |  256 |   1 |   2 |   PASSED |      46.8 |            7.3
      1 |      2 |        2 | WR00C4C4 |  80000 |   64 |   1 |   2 |   PASSED |      38.0 |            9.0
      1 |      2 |        2 | WR00C4C4 |  80000 |  128 |   1 |   2 |   PASSED |      34.4 |            9.9
      1 |      2 |        2 | WR00C4C4 |  80000 |  256 |   1 |   2 |   PASSED |      35.8 |            9.5
      1 |      2 |        4 | WR00C4C4 |  80000 |   64 |   1 |   2 |   PASSED |      37.1 |            9.2
      1 |      2 |        4 | WR00C4C4 |  80000 |  128 |   1 |   2 |   PASSED |      32.7 |           10.4
      1 |      2 |        4 | WR00C4C4 |  80000 |  256 |   1 |   2 |   PASSED |      32.5 |           10.5
      2 |      2 |        1 | WR00C4C4 | 120000 |   64 |   1 |   4 |   PASSED |      76.8 |           15.0
      2 |      2 |        1 | WR00C4C4 | 120000 |  128 |   1 |   4 |   PASSED |      80.3 |           14.3
      2 |      2 |        1 | WR00C4C4 | 120000 |  256 |   1 |   4 |   PASSED |      99.3 |           11.6
      2 |      2 |        1 | WR00C4C4 | 120000 |   64 |   2 |   2 |   PASSED |      63.6 |           18.1
      2 |      2 |        1 | WR00C4C4 | 120000 |  128 |   2 |   2 |   PASSED |      54.8 |           21.0
      2 |      2 |        1 | WR00C4C4 | 120000 |  256 |   2 |   2 |   PASSED |      62.1 |           18.5
      2 |      2 |        2 | WR00C4C4 | 120000 |   64 |   1 |   4 |   PASSED |      69.2 |           16.6
      2 |      2 |        2 | WR00C4C4 | 120000 |  128 |   1 |   4 |   PASSED |      64.7 |           17.8
      2 |      2 |        2 | WR00C4C4 | 120000 |  256 |   1 |   4 |   PASSED |      72.4 |           15.9
      2 |      2 |        2 | WR00C4C4 | 120000 |   64 |   2 |   2 |   PASSED |      62.4 |           18.4
      2 |      2 |        2 | WR00C4C4 | 120000 |  128 |   2 |   2 |   PASSED |      52.2 |           22.1
      2 |      2 |        2 | WR00C4C4 | 120000 |  256 |   2 |   2 |   PASSED |      51.9 |           22.2
      2 |      2 |        4 | WR00C4C4 | 120000 |   64 |   1 |   4 |   PASSED |      66.8 |           17.2
      2 |      2 |        4 | WR00C4C4 | 120000 |  128 |   1 |   4 |   PASSED |      60.1 |           19.1
      2 |      2 |        4 | WR00C4C4 | 120000 |  256 |   1 |   4 |   PASSED |      61.9 |           18.6
      2 |      2 |        4 | WR00C4C4 | 120000 |   64 |   2 |   2 |   PASSED |      62.1 |           18.5
      2 |      2 |        4 | WR00C4C4 | 120000 |  128 |   2 |   2 |   PASSED |      51.6 |           22.3
      2 |      2 |        4 | WR00C4C4 | 120000 |  256 |   2 |   2 |   PASSED |      50.2 |           22.9
```
For (2x2) grid, the performance is 22.9 TFlops which translates to 82% efficiency of Tesla V100.