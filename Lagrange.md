With a given set of points, we can calculate a polinomy *P* that includes all of them, the Lagrange method uses the following definition to create a way of calculating it.

**Lk(xi):**

*Lk(xi) = 1, k = i*

*Lk(xi) = 0, k != i*

This allows us to create a polinomy of the form:

*P = Lo(x)f(x0) + L1(x)f(x1) + ... + Ln-1(x)f(xn-1) + Ln(x)f(xn)*

Each value of *L* is calculated as follows:

*Lk(x)f(xk) = prod(from 0 to n and n != k)((x - xi)/(xk - xi))*