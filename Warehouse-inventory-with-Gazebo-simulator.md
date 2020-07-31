##  Warehouse_inventory_gazebo

This test verifies the correct execution of a mission (written in Python) with Gazebo simulator while using self localization, mapping and path generation with Lidar, as well as the QR recognizer. It can only run in Ubuntu 18 with ROS melodic.

In order to execute this test, perform the following steps:

- Install the Aerostack project called "warehouse_inventory_gazebo".

- Change directory to this project:

        $ cd $AEROSTACK_STACK/projects/warehouse_inventory_gazebo

- Install the components (be sure that you have installed move base and hector slam):

        $ ./lidar_instalation.sh

- Execute the script that launches Gazebo for this project:

        $ ./launcher_gazebo.sh

- Execute the script that launches the Aerostack components for this project:

        $ ./main_launcher.sh

- In order to run the mission you have to execute the following command:

        $ rosservice call /drone111/python_based_mission_interpreter_process/start

Here there is a video that shows the correct execution of the mission:

[ ![Python Mission](https://img.youtube.com/vi/CkS9YU8LGmU/0.jpg)](https://youtu.be/3cBK611bfaA)