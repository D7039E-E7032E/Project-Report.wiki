### Control

#### Introduction

The robot needs to be able to navigate unknown environments, a robust and reliable control system is needed to achieve this. This report is about the structure of this system.

Note that this control system is currently being developed and changes may occur!

#### The System

The control system is divided into four parts as seen in the figure below.

<img src="https://github.com/D7039E-E7032E/Project-Report/blob/874e54601e3a9cc7c0e0aa5b00d96170b92fe452/images/ControlP.svg" alt="ControlP" style="zoom:80%;" />

This figure demonstrate the four different parts of the control system and how they depend on each other.  Each component will control the parts beneath. Higher system takes long term decisions but are less detailed in how they should be executed. While lower system takes short term, but more detailed decisions.

#### Robot

This part is the robot witch is being control. It's the actuators and sensors of the robots and the system thats is being regulated by the path follower.

#### Path Follower

<img src="https://github.com/D7039E-E7032E/Project-Report/blob/874e54601e3a9cc7c0e0aa5b00d96170b92fe452/images/paf.svg" alt="paf" style="zoom: 33%;" />

The robot will navigating by generating a path that it should follow to avoid obstacles and reach it's destination. The purpose of this control is to steer the robot so it follow this path.

##### Method

The control makes the car follow the line by steering the robot such that the point P in figure 1 is always above the path. The control system will achieve this by changing speed relation between the wheels on the robot, making it turn.

<figure>
    <img src="https://github.com/D7039E-E7032E/Project-Report/blob/fc1c1424542d7d816bf94292356d8a6f613ad361/RobotRouteFolowC.svg">
   Figure 1
</figure>

##### System 

To simplify the system, some assumptions were made. Because the robot is equipped with strong motors and wheels with good grip, the assumption was made that the robot will not lose it's grip. The system is also assumed to have a near perfect step response. With these assumption the system will be static, only changing when moved by actuator.

![systeI](https://github.com/D7039E-E7032E/Project-Report/blob/fc1c1424542d7d816bf94292356d8a6f613ad361/systeI.svg) Figure 2

By making the final assumption that the target point T, in figure 2, is stationary then we can introduce a new variable d as in equation 1.

![Asume](https://github.com/D7039E-E7032E/Project-Report/blob/fc1c1424542d7d816bf94292356d8a6f613ad361/Asume.svg) Equation 1

Then the system can be represented in a state space model seen in equation 2, where Wmax is the maximum rotation speed of the robot.

![system](https://github.com/D7039E-E7032E/Project-Report/blob/fc1c1424542d7d816bf94292356d8a6f613ad361/system.svg) Equation 2

##### Control rule

Because the system is of first order, by using the assumptions from previous section, the optimal controller will be a P controller, as seen in equation 3.

![rule](https://github.com/D7039E-E7032E/Project-Report/blob/fc1c1424542d7d816bf94292356d8a6f613ad361/controlrool.svg) Equation 3

the variable p, in equation 3, will be chosen in simulations for optimal performance.

#### Local Navigator

<img src="https://github.com/D7039E-E7032E/Project-Report/blob/874e54601e3a9cc7c0e0aa5b00d96170b92fe452/images/locNav.svg" style="zoom: 1%;" />

The local navigator's purpose is to navigate the local environment, as the name implies. It avoids obstacles and keeping an optimal distance to walls to give optimal scanning quality. It will drive towards the direction given by the layout navigator.

#### Layout Navigator

<img src="https://github.com/D7039E-E7032E/Project-Report/blob/874e54601e3a9cc7c0e0aa5b00d96170b92fe452/images/LayNav.svg" style="zoom:3%;" />

The purpose of the layout navigator is to find in which direction the robot should go to reach its goal. The goal is a point either randomly selected, when operating in random exploration mode, or a manually chosen. It will use information from the global map, a map of the combined scans from all robots, to determine a path.  It will also communicate with other robots so that they take different paths towards the same goal. This to ensure that the exploration is as efficient as possible.