# How to run PDDL4J ROSPY

PDDL4J ROSPY is a catkin package with several nodes. If you aren't familiar with ROS nodes see this [page](http://wiki.ros.org/Nodes).

## Launching the Planner node asynchronously

The main node of PDDL4J ROSPY is [Planner](https://github.com/pellierd/pddl4j_rospy/blob/devel/src/script/Planner.py). 

To launch the node, use the rosrun command from the root of the pddl4j_rospy package.

> cd ~/catkin_directory/src/pddl4j_rospy

> rosrun pddl4j_rospy Planner.py

When the node is launched, you can Publish on the domain_problem_from_controller_topic topic and Subscribe to the plan_from_pddl4j_topic topic. We'll see the message structure in the [message structure tutorial]().



