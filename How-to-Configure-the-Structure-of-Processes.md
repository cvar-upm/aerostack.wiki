To configure a specific Aerostack architecture with a particular set of processes, perform the following steps.

Go to the folder that contains the launchers. This folder includes examples of .sh files that launch sets of processes for different architecture configurations:

```
$ cd ${AEROSTACK_STACK}/launchers
```

Copy one of these .sh files to create a new .sh file. Edit the content of the new .sh file to add or remove processes. For example, to add the process task_based_mission_planner, add a new call to roslaunch such as the following:

```
gnome-terminal  \
...
--tab --title "Mission Planner" --command "bash -c \"
roslaunch task_based_mission_planner_process task_based_mission_planner_process.launch --wait drone_id_namespace:=drone$NUMID_DRONE drone_id_int:=$NUMID_DRONE my_stack_directory:=${DRONE_STACK};
						exec bash\"" \
...
```

To know the available processes for Aerostack, see the following catalog:

- [[Process catalog]] 
