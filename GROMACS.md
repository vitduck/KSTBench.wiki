## Introduction
GROMACS (2020.2) is built from source with the following configure options: 

```shell
cmake ..                    \
    -DGMX_OPENMP=ON         \
    -DGMX_MPI=ON            \
    -DGMX_GPU=ON            \
    -DGMX_SIMD=AVX2_256     \
    -DGMX_DOUBLE=OFF        \
    -DGMX_FFT_LIBRARY=fftw3 \
    -DGMX_BUILD_OWN_FFTW=ON
```
## Using GROMACS class 
### Test script 
A simple ```test_qe.py``` can be implemented as following
```python
#!/usr/bin/env python3

from gromacs import Gromacs

gmx = Gromacs(
    prefix = '../run/GROMACS', 
    input  = '../input/GROMACS/stmv.tpr', 
    nsteps = 4000) 

gmx.build()
gmx.run()
gmx.summary()
```

### Attributes

| Attribute | Option     | Default                      |
|-----------|------------|------------------------------|
| input     | --input    | 'stmv.in'                    |
| nsteps    | --nsteps   | 10000                        |
| tune_pme  | --tune_pme | False                        |
| nodes     | --nodes    | ```$SLURM_NNODES```          |
| ngpus     | --ngpus    | ```nvidia-smi -L \| wc -l``` |
| ntasks    | --ntasks   | ngpus                        |
| omp       | --omp      | 4                            |
| sif       | --sif      | Undef                        |
| prefix    | --prefix   | ./                           |

* Parameters can be overridden via the built-in command-line interface.

### Examples 
Load required modules (source build) 
```
module load gcc/8.3.0 cuda/10.1 cudampi/openmpi-3.1.5
```
Load required modules (NGC) 
```
module load gcc/8.3.0 cuda/10.1 cudampi/openmpi-3.1.5 singularity/3.6.4
```
Display help message:
```
test_groamacs.py -h 
``` 
Use default parameters: 
```
test_gromacs.py 
```
Use command-line line to set parameters: 
```
test_gromacs.py --nodes 2 --ngpus 2 --ntasks 8 --omp 4 --tune_pme 
```
* 2 nodes 
* 2 GPUs per node 
* 8 MPI  tasks per node 
* 4 OpenMP threads 
* Enable PME tuning 

Use GROMACS singularity image from NGC:
```
test_gromacs.py --sif ../images/GROMACS/gromacs-2020_2.sif*
```
### Help message 
```
usage: test_gromacs.py -i stmv.tpr --sif gromacs-2020_2.sif

GROMACS Benchmark

Optional arguments:
  -h, --help           show this help message and exit
  -v, --version        show program's version number and exit
  -i, --input          input file
      --nsteps         number of md steps
      --tune_pme       optimize pme grids and shift workload to GPU
      --nodes          number of node
      --ngpus          number of gpus per node
      --ntasks         number of mpi tasks per node
      --omp            number of openmp thread
      --sif            singulariy image
      --prefix         bin/build/output directory
```

### Test output (source build) 

### Test output (NGC) 

### Scan script 
The following scrips demonstrate how to perform parameter scan over: 
* number of nodes 
* number of GPUs
* number of MPI tasks 
* number of OpenMP threads 

```python
#!/usr/bin/env python3

from gromacs import Gromacs

gmx = Gromacs(
    prefix = '../run/GROMACS', 
    input  = '../input/GROMACS/stmv.tpr', 
    nsteps = 4000) 

gmx.build()

for nodes in [1, 2]: 
    for ngpus in [1, 2]:
        for ntasks in [8, 16, 32, 40]:
            omp = 1 
            while omp <= int(40/ntasks): 
                gmx.nodes  = nodes
                gmx.ngpus  = ngpus
                gmx.ntasks = ntasks
                gmx.omp    = omp 
            
                gmx.run()

                omp *= 2 

gmx.summary()
```
* We make sure that combination of MPI tasks and OpenMP thread does not exeed host's physical cores