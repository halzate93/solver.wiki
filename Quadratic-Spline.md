Uses the same reasoning of the lineal spline, but adds a new condition to create the interpolating polinomy: The connection point between the functions that share a point must be soft, to do so we make the first derivative in this point to be equal for both equations, this gives us a better approximation, but also gives us more variables to solve in the system.

With the condition *f0(x) = f1(x), x E f0 ^ x E f1*, we get *2n - 2* equations as follows:

**f(x):** *+(2n - 2)*

*a0 x0^2 + b0 x0 + c0 = f(x0)*

*a0 x1^2 + b0 x1 + c0 = f(x1)*

*a1 x1^2 + b1 x1 + c1 = f(x1)*

*a1 x2^2 + b2 x2 + c2 = f(x2)*

*...*

Then, we use a new condition, we also want the slope to be the same in the connection points, so the condition is  *f0'(x) = f1'(x), x E f0 ^ x E f1*, then we get *n - 1* equations:

**f'(x):** *+(n - 2)*

*a0 2x1 + b0 - a1 2x1 - b1 = 0*

*a1 2x2 + b1 - a2 2x2 - b2 = 0*

*...*

That lets us with *3n - 4* equations and *3n - 3* variables to solve, we use a new rule to create this last equation, we suppose *we know the slope* at the beginning or the end of the function, or we asume an inflection point in the beginning or the end of the function, these methods are respectively called **fixed borde** and **natural** splines.

**natural:** *+1*

*f''(x) = 0 -> a = 0*


**fixed border:** *+1*

*f'(x) = v -> 2ax + b = 0*


### Input
- **p:** The points to create the *f* table.
- **x:** The value to interpolate, it must be in the interval.
- **t:** The method that will be used to fill the last equation.

### Process
- Create the equation system to solve the spline.
- Solve the system using any method from the last section to get the polinomy.
- Evaluate the polinomy with the given *x* value.

### Output
- **P:** The polinomy that interpolates the given set of points.
- **f(x):** An approximation to the actual value of the function in the point *x*.
- **A:** The equation system used to solve the *Px*.

````
begin procedure quadraticSpline(p, x, n, t)
   P := createVector(n);
   
   fEquations := fillFEquations(p, x, n);
   f'Equations := fillF'Equations(p, x, n);
   if(t = natural)   
      lastEquation := naturalSpline(p, x, n);
   else
      lastEquation := fixedSpline(p, x, n);
   endif
  
   A := conformSystem(fEquations, f'Equations, lastEquation);

   P := solve(A, py);
   print(P(x));
end
````