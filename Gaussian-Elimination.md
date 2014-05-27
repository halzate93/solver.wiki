It is the first of the equation systems solving methods,
through a finite set of row and column operations gets a
superior triangular matrix and solves the x values for the
system using regresive sustitution.
 
Uses the elements akk to create the zeroes below the principal
diagonal, often these values are manipulated and reorganized using
what we call pivoting strategies, which are used to avoid rounding
and propagation error.

##Pseudocode
### Input
- **A:** The squared coeficient matrix.
- **b:** The independent terms vector.
- **n:** The size of A.
- **strategy:** The pivoting strategy used by the method.

### Process
- Creates the augmented matrix Ab.
- Finds the pivot and calculates the correct multiplier for each row.
- Calculates the new value for each row by: **fi -= fk * mik**
- Uses any pivoting strategy to avoid small values in the main diagonal.

### Output
- The final Ab matrix.
- The solution vector.
- A zero division exception.

````
begin procedure gaussianElimination(A, b, n)
    Ab := augmented(A, b);
    for(k := 0; k < n; k++) do
        Ab := pivoting(Ab);
        if(A[k, k] = 0) error;
        for(i := k + 1; i < n; i++) do
            m := Ab[i, k]/Ab[k, k];
            for(j := k; k < n+1; k++) do
                Ab[i, j] -= Ab[k, j] * m;
            endfor
        endfor
    endfor

    print(Ab);
    regresiveSustitution(Ab);
end
````