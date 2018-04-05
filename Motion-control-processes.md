## Capability: Setpoint-based flight control

Required capability: **Self-localization**

| Process | System |  Launcher  |
| :-------| :------- | :-------- |
| Basic actions controller |	Motor system | droneMidLevelAutopilotROSModule.launch	|
| Trajectory controller	| Motor system | droneTrajectoryControllerROSModule.launch	|

## Capability: Vision-based flight control

| Process | System |  Launcher  |
| :-------| :------- | :-------- |
| Tracker eye | Feature extraction | droneTrackerEyeROSModule.launch	|
| Visual servoing control | Motor system | DroneIBVSControllerROSModule.launch	|
| OpenTLD translator | Motor system  | droneOpenTLDTranslatorROSModule.launch	|

Required launchers: 

`${AEROSTACK_STACK}/launchers/ardrone_launch/launch_files/opentld_for_IBVSController.launch`

`${AEROSTACK_STACK}/launchers/ardrone_launch/launch_files/opentld_gui_for_IBVSController.launch`

NOTE: To activate this Feature for the AR Drone it is necessary to copy the files from the config folder:

`ardrone_camera_bottom.yaml`

`ardrone_camera_front.yaml` 

to the folder in the home directory:

`.ros/camera_info/` 