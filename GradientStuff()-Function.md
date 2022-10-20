# How to use GradientStuff() function
**Is different from built in gradient() function**

**Needs x, y, and z variables in the workspace: **

     syms x y z;

Use it just like any other function: 

     >> GradientStuff()

GradientStuff will take up to 3 inputs in the following order:
1. Force (as a function)
2. Point ([x y z])
3. Direction vector ([x y z])

_You don't have to include Direction Vector or Point (But you need to include a Point to see the Magnitude in a certain Direction)_

### When calling GradientStuff - enter as ( Force function, [Point], [Direction Vector] )

Example:

    >> GradientStuff(x^2 + y^2 + z^2, [1 2 3], [3 2 1])

