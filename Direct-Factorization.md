A direct factorization *LU* of a matrix *A* is achieved applying the fundamentals
of matrix multiplication. Given a *aij*, we know it is the result of the point
of the *Li* row and the *Uj* column.

Anyway, we need an starting point, there is where the different methods of
Direct Factorization get important, each one of them gives us a preliminary
condition that must be met in order to complete de factorization.

- *Crout: Ukk = 1*
- *Dolittle: Lkk = 1*
- *Cholesky: Ukk = Lkk*

With this condition we can solve the equation:

*lkk * ukk = akk - sum(p := 1 to k-1, lkp * upk)*

And so, fill each one of the indexes for both matrixes.
### Input
- **A:** The coeficient matrix.
- **b:** The independent terms vector.

### Process
- Create a preliminary version of *L* or *U* depending of the method.
- Calculate the *Lkk* or *Ukk* element.
- Calculate the *Lk* row and *Uk* column using the previously calculated values, *Lkk*, *Ukk*, and *aij*
- When both *L* and *U* are complete we solve the *Lz = b* system with progresive sustitution.
- When *z* is calculated we solve the *Ux = z* system and print the answer.

### Output
- **L:** A lower triangular matrix with it's main diagonal in 1's if the Dolittle method is being used.
- **U:** An upper triangular matrix with it's main diagonal in 1's if the Crout method is being used.
- **z:** The result of solving the system *Lz = b*.
- **x:** The solution vector.
- **n:** Size of *A*.

````
begin procedure directLUFactorization(A, b, n)
   L, U := createMatrix();
   for(k := 1 to n) do
      acum1 := 0;
      for(p := 1 to k - 1) do
         acum1 += Lkp * Upk;
      endfor
      Lkk * Ukk := Akk - acum1;   // Depends of the method
      
      for(i := k+1 to n) do
         acum2 := 0;
         for(p := 1 to k-1) do
            acum2 += Lip * Upk;
         endfor
         Lik := (Aik - acum2)/ Ukk;
      endfor
      for(j := k+1 to n) do
         acum3 := 0;
         for(p := 1 to k-1) do
            acum3 += Lkp * Upj;
         endfor
         Ukj := (Akj - acum3)/ Lkk;
      endfor
   endfor

   print(U, L);

   z := progresiveSustitution(L, b);
   x := regresiveSustitution(U, z);

   print(x, z);
end
````