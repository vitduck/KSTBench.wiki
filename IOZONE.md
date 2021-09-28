## Introduction
IOzone class is configured to performs N-N sequential reads and write benchmark. This means that each threads creats its own data file. For meaning result, cache effect must be eliminated by either: 
* Choose a aggregate file size that is at least two times the client nodes' memory 
* Flush operating system's cache on client nodes in between each test (root privilege is required)   
Random I/O is then performed on files that are previously created during the sequential reads and writes.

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
  -h, --help                  show this help message and exit
  -v, --version               show program's version number and exit
  -s, --size                  file size/thread (default: 16m)
  -r, --record                record size (default: 64k)
  -t, --thread_per_host       number of threads/host (default: 4)
      --prefix                bin/build/output directory
```
### Test output 
```bash
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# Environment: python/3.9.5
# Cannot flush cache without root privileges!
# Output: ../run/IOZONE/output/20210928_13:25:48/iozone-i0-n1-t4-s64M-r1M.out
# Cannot flush cache without root privileges!
# Output: ../run/IOZONE/output/20210928_13:25:48/iozone-i1-n1-t4-s64M-r1M.out
# Cannot flush cache without root privileges!
# Output: ../run/IOZONE/output/20210928_13:25:48/iozone-i2-n1-t4-s64M-r1M.out

   Node |   Thread |   Size |   Record |   Write(MB/s) |   Read(MB/s) |   R_Write(OPS) |   R_Read(OPS)
--------+----------+--------+----------+---------------+--------------+----------------+---------------
      1 |        4 |    64M |       1M |        2551.5 |       7300.2 |         1663.0 |        1194.9
```
Output filename, for example *iozone-0-64m-1m-thr_8.out*, is indexed by: 
* test mode (0: write, 1: read, 2: random I/O)
* number of node 
* number of thread 
* file size 
* record size    

Here, the read bandwidth is unsually high as expected due to cache effect. 

### Parameter scan script 
The following scrips demonstrate how to implement parameter scan over 
* file size
* record size 
* number of thread thread per client

```python
#!/usr/bin/env python3

from iozone import Iozone

io = Iozone(
    prefix = '../run/IOZONE')

io.build()

for size in ['16m', '64m']:
    for record in ['64k', '256K']: 
        for thread in [1, 2, 4]:
            io.size   = size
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
      1 |        1 |    16m |      64k |         328.3 |        324.6 |         2023.8 |        1097.7
      1 |        2 |    16m |      64k |         642.3 |        619.2 |         4348.4 |        1963.0
      1 |        4 |    16m |      64k |        1362.9 |       1202.8 |         9579.4 |        4552.0
      1 |        1 |    16m |     256K |         326.8 |        751.2 |         1038.9 |         633.9
      1 |        2 |    16m |     256K |         685.0 |       1382.5 |         1938.1 |        1199.2
      1 |        4 |    16m |     256K |        1256.0 |       2765.3 |         4429.6 |        2357.3
      1 |        1 |    64m |      64k |         684.3 |        326.4 |         2010.5 |        1146.2
      1 |        2 |    64m |      64k |        1273.3 |        663.8 |         4404.3 |        2501.5
      1 |        4 |    64m |      64k |        2442.0 |        665.5 |         9847.4 |        4571.0
      1 |        1 |    64m |     256K |         693.0 |        935.9 |         1028.5 |         716.6
      1 |        2 |    64m |     256K |        1472.2 |       1931.5 |         2139.2 |        1431.2
      1 |        4 |    64m |     256K |        2653.8 |       3317.1 |         4765.2 |        2695.0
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