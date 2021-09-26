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
### Command-line interface 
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
* Default transfer size is 1M 
* Default block size is 16M 
* Default segment is 16 
* Default number of mpi task per node is 8

### Examples
Display help message 
```
test_ior.py -h
```
Use default parameters
```
test_ior.py
```
Use command-line interface to set parameters