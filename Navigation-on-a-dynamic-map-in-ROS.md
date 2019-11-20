# Introduction
Navigating on a known map was quite simple to implement. Navigating on a map that was defined in real-time by using an online node of Cartographer ROS was however more complicated. There was a problem with the hardware over-heating due to the computational intensity of Cartographer ROS.
Another problem was that there was a risk of `move_base` not working with dynamically defined maps.

# The Node of Cartographer ROS
The `cartographer_node` is the node used for online and real-time SLAM.
![RQT graph of the Cartographer ROS node](https://google-cartographer-ros.readthedocs.io/en/latest/_images/nodes_graph_demo_2d.jpg)

## Installation
First, Cartographer ROS had to be installed to the PC. This was done by simply following the tutorial on [Googles wiki](https://google-cartographer-ros.readthedocs.io/en/latest/compilation.html).

## Setup
A new launch file had to be created to make use of the online node of Cartographer ROS. A new LUA script also had to be created to define the configurations of the TB3 robot platform.
When using Cartographer ROS it was recommended to make use of the build tool [ninja](https://ninja-build.org/).

## Implementation

### A setback
The first problem that was discovered for the implementation was that the online node of Cartographer ROS must be service called by another process for Cartographer ROS to deliver a map to exploit. An idea was to use a custom-built node for doing this by using the `actionlib` package for ROS.

It was then discovered that Google who created Cartographer ROS was not using the algorithm on a robot but a human that was carrying around a lidar sensor. This meant that it was not built for the case where robots need the map to navigate with it. Since the cartographer algorithm was used on a local PC and not on the TB3 this caused some issues with the design of the system.

The idea to solve this problem was to use the result of the cartographer algorithm for the global planning and then write a local planner and make it useable in the `move_base` package.

### A turn of events
It was then discovered that this might not be a problem. The global map is not available at runtime but the sub-maps are published to the `/map` topic. These sub-maps are supposed to function together with navigation.

A complete package was created for this purpose.