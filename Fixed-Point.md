This is the first one of the open methods, here we don't have
an interval where we will look further, instead we have just an
starting approximation that could or could not be near a root.

The trick is having a function called g(x), where we will replace
our last approximation and get a better one, hoping to move closer
to a root.

The method will keep refining the approximation until the error is
less than a given tolerance or a max count of iterations is reached.

The better our g(x) function the faster will this method be.

##Pseudocode
### Input
- **x0:** The starting *x* value, or the initial approximation.
- **n:** Max iteration count before exit.
- **f(x):** A continuos function to evaluate *y* value for each *x*.
- **g(x):** A function in terms of *x* to get a better approximation
 each time.
- **t:** The error allowed in this execution of the method, it could
 be absolute or relative.


### Process
- Starting at *x0*, use *g(x)* to get a better approximation each time.
- In each iteration check if we have found the root (*f(x) = 0*), or if
we have reached an acceptable error (*error(xa, xn) < t*).

### Output
- A root.
- An approximation with an error less than *t*.
- No roots found message.
````
begin procedure fixedPoint(xa, t, n, g(x), f(x))
    y := f(x0)
    i := 0
    e := t + 1

    while(y != 0 && e > t && i < n) do
        xn := g(xa)
        y := f(xn)
        e := calcError(xa, xn)
        xa := xn
        i++
    endwhile

    if(y = 0) then
        found root in xa
    else if(e < t) then
        found approximation with e < t in xa
    else
        fail in i iterations
    endif

end
````