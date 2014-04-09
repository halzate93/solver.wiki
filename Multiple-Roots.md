Multiple Roots is a derivative of Fixed Point, it is intended to work where Newton's and Secant could fail, given an equation that can be expressed in the form f(x) = (x-xv)^m q(x) we can tell that xv is a multiple root.

As the root value can be repeated in some cases, we would have denominators aproaching zero, here is where this method comes handy, it finds a root of a given multiplicity using the  g function g(x) = x - f(x)*f'(x) / (f'(x)^2 - f(x)*f''(x)).

In this method we have to give two derivatives, and it's convergence time isn't great, but it is useful when it comes to solve problems where Secant and Newton have failed.

##Pseudocode
### Input
- **x0:** The starting *x* value, or the initial approximation.
- **n:** Max iteration count before exit.
- **f(x):** A continuos function to evaluate *y* value for each *x*.
- **f'(x):** The first derivative of f.
- **f''(x):** The second derivative of f.
- **t:** The error allowed in this execution of the method, it could
 be absolute or relative.

### Process
- Follows the same process as [Fixed Point](Fixed-Point) but calculates the
value of the next approximation with *g(x) = x - f(x)f'(x) / (f'(x)^2 - f(x)*f''(x))*.
- An exception is thrown if at any moment the *(f'(x)^2 - f(x)*f''(x))* is zero.

### Output
- A root.
- An approximation with an error less than *t*.
- No roots found message.
- *(f'(x)^2 - f(x)f''(x))* reached zero exception.

````
begin procedure multipleRoots(xa, t, n, f'(x), f''(x), f(x))
    y := f(xa)
    dy := f'(xa)
    ddy := f''(xa)
    i := 0
    e := t + 1
    den := pow(dy, 2) - y*ddy
    while(y != 0 && e > t && i < n && den != 0) do
        xn := xa - f(xa)*f'(xa) / (f'(xa)^2 - f(xa)*f''(xa))
        y := f(xn)
        dy := f'(xn)
        ddy := f''(xn)
        den := pow(dy, 2) - y*ddy
        e := calcError(xa, xn)
        xa := xn
        i++
    endwhile

    if(y = 0) then
        found root in xa
    else if(e < t) then
        found approximation with e < t in xa
    else if(den = 0)
        denominator became zero
    else
        fail in i iterations
    endif

end
````