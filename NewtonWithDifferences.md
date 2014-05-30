The newton with split differences method creates the interpolation method creates the *Px* polinomy using a recursive function *f[i, j]* that calculates the split difference between *i* and *j*.

**f[i, j]:**

*f[i, j] = f(i) v f(j), i = j*

*f[i, j] = (f[i + 1, j] - f[i, j - 1])/(j-i), i != j*

Calculating the values for the last table, we find each *b* value, that will be used in the interpolating polinomy.


### Input
- **p:** The points to create the *f* table.
- **x:** The value to interpolate, it must be in the interval.

### Process
- Calculate the *f* table, where the diagonal elements are the coeficients for the *P* interpolation polinomy.
- Evaluate the given polinomy with the requested *x* value.

### Output
- **P:** The polinomy that interpolates the given set of points.
- **f(x):** An approximation to the actual value of the function in the point *x*.
- **f:** The table with the split differences.

````
begin procedure directLUFactorization(p, x, n)
   P := createVector(n);
   
   for (i := 0; i < n; i++) do
      P[i] := f(i, i);
   endfor

   print(P(x));
end

begin function f(i, j, p)
    if(!done[j][j - i]) then
        if(i = j) then
            f[j][0] := f(j);
	else
	    f[j][j - i] := (f(i + 1, j) - f(i, j - 1)) / (j - i); 
        endif
	done[j][j - i] := true;
    endif
    return f[j][j - i];
end
````


