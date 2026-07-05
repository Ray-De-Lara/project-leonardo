**Sprint:** Robotics.
**Date**: July 3rd
**Objective**: Learn how to move robot joints using time and the modulo operator(%)

### What's the modulo (%) operator?
Is a mathematical operator that returns the remainder of a division

### How we get the time with Lua?
we use the API function sim.getSimulationTime() this function returns the general time of the simulation continuously.

We choose the time interval for the movement. This value becomes the divisor used with the modulo operator.

if we want a movement every 2 seconds this will be our number

example:
10 % 2 = 0
11 % 2= 1
12 % 2= 0
13 % 2=1

If the reminder is less than 1, one movement happens, otherwise, another movement happens

![[Pasted image 20260705122318.png]]