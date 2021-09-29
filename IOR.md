## Introduction
[IOR](https://github.com/hpc/ior) is configured to perform N-to-N read and write test on a parallel storage system.  
The script use the POSIX I/O backends and use OpenMPI 3 for synchrononization.

## Using *IOR* class
### Test script
A simple ```test_ior.py``` can be implemented as following
```python
#!/usr/bin/env python3

from ior import Ior

ior = Ior(
    prefix = '../run/IOR')

ior.build()
ior.run() 
ior.summary()
```
### Parameterized constructor

| Attribute | Option     | Default             |
|-----------|------------|---------------------|
| transfer  | --transfer | 1M                  |
| block     | --block    | 16M                 |
| segment   | --segment  | 16                  |
| ltrsize   | --ltrsize  | 0                   |
| ltrcount  | --ltrcount | 0                   |
| nodes     | --nodes    | ```$SLURM_NNODES``` |
| ntasks    | --ntasks   | 8                   |
| prefix    | --prefix   | ./                  |

* Parameters can be overridden via the built-in command-line interface.

<p align="center">
  <img src="https://i.postimg.cc/sfLYSL1m/tutorial-ior-io-pattern.png">
</p>

### Prerequisites
Load required modules: 
```
module load gcc/8.3.0 mpi/openmpi-3.1.5 
```

### Usage
Display help message: 
```
test_ior.py -h
```
Use default parameters:
```
test_ior.py
```
Use command-line interface to set parameters: 
```
test_ior.py -b 64M -t 4M -s 16 --nodes 2 --ntasks 16
```
* 64MB block size 
* 4MB transfer size 
* 16 segment per file
* 2 nodes 
* 16 MPI tasks per client

### Help message 
```
usage: test_ior.py -b 16M -t 1M -s 16

IOR Benchmark

Optional arguments:
  -h, --help           show this help message and exit
  -v, --version        show program's version number and exit
  -t, --transfer       transfer size
  -b, --block          block size
  -s, --segment        segment count
      --ltrsize        lustre stripe size
      --ltrcount       lustre stripe count
      --nodes          number of nodes
      --ntasks         number of mpi tasks per node
      --prefix         bin/build/output directory
```
### Test output
```bash
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# Environment: python/3.9.5 gcc/8.3.0 mpi/openmpi-3.1.5
# Cannot flush cache without root privileges!
# Output: ../run/IOR/output/20210926_16:16:26/ior-n2-p8-t1M-b16M-s16.out

   Node |   Ntask |   Transfer |   Block |   Segment |   Size |   Write(MB/s) |   Read(MB/s) |   Write(Ops) |   Read(Ops)
--------+---------+------------+---------+-----------+--------+---------------+--------------+--------------+-------------
      2 |       8 |         1M |     16M |        16 |     4G |        5130.1 |       3795.1 |       5130.1 |      3795.1
```

### Parameter scan script 
The following scrips demonstrate how to implement parameter scan over: 
* number of nodes 
* number of MPI tasks per node 
* block size 
```python
#!/usr/bin/env python3

from ior import Ior

ior = Ior(
    prefix = '../run/IOR' )

ior.build()

for nodes in [1, 2]: 
    for ntasks in [1, 2, 4]: 
        for block in ['16m', '64m']:
            ior.nodes  = nodes 
            ior.ntasks = ntasks
            ior.block  = block

            ior.run() 

ior.summary()
```
### Result
```bash 
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# Environment: python/3.9.5 gcc/8.3.0 mpi/openmpi-3.1.5
...
   Node |   Ntask |   Transfer |   Block |   Segment |   Size |   Write(MB/s) |   Read(MB/s) |   Write(Ops) |   Read(Ops)
--------+---------+------------+---------+-----------+--------+---------------+--------------+--------------+-------------
      1 |       1 |         1M |     16M |        16 |   256M |         597.7 |       4899.4 |        597.7 |      4899.4
      1 |       1 |         1M |     64M |        16 |     1G |         844.0 |       5356.0 |        844.0 |      5356.0
      1 |       2 |         1M |     16M |        16 |   512M |        1225.9 |       9268.8 |       1225.9 |      9268.8
      1 |       2 |         1M |     64M |        16 |     2G |        1330.9 |      10083.9 |       1330.9 |     10083.9
      1 |       4 |         1M |     16M |        16 |     1G |        1659.5 |      18029.4 |       1659.5 |     18029.4
      1 |       4 |         1M |     64M |        16 |     4G |        2350.2 |      18199.4 |       2350.2 |     18199.4
      2 |       1 |         1M |     16M |        16 |   512M |        1399.3 |        197.3 |       1399.3 |       197.3
      2 |       1 |         1M |     64M |        16 |     2G |        1734.2 |        744.8 |       1734.2 |       744.8
      2 |       2 |         1M |     16M |        16 |     1G |        2793.3 |       1090.0 |       2793.3 |      1090.0
      2 |       2 |         1M |     64M |        16 |     4G |        3363.3 |       1313.4 |       3363.3 |      1313.4
      2 |       4 |         1M |     16M |        16 |     2G |        4123.2 |       2395.9 |       4123.2 |      2395.9
      2 |       4 |         1M |     64M |        16 |     8G |        6510.5 |       2168.5 |       6510.5 |      2168.5
```
For single node test, the reading bandwidth is unusually high due to cache effect. 

## Detail implementations
### IOR command
IOR is configured to run with the following options:
``` 
mpirun ior -t 1M -b 16M -s 16 -w -r -k -z -e -F -C 
```
### IOR options 
| Option | Remarks                  |
|--------|--------------------------|
| -t     | Transfer size            |
| -b     | Block size               |
| -s     | Segment count            |
| -w     | Write test               |
| -r     | Read test                |
| -k     | Do not remove file       |
| -z     | Random access to file    |
| -e     | fsync() upon write close |
| -F     | One file per process     |
| -C     | Task reordering          |

### Cache effect 
There are two ways to minimize cache effect in IOR
* Increase the number segment until the aggregate file size is no longer fits in client's memory 
* Force MPI processes of client to only read the file that its doesn't write via task reordering (*-C* option). 
This requires at least 2 nodes to work.

<p align="center">
  <img src="https://i.postimg.cc/43hkfqK0/tutorial-ior-reorder-Tasks.png">
</p>