With a given set of points, we can calculate a polinomy *P* that includes all of them, the Lagrange method uses the following definition to create a way of calculating it.

**Lk(xi):**

*Lk(xi) = 1, k = i*

*Lk(xi) = 0, k != i*

This allows us to create a polinomy of the form:

*P = L0(x)f(x0) + L1(x)f(x1) + ... + Ln-1(x)f(xn-1) + Ln(x)f(xn)*

Each value of *L* is calculated as follows:

*Lk(x)f(xk) = prod(from 0 to n and n != k)((x - xi)/(xk - xi))*

### Input
- **p:** The points to create the *f* table.
- **x:** The value to interpolate, it must be in the interval.

### Process
- Calculate the *L* value for each point.
- Evaluate the given polinomy with the requested *x* value.

### Output
- **P:** The polinomy that interpolates the given set of points.
- **f(x):** An approximation to the actual value of the function in the point *x*.
- **L:** The values for the Lagrange factor in each point.

````
begin procedure directLUFactorization(p, x, n)
   P := createVector(n);
   
   for (i := 0; i < n; i++) do
      P[i] := 1;
      for (p = 0; p < n; p++) do
         if(p != i) then
            l[i] *= (x - xi)/(xi - xp);
	 endif
      endfor
   endfor

   print(P(x));
end
````