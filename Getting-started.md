Let's get started.

# Build your own problem

# Problem

The abstract "Problem" class can be used to set up an optimization problem. Key methods are the calculation of response values g(x) and accompanying sensitivities dg(x) and ddg(x).

Consider the optimization problem:

$ x \cdot x$

X2: min(x) x.x s.t. 1 < x_i < 2 for all i=1,...,n

An example implementation is 

```
class X2(Problem):

def __init(self):
self.x_min = 0
self.x_max = 1
```



