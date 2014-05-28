Uses the old values of x to calculate the new approximation.
```
begin procedure jacobiNextApprox(x, n, A, b, l)
   xn := createVector(n);
   for(j := 0 to n) do
      acum := b[j];
      k := 0;
      while(k < j) do
         acum -= A[j, k] * **x[k]**;
         k++;
      endwhile

      k++;
      while(k < n) do
         acum -= A[j, k] * **x[k]**;
      endfor
      xn[j] := l * acum / A[j, j] + (1 - l) * x[j];
   endfor
end
```