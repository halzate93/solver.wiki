Uses the same reasoning of the lineal spline, but adds a new condition to create the interpolating polinomy: The connection point between the functions that share a point must be soft, to do so we make the first derivative in this point to be equal for both equations, this gives us a better approximation, but also gives us more variables to solve in the system.

With the condition *f0(x) = f1(x), x E f0 ^ x E f1*, we get *2n - 2* equations as follows:

**f(x):** *2n - 2*

*a0 x0^2 + b0 x0 + c0 = f(x0)*

*a0 x1^2 + b0 x1 + c0 = f(x1)*

*a1 x1^2 + b1 x1 + c1 = f(x1)*

*a1 x2^2 + b2 x2 + c2 = f(x2)*

*...*

Then, we use a new condition, we also want the slope to be the same in the connection points, so the condition is  *f0'(x) = f1'(x), x E f0 ^ x E f1*, then we get *n - 1* equations:

**f'(x):** *n - 1*

*a0 2x1 + b0 - a1 2x1 - b1 = 0*

*a1 2x2 + b1 - a2 2x2 - b2 = 0*

*...*
