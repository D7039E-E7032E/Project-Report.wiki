# About

[Cartographer](https://google-cartographer-ros.readthedocs.io/en/latest/algo_walkthrough.html) is an algorithm/system used to get an representation of the local environment given useful sensor data. For localization and mapping of the local environment, [SLAM](https://en.wikipedia.org/wiki/Simultaneous_localization_and_mapping) is main part. It has an local SLAM and global SLAM where local part is to generate approved sub maps with correct scans(range data) and global part to everything together and creating a global map. Global map can then be used to visual represent the environment it scans. 

# ROS & Cartographer
We highly suggest
**This is bold text**

* Ubuntu 18.04 as operating system. **NOT in Virutal Enviroment**
* ROS Melodic full desktop version

We followed [installation](http://wiki.ros.org/melodic/Installation/Ubuntu) guide to setup ROS.


# Tuning
Here we described how we tuned Cartographer 

