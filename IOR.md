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
```
test_ior.py -b 64m -t 4m -s 16 --nodes 2 --ntasks 16
```
## Result

## Parameter scan script 
The following scrips demonstrate how to implement parameter scan 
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

## Detail implementations
### IOR tests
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
