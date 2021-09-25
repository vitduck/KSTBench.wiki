## Introduction
IOzone benchmark performs N-N sequential reads and writes in which one file is created per thread. For meaning result, cache effect must be eliminated by either: 
* Choose a aggregate file size that is at least two times the client nodes' memory 
* Flush operating system's cache on client nodes before conducting the test (root privilege is required) 

Random I/O is then performed directly after the sequential reads and writes.

## Using *IOZONE* class
### Test script
A simple test_iozone.py can be implemented as following
```python
#!/usr/bin/env python3

from iozone import Iozone

iozone = Iozone(
    prefix = '../run/IOZONE') 

iozone.build()
iozone.run() 
iozone.summary()
```
* At least prefix should be set via the constructor.
* Other parameters can be overridden via the built-in command-line interface.

### Command-line interface 
```
usage: test_iozone.py -s 1G -r 1M -t 8

IOZONE Benchmark

Optional arguments:
  -h, --help                  show this help message and exit
  -v, --version               show program's version number and exit
  -s, --size                  file size/thread (default: 16m)
  -r, --record                record size (default: 64k)
  -t, --thread_per_host       number of threads/host (default: 4)
      --prefix                bin/build/output directory
```
* Default file size is 64 MB per thread 
* Default record size 1 MB which is a standard for LustreFS/BeeGFS 
* Default number of thread per client is 4

### Result 
```bash
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# Environment: python/3.9.5
# Cannot flush cache without root privileges!
# Output: ../run/IOZONE/output/20210925_22:14:57/iozone-0-64m-1m-thr_8.out
# Cannot flush cache without root privileges!
# Output: ../run/IOZONE/output/20210925_22:14:57/iozone-1-64m-1m-thr_8.out
# Cannot flush cache without root privileges!
# Output: ../run/IOZONE/output/20210925_22:14:57/iozone-2-64m-1m-thr_8.out

   Size |   Record |   Thread |   Write(MB/s) |   Read(MB/s) |   R_Write(OPS) |   R_Read(OPS)
--------+----------+----------+---------------+--------------+----------------+---------------
    64m |       1m |        8 |        3702.4 |      14479.2 |         2966.6 |        2420.6
```
Here, the read bandwidth is abnormally high due to cache effect. 

## Technical implementations
### Cache flush