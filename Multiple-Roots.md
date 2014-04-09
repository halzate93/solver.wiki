Multiple Roots is a derivative of Fixed Point, it is intended to work where Newton's and Secant could fail, given an equation that can be expressed in the form f(x) = (x-xv)^m q(x) we can tell that xv is a multiple root.

As the root value can be repeated in some cases, we would have denominators aproaching zero, here is where this method comes handy, it finds a root of a given multiplicity using the  g function g(x) = x - f(x)*f'(x) / (f'(x)^2 - f(x)*f''(x)).

In this method we have to give two derivatives, and it's convergence time isn't great, but it is useful when it comes to solve problems where Secant and Newton have failed.