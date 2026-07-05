**Sprint:** Robotics.
**Date**: July 4th
**Objective**: Learn how to Inverse Kinematic automatically calculates joint positions

What is Inverse Kinematic?
In the previous mission we assigned to the robots all the angles to get a position Inverse Kinematic we put a Tip and a Target and the CoppeliaSim IK Generator calculates all the joint angles automatically.

The target is the point that the robot needs to reach.
 The IK Generator asks for the robot base, the target, and the tip, we can choose if we want to use X,Y,Z, Alpha, Beta, Gamma the coordinates are for the position and the greek letter are for the pose, those are different position doesn´t care about orientation of the target, the position of the tip is recommended to put in the end effector, the IK generator will put or connect the Tip in the target.

![[Pasted image 20260705134118.png]]![[Pasted image 20260705134220.png]]