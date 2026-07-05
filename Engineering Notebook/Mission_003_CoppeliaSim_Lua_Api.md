**Sprint:** Robotics.
**Date**: July 3rd
**Objective**: Read the Documentation of Lua API

### What is Lua API?
Is the way to communicate CoppeliaSim with the scripts written in Lua language, 
using reserved functions.

### Functions used
sim.getObject() Gets the handle of an object in the scene.
sim.setJointTargetPosition() Sets the target position of a joint
sim.getSimulationTime() Returns the current simulation time

Lua scripts have a basic structure as Arduino first the declaration of values in the function **sysCall_init()** and the function that will be repeated indefinitely **sysCall_actuation()**


### My code

![[Pasted image 20260705102419.png]]![[Pasted image 20260705102432.png]]