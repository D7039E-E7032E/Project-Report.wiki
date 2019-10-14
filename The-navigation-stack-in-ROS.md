# Introduction to the Navigation Stack
The navigation stack in ROS is a 2D navigation stack that uses information from odometry, sensor streams and a goal pose to output safe velocity commands to a mobile base for navigation purposes.
A pre-requisite for using the navigation stack is that the robot is running ROS, has a `tf` transform tree and publish sensor data using the correct ROS message types. The navigation stack also needs to be configured for the shape and dynamics of a robot to perform at a high level.

# Robot Setup
![Navigation Stack Setup (Source: ros.org)](http://wiki.ros.org/navigation/Tutorials/RobotSetup?action=AttachFile&do=get&target=overview_tf_small.png)
The diagram above taken from [ros.org](http://wiki.ros.org/navigation/Tutorials/RobotSetup) shows an overview of how the navigation stack must be configured. The blue components are those that must be implemented by the pathfinding group.

# Transform Configuration




