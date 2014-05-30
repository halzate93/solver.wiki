The process is similar to Simpson 1/3, but instead of using the quadratic lagrange polinomy, we use the cubic one and end with the following expression:

**s38(f, x0, x3)** = *(3h/8)* * *(f(x0) + 3f(x1) + 3f(x2) + f(x3))*

### Input
- **p:** The set of points.

### Process
- Evaluate the equation.

### Output
- **t:** The value for the trapezoid rule in the set of points. 

````
begin procedure simpson38(p, h)
   return (3h/8) * (f(x0) + 3f(x1) + 3f(x2) + f(x3));
end
````