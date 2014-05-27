Follows the same process as Gaussian Elimination with Partial Pivoting strategy,
but creates L and U matrixes in the process to allow the user to solve many LUx = b
systems easily.

##Pseudocode
### Input
- **A:** The squared coeficient matrix.
- **b:** The independent terms vector.
- **n:** The size of A.

### Process
- Creates a *P* matrix that begins with *In* (Identity Matrix), and records the row swaps to be able to solve the system in the end.
- Makes the Gaussian Elimination with Partial Pivoting strategy, some rows are swaped and in each iteration, *A* holds the values for *U* and *L* is calculated with the main diagonal in 1 and the elements below it are *Mik*, the multipliers for the Gaussian Elimination method.
- When *L* and *U* are calculated, the system *Lz = Bn* is solved, *Bn* is the matricial product between *b* and *P*, the system is solved using progresive sustitution.
- With *z* calculated we can solve the *Ux = z* system, we do so using regresive sustitution.
### Output
- **L:** A lower triangular matrix holding the *Mik* multipliers.
- **U:** An upper triangular matrix holding the result of the Gaussian Elimination.
- **z:** The solution to the system *Lz = b*.
- **x:** The solution to the systems *Ux = z* and therefore *Ax = b*.
- **P:** An identity matrix holding the row swaps.

````
begin procedure gaussianFactorization(A, b, n)
    P := identity(n);
    Ab := augmented(A, b);
    for(k := 0; k < n; k++) do
        Ab := pivoting(Ab);
        if(A[k, k] = 0) error;
        for(i := k + 1; i < n; i++) do
            L[k, i] := Ab[i, k]/Ab[k, k];
            for(j := k; k < n+1; k++) do
                Ab[i, j] -= Ab[k, j] * m;
            endfor
        endfor
    endfor
    
    U := decompose(A);
    print(L, U);
    z := progresiveSustitution(L, b);
    x := regresiveSustitution(U, z);
    print(x, z);
end
````