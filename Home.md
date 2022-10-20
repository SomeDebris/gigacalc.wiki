# Welcome to the gigacalc wiki!

I am dying inside. 

There's probably a much better way to present this like making separate pages and stuff but I don't really want to do that rn even if it is super menial so I'm just going to cram up the home page instead.

# Using the functions with MatLab!

I'll try to put together a short little tutorial for how to use this biz on MatLab as that is what I'm using to write these and maybe Debris will release a tutorial for Octave later but that's a future thing and the future is scary to think ab so I'm just gonna keep procrastinating by trying to make a tutorial even though I'm the least qualified person to talk about this stuff let alone try to teach it - but that's ok because nobody is ever going to read this anyways.

## Unlocking symbolic functions :)

Aight so assuming that you have MatLab and booted it up and tried to run the functions and it started tripping balls at you the first problem is probably that you don't have the proper tools installed. Unfortunately in MatLab the symbolic functions toolbox is limited to the academic or paid licenses but I'm a student so idgaf.  

1. ### Open up MatLab

2. ### Go to the HOME tab, and select the Add-Ons drop down tab and select "get Add-Ons"
![GigaCalc Tutorial](https://user-images.githubusercontent.com/115742072/196848310-e32c2066-e837-4811-bab2-b0327e59977a.jpg)

3. ### Search "Symbolic Math Toolbox" in the Add-Ons pop-up
![GigaCalc Tutorial 2](https://user-images.githubusercontent.com/115742072/196848690-30508d3c-48c9-456d-ae9b-303a419f9570.jpg)


4. ### Download that hoe

## What now?

After downloading the symbolic math toolbox you should be able to use the functions as intended - it is important to note that you WILL get an error if you try to input an equation to a function before declaring those variables as symbolic in the first place.

Example: 

         MinMax(x^2 + y^2) ↵ % Will give you an error
         
         syms x y;

         MinMax(x^2 + y^2) ↵ % Will work a charm (Will also work as long as you have "x = 1x1 sym & y = 1x1 sym" in the Workspace)

![image](https://user-images.githubusercontent.com/115742072/196849567-94123bda-320c-4edf-b0cf-ff9b18acbec0.png)



