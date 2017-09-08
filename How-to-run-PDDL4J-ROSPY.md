# How to run PDDL4J ROSPY

PDDL4J ROSPY is a catkin package with several nodes. If you aren't familiar with ROS nodes see this [page](http://wiki.ros.org/Nodes).

## Launching the Planner node asynchronously

The main node of PDDL4J ROSPY is [Planner](https://github.com/pellierd/pddl4j_rospy/blob/master/src/python/Planner.py). 

To launch the node, use the rosrun command from the root of the pddl4j_rospy package.

> cd ~/catkin_directory/src/pddl4j_rospy

> rosrun pddl4j_rospy Planner.py

When the node is launched, you can Publish on the domain_problem_from_controller_topic topic and Subscribe to the plan_from_pddl4j_topic topic. We'll see the message structure in the [message structure tutorial]().

### Basic utilization

A basic utilization of the PDDL4J ROSPY node is available here : [testPlanner](https://github.com/pellierd/pddl4j_rospy/blob/master/src/tests/PDDL4J_rospy_unit_test.py)

This test script simply ask the Planner node for the problem [mojito.pddl](https://github.com/pellierd/pddl4j_rospy/tree/master/pddl/problems/barman/mojito.pddl) in the [barman domain](https://github.com/pellierd/pddl4j_rospy/tree/master/pddl/problems/barman/domain.pddl) in an asynchronous way. Then it is displaying the actions and the parameters received from the Planner.

To run this test script use rosrun : 

> cd ~/catkin_directory/src/pddl4j_rospy

> rosrun pddl4j_rospy testPlannerNodeAsync.py

## Launching the Planner node synchronously

You can initiate the node with his client/server interfaces : 

> cd ~/catkin_directory/src/pddl4j_rospy

> rosrun pddl4j_rospy Planner.py sync

### Basic utilization

There's an [example script](https://github.com/pellierd/pddl4j_rospy/tree/master/src/examples/testPlannerNodeSync.py) in the src/examples directory. To launch it : 

> cd ~/catkin_directory/src/pddl4j_rospy

> rosrun pddl4j_rospy testPlannerNodeSync.py

