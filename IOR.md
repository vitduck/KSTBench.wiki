## Introduction

## Using *IOR* class
### Test script
A simple *test_ior.py* can be implemented as following
```python
#!/usr/bin/env python3

from ior import Ior

ior = Ior(
    prefix = '../run/IOR')

ior.build()
ior.run() 
ior.summary()
```
### Attributes 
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

### Help message 
```
usage: test_ior.py -b 16m -t 1m -s 16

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


### Examples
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
test_ior.py -b 64m -t 4m -s 16 --nodes 2 --ntasks 16
```
* 64MB block size 
* 4MB transfer size 
* 16 segment per file
* 2 nodes 
* 16 MPI tasks per client

## Test output
```bash
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# Environment: python/3.9.5 gcc/8.3.0 mpi/openmpi-3.1.5
# Cannot flush cache without root privileges!
# Output: ../run/IOR/output/20210926_16:16:26/ior-n2-p8-t1m-b16m-s16.out

   Node |   Ntask |   Transfer |   Block |   Segment |   Size |   Write(MB/s) |   Read(MB/s) |   Write(Ops) |   Read(Ops)
--------+---------+------------+---------+-----------+--------+---------------+--------------+--------------+-------------
      2 |       8 |         1M |     16M |        16 |     4G |        5130.1 |       3795.1 |       5130.1 |      3795.1
```
The output file name, for example *ior-n2-p8-t1M-b16M-s16* is indexed by: 
* number of node 
* number of MPI tasks per node 
* transfer size 
* blocksize 
* segment count per file

## Parameter scan script 
The following scrips demonstrate how to implement parameter scan over: 
* number of nodes 
* number of client per node 
* block size 
```python
#!/usr/bin/env python3

from ior import Ior

ior = Ior(
    prefix = '../run/IOR' )

ior.build()

for nodes in [1, 2]: 
    for ntasks in [1, 2, 4, 8]: 
        for block in ['4m', '16m', '64m', '256m']:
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
      1 |       1 |         1m |     16m |        16 |   256m |         597.7 |       4899.4 |        597.7 |      4899.4
      1 |       1 |         1m |     64m |        16 |     1g |         844.0 |       5356.0 |        844.0 |      5356.0
      1 |       1 |         1m |    256m |        16 |     4g |         997.7 |       5591.8 |        997.7 |      5591.8
      1 |       2 |         1m |     16m |        16 |   512m |        1225.9 |       9268.8 |       1225.9 |      9268.8
      1 |       2 |         1m |     64m |        16 |     2g |        1330.9 |      10083.9 |       1330.9 |     10083.9
      1 |       2 |         1m |    256m |        16 |     8g |        1722.8 |      10449.4 |       1722.8 |     10449.4
      1 |       4 |         1m |     16m |        16 |     1g |        1659.5 |      18029.4 |       1659.5 |     18029.4
      1 |       4 |         1m |     64m |        16 |     4g |        2350.2 |      18199.4 |       2350.2 |     18199.4
      1 |       4 |         1m |    256m |        16 |    16g |        3388.7 |      20224.3 |       3388.7 |     20224.3
      1 |       8 |         1m |     16m |        16 |     2g |        4529.3 |      32979.3 |       4529.3 |     32979.3
      1 |       8 |         1m |     64m |        16 |     8g |        5085.0 |      31859.1 |       5085.0 |     31859.1
      1 |       8 |         1m |    256m |        16 |    32g |        5626.2 |      37670.9 |       5626.2 |     37670.9
      2 |       1 |         1m |     16m |        16 |   512m |        1399.3 |        197.3 |       1399.3 |       197.3
      2 |       1 |         1m |     64m |        16 |     2g |        1734.2 |        744.8 |       1734.2 |       744.8
      2 |       1 |         1m |    256m |        16 |     8g |        2313.7 |        772.9 |       2313.7 |       772.9
      2 |       2 |         1m |     16m |        16 |     1g |        2793.3 |       1090.0 |       2793.3 |      1090.0
      2 |       2 |         1m |     64m |        16 |     4g |        3363.3 |       1313.4 |       3363.3 |      1313.4
      2 |       2 |         1m |    256m |        16 |    16g |        4204.4 |       1289.1 |       4204.4 |      1289.1
      2 |       4 |         1m |     16m |        16 |     2g |        4123.2 |       2395.9 |       4123.2 |      2395.9
      2 |       4 |         1m |     64m |        16 |     8g |        6510.5 |       2168.5 |       6510.5 |      2168.5
      2 |       4 |         1m |    256m |        16 |    32g |        7674.6 |       2319.1 |       7674.6 |      2319.1
      2 |       8 |         1m |     16m |        16 |     4g |        5167.3 |       3203.3 |       5167.3 |      3203.3
      2 |       8 |         1m |     64m |        16 |    16g |        9985.9 |       3942.5 |       9985.9 |      3942.5
      2 |       8 |         1m |    256m |        16 |    64g |       10680.5 |       3947.4 |      10680.5 |      3947.4
```
For single node test, the reading bandwidth is unusually high due to cache effect. 

## Detail implementations
### IOR command
IOR is configured to run with the following options:
``` 
mpirun ior -t 1m -b 16m -s 16 -w -r -k -z -e -F -C 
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