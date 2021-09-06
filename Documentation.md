## STREAM_OMP
```
usage: test_stream_omp.py -t 24 -a spread

STREAM_OMP Benchmark

Optional arguments:
  -h, --help           show this help message and exit
  -v, --version        show program's version number and exit
  -s, --size           size of matrix
  -n, --ntimes         run each kernel n times
  -t, --thread         number of OMP threads
  -a, --affinity       thread affinit (close|spread)
      --prefix         bin/build/output directory
```
## STREAM_CUDA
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
## IOZONE
```
usage: test_iozone.py -s 1G -r 1024K -t 8

IOZONE Benchmark

Optional arguments:
  -h, --help                  show this help message and exit
  -v, --version               show program's version number and exit
  -s, --size                  file size/thread (default: 16m)
  -r, --record                record size (default: 64k)
  -t, --thread_per_host       number of threads/host (default: 4)
      --prefix                bin/build/output directory
```
## IOR 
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
## QE 
```
usage: test_qe.py -i Si.in --sif QE-6.7.sif

QE Benchmark

Optional arguments:
  -h, --help           show this help message and exit
  -v, --version        show program's version number and exit
  -i, --input          input file
      --npool          k-points parallelization
      --nodes          number of node
      --ngpus          number of gpus per node
      --ntasks         number of mpi tasks per node
      --omp            number of openmp thread
      --sif            singulariy image
      --prefix         bin/build/output directory
```
## GROMACS 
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
## HPL 
```
usage: test_hpl.py -s 40000 -b 256 --omp 4 --sif hpc-benchmarks_20.10-hpl.sif

HPL Benchmark

optional arugments:
  -h, --help             show this help message and exit
  -v, --version          show program's version number and exit
  -s, --size             list of problem size
  -b, --blocksize        list of block size
      --pmap             MPI processes mapping
      --threshold        Validation threshold
      --pfact            list of PFACT variants
      --nbmin            list of NBMIN
      --ndiv             list of NDIV
      --rfact            list of RFACT variants
      --broadcast        MPI broadcasting algorithms
      --ai               using hpl-ai
      --nodes            number of nodes
      --ngpus            number of gpus per node
      --omp              number of omp threads
      --sif              path of singularity images
      --prefix           output directory
```
## HPCG 
```
usage: test_hpcg.py -g 256 256 256 -t 60 --thread 8 --sif hpc-benchmarks_20.10-hpcg.sif

HPCG benchmark

Optional arugments:
  -h, --help           show this help message and exit
  -v, --version        show program's version number and exit
  -g, --grid           3-dimensional grid
  -t, --time           targeted run time
      --nodes          number of nodes
      --ngpus          number of gpus per node
      --omp            number of omp threads
      --sif            path of singularity images
      --prefix         bin/build/output dir
```
