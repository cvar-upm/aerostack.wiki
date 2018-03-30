
The launcher is a file that specifies the architecture of processes that will be executed for a particular aerial robot system. The available launchers in Aerostack are in the folder `${AEROSTACK_STACK}/launchers`. Next table shows examples of launchers (.sh files) that you can find in this folder and are ready to be used.

| Launcher  |   Description  |  
| :-----------| :--------- | 
| simulated_quadrotor_basic.sh |Architecture of processes for a simulated quadrotor|			
| ardrone_basic.sh |Architecture of processes for AR Drone 2.0|
| ardrone_visual_marker_localization.sh |Architecture of processes for AR Drone 2.0 using visual markers for self-localization|

To create a launcher for new particular robotic system you can consult the following link:

- [[How to create a launcher]]

## Configuration folders

Launchers are associated to configuration folders. In general, launchers use a default folder. For example, the launcher `ardrone_basic.sh` uses the default folder `${AEROSTACK_STACK}/config/drone1`. However, this number can be changed by providing as a first argument of the launcher the desired number of folder.

By convention, the configuration folders are called `droneX`, where X can be a number 0, 1, 2, ..., etc. Each configuration folder includes the configuration files corresponding to a particular aerial platform. For example, the config folder `${AEROSTACK_STACK}/config/drone1` includes configuration files related to AR Drone 2.0. 

The configuration folder also includes files related to the mission plan. Developers can change these files to specify their particular mission plans. For this purpose, developers can either use one of the prefixed folders for a particular robotic system (and a mission plan) or developers can duplicate one of them to use a new folder (e.g., `${AEROSTACK_STACK}/config/drone75` as a copy of `${AEROSTACK_STACK}/config/drone1`).
