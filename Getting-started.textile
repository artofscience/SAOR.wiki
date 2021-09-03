Let's get started.

# Build your own problem

The abstract "Problem" class can be used to set up an optimization problem. Key methods are the calculation of response values g(x) and accompanying sensitivities dg(x) and ddg(x).

Consider the optimization problem:

X2: min(x) x.x s.t. 1 < x_i < 2 for all i=1,...,n

An example implementation is 

```
class X2(Problem):

def __init(self,x0=2*np.ones(10,1)):
self.x0 = x0
self.n = np.size(x0)
self.m = 0
self.x_min = np.ones(n,1)
self.x_max = 10*np.ones(n,1)

def g(self, x): return np.dot(x, x)

def dg(self, x): return 2*x

def ddg(self, x): return 2*np.ones_like(x)

```

This problem is obviously very simple, and there would be no need to use SAO to solve this problem. However, it serves the purpose for now. Note the problem may be very complex, such as the topology optimization problems that can be found in LINK.

# Using wrappers
