Supose we have three points *{(x0, f(x0)), (x1, f(x1)), (x2, f(x2))}*, and we want to approximate the integral of the function between these points.

We can then use the Lagrange interpolating polinomy to approximate the actual value of the function. To do so we create the interpolating polinomy of 2nd grade and end with the following expression:

**s13(f, x0, x2)** = *(h/3)* * *(f(x0) + 4f(x1) + f(x2))*

This approximation can be abstracted to work with a given set of points, in this case, we just split the integral between the intervals and add the partial results to the solution, as expected this gives a better approximation to the real value of the integral.*

**s13(f, x0, xn)** = *(h/3)* * *(f(x0) + 4sum from i := 1 step 2 to n - 1(f(xi)) + 2sum from i := 2 step 2 to n - 2(f(xi)) + f(xn)*

 **x:** The value to interpolate, it must be in the interval.
- **t:** The method that will be used to fill the last equation.

### Input
- **p:** The set of points.

### Process
- Evaluate the equation depending of the size *n* of points.

### Output
- **t:** The value for the trapezoid rule in the set of points. 

````
begin procedure trapezoid(p, h)
   acum := f(x0) + f(xn);
   for(i := 1; i<n-1; i+=2) do
      acum += 4*f(xi);
   endfor
   for(i := 2; i<n-2; i+=2) do
      acum += 2*f(xi);
   endfor
   return acum * (h/3);
end
````