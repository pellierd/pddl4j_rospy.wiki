# How to get the plan as a Python object

When the Planner as resolved the problem it sends a serialized representation of the plan as a Python object.

## How to deserialize the object

The serialization is made using cPickle (https://docs.python.org/2.2/lib/module-cPickle.html), to get the object you need to call the loads(string serializedObject) function : 
```python
import cPickle as pickle
sequentialPlan = pickle.loads(serializedJsonPythonObject)
```

the sequentialPlan is a representation of the [SequentialPlan](https://github.com/pellierd/pddl4j_rospy/blob/devel/src/libs/util/SequentialPlan.py) class.
