# How to install PDDL4J ROSPY ?

Now that we have a working catkin environment and the PDDL4J library built, we need to install the ROS implementation PDDL4J ROSPY.

## Cloning the project

First you need to clone this repository in you catkin directory:
> cd ~/my_catkin_directory/src

> git clone https://github.com/pellierd/pddl4j_rospy/

## Setup the PDDL4J ROSPY node

When catkin is ready, run the setupPlanner.py file to configure the node.
This script write in a configuration file all the paths it needs to work properly then it checks if PDDL4J is installed and built finally it makes the catkin environment.
> cd ~/my_catkin_directory/src/pddl4j_rospy

> ./setupPlanner.py


Now that PDDL4J ROPSY is installed, let's launch it :+1: : https://github.com/pellierd/pddl4j_rospy/wiki/How-to-run-PDDL4J-ROSPY