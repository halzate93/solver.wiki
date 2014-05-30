Uses the same reasoning of the lineal spline, but adds a new condition to create the interpolating polinomy: The connection point between the functions that share a point must be soft, to do so we make the first derivative in this point to be equal for both equations, this gives us a better approximation, but also gives us more variables to solve in the system.

With the condition *f0(x) = f1(x), x E f0 ^ x E f1*, we get *2n - 2* equations as follows:

**f(x):** * 2n - 2*

*a0 x0^2 + b0 x0 + c0 = f(x0)*

*a0 x1^2 + b0 x1 + c0 = f(x1)*

*a1 x1^2 + b1 x1 + c1 = f(x1)*

*a1 x2^2 + b2 x2 + c2 = f(x2)*

*...*