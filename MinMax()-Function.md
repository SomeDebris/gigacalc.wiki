# Using the not at all convoluted MinMax function:

**MinMax needs x & y in the workspace before calling**

Using the MinMax function is pretty easy, but understanding what it spits out isn't super intuitive. If you're confused, this is where I'll try my best to explain what's going on instead of writing an output that would actually make sense.

## Inputs:

The MinMax function takes a function of _**x and y**_ f(x,y) and will output a lot of different things.

## Outputs:

Buckle up bc this is going to be a long one.

### The Partial Bois

* f(x,y) displays the function that you decided to MinMax
* fx displays the partial derivative of f(x,y) with respect to x
* fy displays the partial derivative of f(x,y) with respect to y
* fxx(x,y) displays the partial derivative of fx with respect to x
* fxy displays the partial derivative of fx with respect to y
* fyy displays the partial derivative of fy with respect to y

### Critical points

Critical points are listed in [x y] pairs vertically stacked

### The juicy stuff

* Dc displays the values of D(x,y) at the critical points. The rows of the critical points lines up with the values of D at those points.
* fc displays the values of f(x,y) [original function you put in] evaluated at the critical points. Same rules ab lining them up.
* fxx displays the values of fxx(x,y) evaluated at the critical points. You know the deal by now...

Example (random numbers):

     crit = [ 0 0 ] % Critical point 1
            [ 1 3 ] % Critical point 2

     Dc = [ 4 ] % D(x,y) at critical point 1
          [ 7 ] % D(x,y) at critical point 2

     fc = [2 5] % f(x,y) at critical point 1
          [8 1] % f(x,y) at critical point 2

     fxx = [ 9 ] % fxx(x,y) at critical point 1
           [ 6 ] % fxx(x,y) at critical point 2





