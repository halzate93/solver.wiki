It is the first of the equation systems solving methods,
through a finite set of row and column operations gets a
superior triangular matrix and solves the x values for the
system using regresive sustitution.
 
Uses the elements akk to create the zeroes below the principal
diagonal, often these values are manipulated and reorganized using
what we call pivoting strategies, which are used to avoid rounding
and propagation error.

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
- An exception is thrown if at any moment the function *f'(x)* is zero, if.

### Output
- A root.
- An approximation with an error less than *t*.
- No roots found message.
- *f'(x)* reached zero exception.

````
begin procedure newton(xa, t, n, f'(x), f(x))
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