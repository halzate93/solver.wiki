Starts with a given approximation to the solution vector, and keeps creating a better
one in each iteration until the *tolerance* is met or the method runs out of iterations.

Each approximation is calculated by solving *xi* from the *equation i*, using the current
values for the other *xj, i!=j*. Depending of the method we use the *x* values calculated
for this iteration ([Gauss-Seidel](Gauss-Seidel)), or we use the ones from the last iteration
([Jacobi](Jacobi)).

We have many different ways to measure the dispersion between two approximations, many
of them include the concept of norm, the norm is a way to order vectors using scalar
magnitudes. The most common norm is the euclidean.

Also, we can use the relaxation method to enhance the convergence of the method, the
objective of this method is calculating the new *x* vector by a ponderated average between
the last *x* and the current one. The ponderation factor is called *lambda* and it's value
is in the range [0, 1].

##Pseudocode
### Input
- **A:** The squared coeficient matrix.
- **b:** The independent terms vector.
- **n:** The size of A.
- **xi:** An initial approximation to *x*.
- **t:** The tolerance to compare the error with.
- **m:** The max number of iterations.
- **l:** Lambda is the ponderating factor to use the relaxation method.

### Process
- Creates a new approximation of *xi* solving the equation *i*.
- Measures the dispersion between the currect *x* value and the last one.
- Prints the solution.

### Output
- **x:** The approximated solution to the systems *Ax = b*.
- **e:** The error for the last iteration.
- **i:** The iteration count.

````
begin procedure iterative(A, b, n, xi, t, n, m)
   e := t + 1;
   i := 0;
   while(e > t & i < m) do
      nx := nextIteration(x);
      e := calculateError(nx, x);
      x := nx;
      i++;
   endwhile

   print(i, x, e);
end
````