The newton with split differences method creates the interpolation method creates the *Px* polinomy using a recursive function *f[i, j]* that calculates the split difference between *i* and *j*.

**f[i, j]:**

*f[i, j] = f(i) v f(j), i = j*

*f[i, j] = (f[i + 1, j] - f[i, j - 1])/(j-i), i != j*

Calculating the values for the last table, we find each *b* value, that will be used in the interpolating polinomy.



