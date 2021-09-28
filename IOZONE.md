## Introduction
IOzone is configured to performs N-N sequential read and write tests. This means that each threads creats its own data file.  

For meaning result, cache effect must be eliminated by either:
* Choose a aggregate file size that is at least two times the client nodes' memory 
* Flush operating system's cache on client nodes in between each test (root privilege is required)   

Random I/O is then performed on data files that are previously created during the sequential reads and writes.

## Using *IOZONE* class
### Test script
A simple ```test_iozone.py``` can be implemented as following
```python
#!/usr/bin/env python3

from iozone import Iozone

iozone = Iozone(
    prefix = '../run/IOZONE') 

iozone.build()
iozone.run() 
iozone.summary()
```

### Attributes 
| Attribute       | Option            | Default                  |
|-----------------|------------------ |--------------------------|
| size            | --size            | 64 MB                    |
| record          | --record          | 1 MB (For Lustre/BeeGFS) |
| thread_per_host | --thread_per_host | 4                        |
| prefix          | --prefix          | ./                       |

* Parameters can be overridden via the built-in command-line interface.

### Examples
Display help message: 
```
test_iozone.py -h 
```
Use default parameters:
``` 
test_iozone.py 
```
Use command-line interface to set parameters: 
```
test_iozone.py -s 1G -r 4M -t 8
```
* 1GB data file created per thread 
* 4MB record size 
* 8 threads per client

### Help message 
```
usage: test_iozone.py -s 1G -r 1M -t 8

IOZONE Benchmark

Optional arguments:
  -h, --help         show this help message and exit
  -v, --version      show program's version number and exit
  -s, --size         file size/thread
  -r, --record       record size
  -t, --thread       number of threads/host
      --prefix       bin/build/output directory
```

### Test output 
```bash
   Node |   Thread |   Size |   Record |   Write(MB/s) |   Read(MB/s) |   R_Write(OPS) |   R_Read(OPS)
--------+----------+--------+----------+---------------+--------------+----------------+---------------
      2 |        4 |    64M |       1M |        4401.5 |      14668.7 |         2856.3 |        2498.2
```
Note that the read bandwidth is unusually high due to cache effect. 

### Parameter scan script 
The following scrips demonstrate how to implement parameter scan over:  
* nuber of nodes
* record size 
* number of thread thread per node

```python
#!/usr/bin/env python3

from iozone import Iozone

io = Iozone(
    prefix = '../run/IOZONE',
    size   = '1G')

io.build()

for nodes in [1, 2]:
    for record in ['64k', '256K']:
        for thread in [1, 2, 4]:
            io.nodes  = nodes
            io.record = record
            io.thread = thread

            io.run()

io.summary()
```

### Scan output
```
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# Environment: python/3.9.5
...
  Node |   Thread |   Size |   Record |   Write(MB/s) |   Read(MB/s) |   R_Write(OPS) |   R_Read(OPS)
--------+----------+--------+----------+---------------+--------------+----------------+---------------
      1 |        1 |     1G |      64k |        1710.0 |       6817.2 |         4240.8 |        2363.1
      1 |        2 |     1G |      64k |        3011.7 |      12714.2 |         9259.5 |        4656.6
      1 |        4 |     1G |      64k |        5337.4 |      11788.7 |        19827.3 |        8791.9
      1 |        1 |     1G |     256K |        1891.1 |       6334.4 |         2315.1 |        1384.2
      1 |        2 |     1G |     256K |        3068.8 |       9862.6 |         4899.3 |        2672.9
      1 |        4 |     1G |     256K |        5632.7 |      10749.1 |        10560.8 |        5287.9
      2 |        1 |     1G |      64k |        1841.4 |       7364.5 |         4197.0 |        2322.6
      2 |        2 |     1G |      64k |        2957.9 |      12211.8 |         9486.2 |        4640.6
      2 |        4 |     1G |      64k |        5339.7 |      13427.0 |        19709.2 |        8799.4
      2 |        1 |     1G |     256K |        1866.9 |       4907.2 |         2191.4 |        1365.6
      2 |        2 |     1G |     256K |        3064.4 |      10499.6 |         4943.9 |        2696.2
      2 |        4 |     1G |     256K |        5006.0 |      11312.5 |        10628.9 |        5314.3
```

## Detail implementations
### Cache flush
The following commands are used to flush cache on clients if the script is run with root previleges
```
sync
echo 1 > /proc/sys/vm/drop_caches
```
### IOzone tests
Write test
```
iozone -i 0 -s 64M -r 1M -+m hostfile -t 8 -c -e -w -+n 
```
Read test 
```
iozone -i 1 -s 64M -r 1M -+m hostfile -t 8 -c -e -w -+n 
```
Random IO test 
```
iozone -i 2 -I -O -s 64M -r 1M -+m hostfile -t 8 -c -e -w -+n 
```
### IOzone options
| Option | Remarks                                    |
|--------|--------------------------------------------|
| -i     | test mode (0: write, 1: read, 2: random IO |
| -s     | file size per thread                       |
| -r     | record size                                |
| -+m    | hostfile                                   |
| -t     | total number of threads                    |
| -c     | include close in timing calculation        |
| -e     | include flush in timing calculation        |
| -w     | keep temporary files for read test         |
| -+n    | skip re-test phase                         |
| -I     | use direct IO                              |
| -O     | return result in OPS                       |

### Format of hostfile 
```
gpu41 /scratch/optpar01/demo/run/IOZONE/output/20210925_23:05:42 /scratch/optpar01/demo/run/IOZONE/bin/iozone
gpu41 /scratch/optpar01/demo/run/IOZONE/output/20210925_23:05:42 /scratch/optpar01/demo/run/IOZONE/bin/iozone
gpu41 /scratch/optpar01/demo/run/IOZONE/output/20210925_23:05:42 /scratch/optpar01/demo/run/IOZONE/bin/iozone
gpu41 /scratch/optpar01/demo/run/IOZONE/output/20210925_23:05:42 /scratch/optpar01/demo/run/IOZONE/bin/iozone
gpu42 /scratch/optpar01/demo/run/IOZONE/output/20210925_23:05:42 /scratch/optpar01/demo/run/IOZONE/bin/iozone
gpu42 /scratch/optpar01/demo/run/IOZONE/output/20210925_23:05:42 /scratch/optpar01/demo/run/IOZONE/bin/iozone
gpu42 /scratch/optpar01/demo/run/IOZONE/output/20210925_23:05:42 /scratch/optpar01/demo/run/IOZONE/bin/iozone
gpu42 /scratch/optpar01/demo/run/IOZONE/output/20210925_23:05:42 /scratch/optpar01/demo/run/IOZONE/bin/iozone
```
Each line of the hostfile corresponds to one thread and has the following format: 
* Hostname of the client 
* Absolute path where files are written and read during the tests 
* Absolute path of iozone binary 

In the above example, we are using 4 threads per host, i.e 8 threads in total.