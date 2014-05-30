Due a given set of points, we can calculate the approximation to the derivative in a given point of the interval that comprehends all the points. We do so by approximating the derivative by *dy/dx*, since the definition of derivative gives *dx* the value of 0, smaller differences between the points ends with a lesser error. *dx* will be refered to as *h*.

We provide equations for different point set size, the more points used the better the approximation. We call an equation to be used *forward* or *backward* depending in the sign of *h*, as it uses the next or previous point.

### 2 points
- **Backward:** *(f(x) - f(x - h))/h*
- **Forward:** *(f(x + h) - f(x))/h*

### 3 points
- **Backward:** *(f(x - 2h) - 4f(x - h)) + 3f(x))/2h*
- **Forward:** *(f(x) + 4f(x + h)) - 3f(x) + 2h)/2h*
- **Center:** *(f(x + h) - f(x - h))/2h*

### 5 points
- **Backward:** *(25f(x) - 48f(x - h) + 36f(x - 2h) - 16f(x - 3h) + 3f(x + 4h))/12h*
- **Forward:** *(-25f(x) + 48f(x + h) - 36f(x + 2h) + 16f(x + 3h) - 3f(x + 4h))/12h*
- **Center:** *(f(x - 2h) + 8f(x - h) - 8f(x + h) - f(x + 2))/12h*

