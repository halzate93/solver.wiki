Uses the latest available values for x to solve the current xi:
```
begin procedure gaussNextApprox(x, n, A, b, l)
   xn := createVector(n);
   for(j := 0 to n) do
      acum := b[j];
      k := 0;
      while(k < j) do
         acum -= A[j, k] * xn[k];
         k++;
      endwhile

      k++;
      while(k < n) do
         acum -= A[j, k] * x[k]
      endfor
      xn[j] := l * acum / A[j, j] + (1 - l) * x[j];
   endfor
end
```