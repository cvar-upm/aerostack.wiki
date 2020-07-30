In this project, there are two drones that inspect the surface of a bridge. 

To execute this project, perform the following steps:

- Execute roscore:

        $ roscore

- Execute the script that launches Gazebo for this project.

        $ ./launcher_gazebo.sh

- Wait until the following window is presented:

[[Files/BridgeInspectionFirstImage]]

- Execute the script that launches the Aerostack components for this project:

        $ ./main_launcher.sh

As a result of this command, a set of windows are presented to monitor the execution of the mission. These windows include:
- Behavior execution viewer
- Belief viewer 
- Image view of the front camera

The mission starts automatically, following the instructions described in the phyton files `configs/mission/mission1.py` and `configs/mission/mission2.py`.

The following video illustrates how to launch the project:

[ ![Launch project](https://i.ibb.co/P6djt0m/1-page-short.png)](https://www.youtube.com/watch?v=mCx1PFb22vg)

The following video shows the image of the front camera of one of the drones:

[ ![interfaces execution](https://i.ibb.co/R2R6Lff/ima.png)](https://www.youtube.com/watch?v=5hp2BpnL5xk)

The following shows the content of belief viewers and behavior viewers during the mission execution:

[ ![interfaces execution](https://i.ibb.co/Vphnn87/page1-3-video.png)](https://www.youtube.com/watch?v=0o5rYh4K2kw))