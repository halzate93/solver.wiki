Newton's method is a derivative from the [Fixed Point](Fixed-Point) method, with a preset
g function, g(x) = x-f(x)/f'(x); this function g is a good one since Newton's
convergence is quadratic this means that in each iteration Newton's will multiply
the amount of correct digits by 2, getting a fast response.

The only and biggest drawback is that the user must provide the derivative of the
original function, this isn't always an easy task.

The convergence of this method is cuadratic, it means that it will get fast to an
acceptable approximation. But we have an exception, if *f'(x)* goes near to zero,
the method will slow down, and if it reaches zero, we will have an exception.
##Pseudocode
### Input
- **x0:** The starting *x* value, or the initial approximation.
- **n:** Max iteration count before exit.
- **f(x):** A continuos function to evaluate *y* value for each *x*.
- **f'(x):** The first derivative of f.
- **t:** The error allowed in this execution of the method, it could
 be absolute or relative.

### Process
- Follows the same process as [Fixed Point](Fixed-Point) but calculates the
value of the next approximation with *g(x) = x - f(x)/f'(x)*.
- An exception is thrown if at any moment the function *f'(x)* is zero, if so,
throws an exception.

### Output
- A root.
- An approximation with an error less than *t*.
- No roots found message.
- *f'(x)* reached zero exception.

````
begin procedure fixedPoint(xa, t, n, g(x), f(x))
    y := f(x0)
    dy := f'(x0)
    i := 0
    e := t + 1

    while(y != 0 && e > t && i < n && dy != 0) do
        xn := xa - y / dy
        y := f(xn)
        dy := f'(xn)
        e := calcError(xa, xn)
        xa := xn
        i++
    endwhile

    if(y = 0) then
        found root in xa
    else if(e < t) then
        found approximation with e < t in xa
    else if(dy = 0)
        f'(x) became zero
    else
        fail in i iterations
    endif

end
````