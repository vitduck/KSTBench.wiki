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
# Output: ../run/IOZONE/output/20210928_13:22:29/iozone-i0-n1-t4-s64m-r1m.out
# Cannot flush cache without root privileges!
# Output: ../run/IOZONE/output/20210928_13:22:29/iozone-i1-n1-t4-s64m-r1m.out
# Cannot flush cache without root privileges!
# Output: ../run/IOZONE/output/20210928_13:22:29/iozone-i2-n1-t4-s64m-r1m.out

   Node |   Thread |   Size |   Record |   Write(MB/s) |   Read(MB/s) |   R_Write(OPS) |   R_Read(OPS)
--------+----------+--------+----------+---------------+--------------+----------------+---------------
      1 |        4 |    64m |       1m |        2687.6 |       7502.3 |         1501.7 |        1268.7
```
Output filename, for example *iozone-0-64m-1m-thr_8.out*, is indexed by: 
* mode (0: write, 1: read, 2: random I/O)
* file size 
* record size    
* total number of thread  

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
    prefix          = '../run/IOZONE',
    thread_per_host = 4)

io.build()

for size in ['64m', '256m']:
    for record in ['64k', '256K', '1024K']:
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
      1 |        1 |    16m |      64k |         346.6 |        328.9 |         2059.6 |        1065.5
      1 |        2 |    16m |      64k |         597.4 |        638.7 |         5181.2 |        2277.3
      1 |        4 |    16m |      64k |        1281.0 |       1224.3 |         9784.1 |        4679.1
      1 |        1 |    16m |     256K |         316.8 |        788.2 |          958.9 |         608.1
      1 |        2 |    16m |     256K |         708.3 |       1491.8 |         2045.7 |        1167.1
      1 |        4 |    16m |     256K |        1268.8 |       2734.0 |         4897.6 |        2409.5
      1 |        1 |    64m |      64k |         671.0 |        341.5 |         2141.7 |        1184.0
      1 |        2 |    64m |      64k |         971.1 |        671.5 |         4340.8 |        2249.2
      1 |        4 |    64m |      64k |        2515.7 |       1044.8 |         9950.7 |        5016.4
      1 |        1 |    64m |     256K |         758.4 |        972.7 |          999.2 |         691.9
      1 |        2 |    64m |     256K |        1122.6 |       1962.4 |         2112.8 |        1344.1
      1 |        4 |    64m |     256K |        2665.9 |       3628.1 |         4486.6 |        2855.0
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