Welcome to the SAOR wiki!

The SAOR contains a set of libraries to mix and match to generate the SAO algorithm that fits your problem at hand best.

# Problem

The abstract "Problem" class can be used to set up an optimization problem. Key methods are the calculation of response values g(x) and accompanying sensitivities dg(x) and ddg(x).

A short example of how to use the Problem class:

X2: min(x) x.x s.t. 1 < x_i < 2 for all i=1,...,n

`class X2(Problem):`

`def __init__(self, n):`

`self.n = n`
`self.m = 0`
`self.x_min = np.ones(n,1)`
`self.x_max = 2*np.ones(n,1)`

`def g(self, x):`
`return np.sum(x**2)`

`def dg(self, x):`
`return 2*x`

`def ddg(self, x):`
`return 2*np.ones_like(x)`



