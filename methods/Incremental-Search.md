# Incremental Search
Starting with a given continuous function *f(x)* we will find and interval where it crosses the x axis, this method doesn't always finds a solution, however it is the most easy and understandable of all the equation solving methods.

We must ensure that the function is continuous because it gives us the ability to assume that when **f(xi) \* f(xf) < 0** we have a sign change in *f(x)*, therefore we crossed the x axis.

Eventhough *f(x)* can cross the x axis many times, we will point only the first one found in this iteration, if you want to find other roots, you can run the program again starting after the already found root.

--------------------------------------------------------------------------------
##Pseudocode
### Input
- **x0:** The starting *x* value.
- **dx:** The change in *x* for each iteration, also known as step.
- **n:** Max iteration count before exit.
- **f(x):** A continuos function to evaluate *y* value for each *x*.

### Process
- Starting at *x0*, iterate *i* from 0 to *n* and calculate each *x* value
- In each iteration check for sign changes, if there is one we know that between the two x values there is a root.
- Also, we could luckily find an *x* value which *y* is 0.

### Output
- An interval containing a root.
- A root.
- No roots found message.
-------------------------------------------------------------------------------
    begin procedure incrementalSearch(x0, dx, n, f(x))
        root := false;
        xi := x0;
        yi := f(x0);

        if(yi = 0) then
            root := true;
            print(yi + " is a root.");
        endif
        
        for(i := 1; !root && i < n; n++) do
            x := xi + dx;
            y := f(xi);
            
            if (y = 0) then
                print(y + " is a root.");
                root := true;
            else if(y * yi < 0) then
                print("Root in [" + xi + ", " + x + "]");
                root := true;
            endif
            xi := x;
            yi := y;
        endfor

        if(!root) then
            print("No root has been found.");
        endif
    end