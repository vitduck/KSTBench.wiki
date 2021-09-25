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
