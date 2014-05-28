Used to solve equation systems depending in many special situations, the systems have the form *Ax = b*.

### [Gaussian-Elimination](Gaussian-Elimination)
Transforms the *A* matrix in an upper triangular matrix and uses regresive sustitution to solve x.

1. No pivoting strategy
2. Partial pivoting strategy
3. Total pivoting strategy

### Factorization
Transforms the problem *Ax = b* in *LUx = b* where *L* and *U* are triangular matrixes
product from the factorization of the *A* matrix.

1. [Gaussian-Factorization-PartialPivoting](Gaussian-Factorization-PartialPivoting)
2. [Direct-Factorization](Direct-Factorization)
   * Crout
   * Dolittle
   * Cholesky

### [Iterative](IterativeSystemSolving)
Starts with a given approximation to the correct answer and creates better approximations in each iteration.

1. [Jacobi](Jacobi)
2. [Gauss - Seidel](Gauss-Seidel)