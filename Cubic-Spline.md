Using a similar approach to the Quadratic Spline, we create an interpolation polinomy of higher rank in order to enhance the softness of the function in the connection points, we create equations for f and f' using the exact same method used in the Quadratic Spline as follows.


**f(x):** *+(2n - 2)*

*a0 x0^3 + b0 x0^2 + c0 x0 + d0 = f(x0)*

*a0 x1^3 + b0 x1^2 + c0 x1 + d0 = f(x1)*

*a1 x1^3 + b1 x1^2 + c1 x1 + d1 = f(x1)*

*a1 x2^3 + b1 x2^2 + c1 x1 + d1 = f(x2)*

*...*

**f'(x):** *+(n - 2)*

*a0 3x1^2 + b0 2x1 + c0 - a1 3x1^2 - b1 2x1 - c1 = 0*

*a1 3x2^2 + b1 2x2 + c1 - a2 3x2^2 - b2 2x2 - c2 = 0*

*...*

Then, we use a new condition, we also want the second derivative to be the same in the connection points, so the condition is  *f0''(x) = f1''(x), x E f0 ^ x E f1*, then we get *n - 2* equations:

**f''(x):** *+(n - 2)*

*a0 6x1 + b0 2 - a1 6x1 - b1 2 = 0*

*a1 6x2 + b1 2 - a2 6x2 - b2 2 = 0*

*...*

That lets us with *3n - 2* equations and *3n* variables to solve, we use a new rule to create this last equation, we suppose *we know the slope* at the beginning or the end of the function, or we asume an inflection point in the beginning and the end of the function, these methods are respectively called **fixed borde** and **natural** splines.

**natural:** *+2*

*f''(x) = 0 -> a = 0*


**fixed border:** *+2*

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
   f''Equations := fillF''Equations(p, x, n);
   if(t = natural)   
      lastEquations := naturalSpline(p, x, n);
   else
      lastEquations := fixedSpline(p, x, n);
   endif
  
   A := conformSystem(fEquations, f'Equations, f''Equations, lastEquations);

   P := solve(A, py);
   print(P(x));
end
````