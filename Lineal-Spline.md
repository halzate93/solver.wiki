Given a set of points of size *n*, we can create *n - 1* lines that joins them, this is the most simple approximation to an interpolation, as it simply creates rects that joins the points. However the results are not the best ones. The system creates different line equations and replaces the *x* value in the one that comprehends the interval including the requested value.

*y = mx + b*

*m = (f(x + h) - f(x))/h*


### Input
- **p:** The points to create the *f* table.
- **x:** The value to interpolate, it must be in the interval.

### Process
- Calculate the slope and intercept for each interval.
- Fit the *x* value in one of them and replace the value in order to get an approximation.

### Output
- **m:** The slope for every function.
- **b:** The intercept for every function.
- **f(x):** An approximation to the actual value of the function in the point *x*.

````
begin procedure linearSpline(p, x, n)
   for (i := 0; i < n - 1; i++) do
      m[i] := (py[i + 1] - py[i])/(px[i + 1] - px[i]);
      b[i] := py[i] - m[i]* x;
   endfor

   P := formP(m, b);
   print(P(x));
end
````