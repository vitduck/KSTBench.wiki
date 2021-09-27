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
* 1GB data file created per thread 
* 4MB record size 
* 8 threads per client
```
test_iozone.py -s 1G -r 4M -t 8
```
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
Output filename, for example *iozone-0-64m-1m-thr_8.out*, is indexed as following: 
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

### Result 
```
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# Environment: python/3.9.5
...

   Size |   Record |   Thread |   Write(MB/s) |   Read(MB/s) |   R_Write(OPS) |   R_Read(OPS)
--------+----------+----------+---------------+--------------+----------------+---------------
    64m |      64k |        1 |         324.8 |        352.6 |         2151.0 |        1145.9
    64m |      64k |        2 |        1283.1 |        645.3 |         4498.1 |        2385.4
    64m |      64k |        4 |        2076.1 |        785.3 |        10233.4 |        5105.2
    64m |     256K |        1 |         183.7 |       1046.1 |         1021.1 |         700.5
    64m |     256K |        2 |        1388.8 |       1856.2 |         2461.2 |        1521.5
    64m |     256K |        4 |        1197.6 |       2872.8 |         4979.3 |        3098.7
    64m |    1024K |        1 |         697.1 |       1912.1 |          442.4 |         306.8
    64m |    1024K |        2 |        1424.3 |       3462.0 |          788.0 |         639.5
    64m |    1024K |        4 |        2138.8 |       6625.2 |         1438.9 |        1249.0
   256m |      64k |        1 |         624.4 |       3382.2 |         2166.7 |        1167.0
   256m |      64k |        2 |        1686.4 |       6542.1 |         5059.4 |        2588.7
   256m |      64k |        4 |        2975.3 |      13515.8 |        10827.9 |        5185.8
   256m |     256K |        1 |         795.8 |       4312.3 |         1131.3 |         755.7
   256m |     256K |        2 |        1933.3 |       8316.4 |         2778.3 |        1522.8
   256m |     256K |        4 |        1832.7 |      16083.4 |         5028.8 |        3370.9
   256m |    1024K |        1 |         686.2 |       4391.5 |          444.2 |         329.3
   256m |    1024K |        2 |        1975.5 |       8363.5 |          879.0 |         682.3
   256m |    1024K |        4 |        2439.1 |      16268.7 |         1501.8 |        1346.6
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

In the above example, we are using 4 threads per host, *i.e* 8 threads in total.