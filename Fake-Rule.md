This method preserves all the characteristics and conditions that has the bisection method, except the way to calculate the middle point of the interval.
for finding the middle point, the method uses the next ecuation:

xm = a - ((f(a)(b - a))/(f(b) - f(a)))

##Pseudocode
### Input
- **xi:** The starting *x* value of an interval that contains a root.
- **xs:** The ending *x* value of an interval that contains a root.
- **tolerance:** Max error before ending the proccess.
- **f(x):** The function to be evaluated
- **n:** Max iteration count before exit.

### Process

````
begin procedure bisection(xi, xs, n, tolerance, f(x))
    f(xi) = f(xi)
    f(xs) = f(xs)
    if (fxi = 0) then
     xi is root
    else if fxs = 0 then
     xs is root
    else if fxi * fxs < 0 then
     xm = a - ((f(a)(b - a))/(f(b) - f(a)))
     fxm = f(xm)
     counter = 1
     error = tolerance + 1
     while error > tolerance and fxm != 0 and counter < n do
      if fxi * fxm < 0 then
       xs = xm
       fxs = fxm
      else
       xi = xm
       fxi = fxm
      end if
      xaux = xm
      xm = a - ((f(a)(b - a))/(f(b) - f(a)))
      fxm = f(xm)
      error = abs(xm - xaux)
      contador = contador + 1
     end while
     if xm = then
      xm is root
     else if error < tolerance then
      xm is an aproximation to a root with atolerance of tolerance
     else
      failed in n iterations
     end if
    else
     the given interval is inadecuate
    end if
````