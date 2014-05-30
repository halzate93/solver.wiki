We need to create a *Px* that passes for all *n* points in our set, to to so, we create a *Px* of *n - 1* grade. This clearly becomes an equation system problem, and any of the methods for the last section allows us to solve this problem, we use Gaussian Factorization with Partial Pivoting.

### System
*a[0] x[0]^n + a[1] x[0]^(n-1) + ...+ a[n-1] x[0] + an*

*a[0] x[1]^n + a[1] x[1]^(n-1) + ...+ a[n-1] x[1] + an*

*...*

### Input
- **p:** The points to create the *Px* by solving the equation system.
- **x:** The value to interpolate, it must be in the interval.

### Process
- Conform a linear equation system where *a* is the set of unknown variables and the coeficient for each one is *x^(n-i-1)*.
- Solve the system using gaussian factorization with partial pivoting.
- Evaluate the given polinomy with the requested *x* value.

### Output
- **P:** The polinomy that interpolates the given set of points.
- **f(x):** An approximation to the actual value of the function in the point *x*.
- **A:** The equation system used to create the polinomy.

````
begin procedure directLUFactorization(p, x, n)
   A := createMatrix(n, n);
   b := createVector(n);
   
   for (i := 0; i < n; i++) do
      for (j := 0; j < n; j++) do
         A[i][j] := px[i]^(n - 1 - j);
      endfor
      b[i] := py[i];
   endfor

   P := gaussSolve(A, b);
   print(P(x));
end
````