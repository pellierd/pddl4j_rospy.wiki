# Messages and services of PDDL4J ROSPY

PDDL4J ROSPY provides the two ROS communication interfaces : topics and services.
If you are not familiar with these interfaces see [this link](http://wiki.ros.org/ROS/Tutorials/CreatingMsgAndSrv).

## Messages in PDDL4J ROSPY

To use PDDL4J ROSPY asynchronously, you need to Publish on the domain_problem_from_controller_topic topic and Subscribe to the  plan_from_pddl4j_topic topic.

### Publish on the topic

Asking the node to solve a problem is made by publishing a message on the domain_problem_from_controller_topic topic. The structure of the message must be : **problemDirectory__problemName**.
* problemDirectory can be a directory in [pddl/problems](https://github.com/pellierd/pddl4j_rospy/tree/devel/pddl/problems) (for exemple : "barman") or an absolute path to any domain.pddl file.
* problemName can be a .pddl problem file in [pddl/problems/problemDirectory](https://github.com/pellierd/pddl4j_rospy/tree/devel/pddl/problems/barman) (for exemple : "mojito") or an absolute path to any problem.pddl file.

### Subscribe to the topic

To get the answer from the Planner, you need to subscribe to the plan_from_pddl4j_topic topic.
The answer is a string message structured like : **PathToThePlanAsJsonFile___problemResolved___pathToTheDomainFile/NameOfTheExempleDirectory___pathToTheProblemFile/NameOfTheExempleProblem___SerializedVersionOfThePlanAsAnObject___OperationStatus**.
* PathToThePlanAsJsonFile : The path to the plan described in a json file.
* problemResolved : True/False 
* pathToTheDomainFile/NameOfTheExempleDirectory : Path to the domain.pddl file used to solve the problem
* pathToTheProblemFile/NameOfTheExempleProblem : Path to the problem.pddl file
* SerializedVersionOfThePlanAsAnObject : Serialized representation of the plan as a Python object. (to deserialize it check [How to get the plan as a Python object](https://github.com/pellierd/pddl4j_rospy/wiki/How-to-get-the-plan-as-a-Python-object)
* OperationStatus : The status of the operation (for now Ok or fileNotFound)

## Services in PDDL4J ROSPY

To use PDDL4J ROSPY synchronously, you need to ask the serverDomainNameProblem server with a **RequestPlannerPlanification.srv** structure. 

This structure is described in the [srv/RequestPlannerPlanification.srv](https://github.com/pellierd/pddl4j_rospy/blob/devel/srv/RequestPlannerPlanification.srv) file.

It is the same as the topic message : the two arguments are problemDirectory and problemName and the returned value, named data is structured just like the plan_from_pddl4j_topic message.
