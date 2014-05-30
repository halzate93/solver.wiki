Supose we have two points *{(x0, f(x0)), (x1, f(x1))}*, and we want to approximate the integral of the function between these points.

The simplest way to approximate is by taking each point as the top of one side of a trapezoid, and use the area equations for it. The distance between *x1* and *x2* will be refered as *h*.

**t(f, x0, x1)** = *(h/2)* * *(f(x0) + f(x1))*

This approximation can be abstracted to work with a given set of points, in this case, we just split the integral between the intervals and add the partial results to the solution, as expected this gives a better approximation to the real value of the integral.*

**tc(f, x0, xn)** = *(h/2)* * *(f(x0) + sum from i := 1 to n - 1(f(xi) + f(xi+1)) + f(xn))*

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
   for(i := 1; i<n; i++) do
      acum += f(xi) + f(xi+1);
   endfor
   return acum * h/2;
end
````