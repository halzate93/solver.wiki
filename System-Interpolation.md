We need to create a *Px* that passes for all *n* points in our set, to to so, we create a *Px* of *n - 1* grade. This clearly becomes an equation system problem, and any of the methods for the last section allows us to solve this problem, we use Gaussian Factorization with Partial Pivoting.

### System
*a[0] x[0]^n + a[1] x[0]^(n-1) + ...+ a[n-1] x[0] + an*

*a[0] x[1]^n + a[1] x[1]^(n-1) + ...+ a[n-1] x[1] + an *

*... *