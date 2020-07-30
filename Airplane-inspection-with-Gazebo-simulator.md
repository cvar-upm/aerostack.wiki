In order to execute the mission defined in configs/mission/behavior_tree_mission_file.yaml, perform the following steps:

- Execute the script that launches Gazebo for this project:

        $ ./launcher_gazebo.sh

- Wait until the following window is presented:

[[Files/AirplaneInspectionFirstImage.png]]

- Execute the script that launches the Aerostack components for this project:

        $ ./main_launcher.sh

As a result of this command, a set of windows are presented to monitor the execution of the mission. These windows include:
- Behavior execution viewer
- Belief viewers 
- Image view of the front cameras

In order to start the execution of the mission, press the button "start mission" (window behavior tree interpreter).
The following video illustrates how to launch the project:

[ ![Launch](https://i.ibb.co/4SrqBPY/youtubepage1-800.png)](https://youtu.be/xETjawUBR2M)

The following video shows the complete execution with the image of the front camera:

[ ![Using camera](https://i.ibb.co/2d0JHgK/youtubepage2-800.png)](https://youtu.be/nVDlk8b8eyk)

The following video shows the content of belief memory viewer and behavior execution viewer during the mission execution:
  
[ ![Airplane inspection gazebo](https://i.ibb.co/zhwk4jB/youtubepage3-800.png)](https://youtu.be/mPCTLPO-F_A)