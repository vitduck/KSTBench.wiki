## Introduction 
[BabelStream](https://uob-hpc.github.io/BabelStream/) is implementation of STREAM benchmark for heterogeneous platforms.

| BabelStream | Kernel                    | Description                      |
|-------------|---------------------------|----------------------------------|
| copy        | c[i] = a[i]               | simple memory copy               |
| mul         | b[i] = &alpha;c[i]        | simple arithmetic multiplication |
| add         | c[i] = a[i] + b[i]        | simple arithmetic addition       |
| triad       | a[i] = b[i] + &alpha;c[i] | fused multiply add               |
| dot         | c[i] = a[i] * b[i]        | dot product                      |

## Using *StreamCuda* class
### Test script
A simple ```test_stream_cuda.py``` can be implemented as following
```python
#!/usr/bin/env python3

from stream_cuda import StreamCuda

stream = StreamCuda(
    prefix = '../run/STREAM/CUDA')

stream.build()
stream.run()
stream.summary()
```
### Parameterized constructor

| Attribute | Option     | Default        |
|-----------|------------|:---------------|
| arch      | --arch     | sm_70          |
| mem       | --mem      | DEFAULT        |
| size      | --size     | 2**25          |
| ntimes    | --ntimes   | 100            |
| prefix    | --prefix   | ./             |

* Parameters can be overridden via built-in command line interface.
* ```size``` should be in power of 2, for example 2**25
* Supported ```mem``` values *DEFAULT*, *MANAGED*, and *PAGEFAULT*

### Prequisites
Load required modules: 
```
module load python/3.9.5 cuda/10.1
```

### Usage
Display help message: 
```
test_stream_cuda.py -h
```
Use default parameters:
``` 
test_stream_cuda.py 
```
Use command-line interface to set parameters:
```
test_stream_cuda.py -a sm_35 -n 200
```
* Build for Tesla K40 (sm_35)
* Run each kernel 200 times intead of 100 times (default)

### Help message
```
usage: test_stream_cuda.py -a sm_70

STREAM_CUDA Benchmark

Optional arguments:
  -h, --help          show this help message and exit
  -v, --version       show program's version number and exit
  -a, --arch          targeting architecture
  -m, --mem           memory mode
  -s, --size          size of matrix
  -n, --ntimes        run each kernel n times
      --prefix        bin/build/output directory
```

### Test output (Tesla V100)
```bash
# CPU:     Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz
# Cores:   40
# Threads: 1
# NUMA 0:  0-19
# NUMA 1:  20-39
# AVXs:    AVX2, AVX512F, AVX512DQ, AVX512CD, AVX512BW, AVX512VL, AVX512_VNNI

# GPU 0: Tesla V100-PCIE-32GB
# GPU 1: Tesla V100-PCIE-32GB

# Environment: cuda/10.1 python/3.9.5
# Building stream_cuda
# Output: ../run/STREAM/CUDA/output/20210925_14:44:32/stream-cuda.out

   Copy(GB/s) |   Mul(GB/s) |   Add(GB/s) |   Triad(GB/s) |   Dot(GB/s)
--------------+-------------+-------------+---------------+-------------
        793.6 |       790.8 |       817.6 |         818.4 |       846.7
```