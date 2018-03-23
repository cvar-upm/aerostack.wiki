
The launcher is a file that specifies the architecture of processes that will be executed for a particular aerial robot system. The available launchers in Aerostack are in the folder `${AEROSTACK_STACK}/launchers`. Next table shows examples of launchers (.sh files) that you can find in this folder and are ready to be used.

| Launcher  |   Description  |  
| :-----------| :--------- | 
| simulated_quadrotor_basic.sh |Architecture of processes for a simulated quadrotor|			
| ardrone_basic.sh |Architecture of processes for AR Drone 2.0|
| ardrone_visual_marker_localization.sh |Architecture of processes for AR Drone 2.0 using visual markers for self-localization|

## How to adapt the launcher

To adapt a launcher for a particular robotic system, it is necessary to specify in this file the Aerostack processes that are required for this robotic system. Each basic capability (e.g., recognize ArUco visual markers, self-localization, mission planning, etc.) is achieved by a subset of processes. To know the available capabilities and their processes in Aerostack, see the following catalog:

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

## Configuration folders

The configuration details about the aerial platform to be used (e.g., AR Drone 2.0, Bebop 2, Pixhawk, etc) are specified in a set of configuration folders in `${AEROSTACK_STACK}/config`. By convention, the configuration folders are called `droneX`, where X can be an integer number 0,1,2, ..., etc. Each configuration folder includes the configuration files corresponding to a particular aerial platform. For example, the config folder `${AEROSTACK_STACK}/config/drone1` includes configuration files related to AR Drone 2.0. Developers can either use one of this folders for a particular robotic system or they can duplicate one of them to use a new folder (e.g., `${AEROSTACK_STACK}/config/drone75` as a copy of `${AEROSTACK_STACK}/config/drone1`).

Launchers are associated to configuration folders. In general, launchers use a default folder. For example, the launcher `ardrone_basic.sh` uses by default the folder `${AEROSTACK_STACK}/config/drone1`. However, this number can be changed by providing as a first argument of the launcher the desired number of folder. 
