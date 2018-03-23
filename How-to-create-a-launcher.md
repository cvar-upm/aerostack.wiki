To create a launcher for a particular robotic system, it is necessary to specify in this file the Aerostack processes that are required for this robotic system. Each basic capability (e.g., recognize ArUco visual markers, self-localization, mission planning, etc.) is achieved by a subset of processes. To know the available capabilities and their processes in Aerostack, see the following catalog:

- [[Catalog of Processes]] 

To configure the launcher, select the .sh file that corresponds to an architecture similar to the architecture that you want to to create. Copy the selected file into a new .sh file. Edit the content of the new .sh file to add or remove processes. For example, to add the process task_based_mission_planner, add a new call to roslaunch such as the following:

```
xfce4-terminal  \
...
--tab --title "Mission Planner" --command "bash -c \"
roslaunch task_based_mission_planner_process task_based_mission_planner_process.launch --wait drone_id_namespace:=drone$NUMID_DRONE drone_id_int:=$NUMID_DRONE my_stack_directory:=${DRONE_STACK};
						exec bash\"" \
...
```
