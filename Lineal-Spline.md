Given a set of points of size *n*, we can create *n - 1* lines that joins them, this is the most simple approximation to an interpolation, as it simply creates rects that joins the points. However the results are not the best ones. The system creates different line equations and replaces the *x* value in the one that comprehends the interval including the requested value.

*y = mx + b*

*m = (f(x + h) - f(x))/h*