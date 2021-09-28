## Introduction

## Input file 
```
HPL input
KISTI
HPL.out              output file name
file                 device out (6=stdout,7=stderr,file)
1                    number of problem size (N)
120000               Ns
1                    number of Nbs
256                  NBs
0                    PMAP process mapping (0=Row-,1=Column-major)
2                    number of process grids (P x Q)
1 2                  Ps
4 2                  Qs
16.0                 threshold
1                    number of panel fact
1                    PFACTs (0=left, 1=Crout, 2=Right) 
1                    of recursive stopping criterium
4                    NBMINs (>=1)
1                    number of recursive stopping criterium
4                    NDIVs
1                    number of recursive panel fact
1                    RFACTs (0=left, 1=Crout, 2=Right) 
1                    number of broadcast
0                    BCASTs (0=1rg,1=1rM,2=2rg,3=2rM,4=Lng,5=LnM)
1                    number of lookahead depth
1                    DEPTHs (>=0)
2                    SWAP (0=bin-exch,1=long,2=mix)
60                   swapping threshold 
1                    L1 in (0=transposed,1=no-transposed) form
0                    U  in (0=transposed,1=no-transposed) form
1                    qquilibration (0=no,1=yes)
8                    memory alignment in double (> 0)
```