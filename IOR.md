## Introduction

## Using *IOR* class
### Test script
A simple *test_ior.py* can be implemented as following
```python
#!/usr/bin/env python3

from ior import Ior

ior = Ior(
    prefix = '../run/IOR')

ior.build()
ior.run() 
ior.summary()
```