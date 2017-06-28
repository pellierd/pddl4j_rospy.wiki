# Structure of the PDDL4J_ROSPY ROS package

The package is structured following this form :   

***
  
     . /src   
            . /examples 
                     . testPlannerNodeAsync.py
                     . testPlannerNodeSync.py

            . /java   
                     . core-pddl4j.jar

            . /jsonFiles   
                     . plan.json

            . /libs  
                     . core-pddl4j.jar

            . /script   
                     . Planner.py
            . /tests   
                     . PDDL4J_rospy_unit_test.py

    . /srv
            . RequestPlannerPlanification.srv
    . /pddl  
           . /problems
                     . /barman
                           . domain.pddl
                           . problem.pddl
                     . /blocksworld
                           . domain.pddl
                           . problem.pddl
                     . /depots
                           . domain.pddl
                           . problem.pddl
                     . /gripper
                           . domain.pddl
                           . problem.pddl
                     . /logistics
                           . domain.pddl
                           . problem.pddl
 
    . package.xml  
    . LICENSE  
    . CMakelists.txt
    . README.md   
    . setupPlanner.py  



***