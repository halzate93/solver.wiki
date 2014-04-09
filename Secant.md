Secants method is a derivative from [Fixed Point](Fixed-Point), as Newton's it has a supplementary G function to calculate approximations for the next xa value; but it works a little different, instead of using the first derivative for fx, we will use an approximation to it, exactly we will use secants instead of tangents, this method convergence is 1.7, it is almost as fast as Newton's but you don't have to derive.

The convergence of this method is almost cuadratic, exactly it is 1.7 it means that it will sometimes get fast to an acceptable approximation. But we have an exception, if *f(x1) - f(x0)* goes near to zero, the method will slow down, and if it reaches zero, we will have an exception.

##Pseudocode
### Input
- **x0:** The starting *x* value, or the initial approximation.
- **x1:** Another approximation to *x* value, or the complementary approximation.
- **n:** Max iteration count before exit.
- **f(x):** A continuos function to evaluate *y* value for each *x*.
- **t:** The error allowed in this execution of the method, it could
 be absolute or relative.

### Process
- Follows the same process as [Fixed Point](Fixed-Point) but calculates the
value of the next approximation with *g(x1, x0) = x1 - f(x1)(x1 - x0)/(f(x1)-f(x0))*.
- An exception is thrown if at any moment the denominator *f(x1) - f(x0)* is zero.

### Output
- A root.
- An approximation with an error less than *t*.
- No roots found message.
- *f(x1) - f(x0)* reached zero exception, may be a multiple root.
````
begin procedure secant(x0, x1, t, n, f(x))
    y0 := f(x0)
    if(y0 = 0) then
        x0 is root
    else
        y1 := f(x1)
        i := 0
        e := t + 1
        den := y1 - y0
        while(y1 != 0 && e > t && i < n && den != 0) do
            xn := x1 - y1 * (x1 - x0)/den
            y0 := y1
            x0 := x1
            x1 := xn
            y1 := f(x1)
            e := calcError(x1, x0)
            i++
        endwhile

        if(y = 0) then
            found root in xa
        else if(e < t) then
            found approximation with e < t in xa
        else if(den = 0)
            den became zero, possible multiple root
        else
            fail in i iterations
        endif
    endif
end
````