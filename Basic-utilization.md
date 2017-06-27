# Basic utilization

A basic utilization of the PDDL4J ROSPY node is available here : [testPlanner](https://github.com/pellierd/pddl4j_rospy/blob/devel/src/tests/testPlannerNode.py)

This test script simply ask the Planner node for the problem [mojito.pddl](https://github.com/pellierd/pddl4j_rospy/blob/devel/pddl/problems/barman/mojito.pddl) in the [barman domain](https://github.com/pellierd/pddl4j_rospy/blob/devel/pddl/problems/barman/domain.pddl) in an asynchronous way. Then it is displaying the actions and the parameters received from the Planner.