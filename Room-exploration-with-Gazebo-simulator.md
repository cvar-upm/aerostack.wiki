This project executes a mission (written in Python) with Gazebo simulator while using self localization, mapping and path generation with Lidar, as well as the QR recognizer.

In order to execute this test, perform the following steps:

- Install the Aerostack project called "rooms_exploration_gazebo".

- Change directory to this project:

        $ cd $AEROSTACK_STACK/projects/rooms_exploration_gazebo

- Install the lidar components:

        $ ./lidar_instalation.sh

- Execute the script that launches Gazebo for this project:

        $ ./launcher_gazebo.sh

![rooms_exploration_gazebo.png](https://i.ibb.co/mN3yQj1/basic-lidar-gazebo.png)

- Execute the script that launches the Aerostack components for this project:

        $ ./main_launcher.sh

![main_launcherRVIZ.png](https://i.ibb.co/ZSJtDgS/Selection-027.png)
![main_launcherExecutionViewer.png](https://i.ibb.co/F62Zn4k/Selection-028.png)

- In order to run the mission you have to execute the following command:

        $ rosservice call /drone111/python_based_mission_interpreter_process/start

The following video illustrates how to launch the project:

[ ![Execution](https://img.youtube.com/vi/puppd3dAY_w/0.jpg)](https://youtu.be/puppd3dAY_w)

Here there is a video that shows the correct execution of the mission, with a fixed aerial view and the lidar map:

[ ![Execution Top](https://img.youtube.com/vi/aNAWik9Pwnc/0.jpg)](https://youtu.be/aNAWik9Pwnc)

Here there is a video that shows the correct execution of the mission, with a following view and the lidar map:

[ ![Execution Top](https://img.youtube.com/vi/lQtLpEYXowY/0.jpg)](https://youtu.be/lQtLpEYXowY)