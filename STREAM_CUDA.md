## Introduction 
BabelStream is another implementation of STREAM benchmark that targets heterogeneous platforms using OpenCL, CUDA and SYCL.
   
| BabelStream | Kernel                    | Description                      |
|-------------|---------------------------|----------------------------------|
| copy        | c[i] = a[i]               | simple memory copy               |
| mul         | b[i] = &alpha;c[i]        | simple arithmetic multiplication |
| add         | c[i] = a[i] + b[i]        | simple arithmetic addition       |
| triad       | a[i] = b[i] + &alpha;c[i] | fused multiply add               |
| dot         | c[i] = a[i] * b[i]        | dot product                      |

## Using *StreamCuda* class
### test_stream_cuda.py
A test script can be implemented as follow. 
* At least *prefix* should be set via the constructor. 
* Other parameters can be overridden via built-in command line interface.
```
#!/usr/bin/env python3

from stream_cuda import StreamCuda

stream = StreamCuda(
    prefix = '../run/STREAM/CUDA')

stream.build()
stream.run()
stream.summary()
```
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