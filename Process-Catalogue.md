
This catalogue shows the available processes provided by Aerostack organized according to their functionalities. The catalogue shows the launcher and the system corresponding to each process.

#### Functionality: Interface with an Aerial Platform

**Option: ARDrone**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
| Hardware interface | Drivers platform	| driverParrotARDroneROSModule.launch |

Required launcher: 

`${AEROSTACK_STACK}/launchers/ardrone_launch/ardrone_indoors.launch`

> NOTE: Other aerial platforms not described here can also be used with Aerostack (e.g., Asctec Pelican, Bebop, etc.).

**Option: RViz-Based Simulator**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Simulation system	|	Simulator	|	SimulatorRvizROSModule.launch	|


#### Functionality: Recognize ArUco Visual Markers

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Feature extraction	|	Aruco eye	  |	droneArucoEyeROSModule.launch  	|

#### Functionality: Self-localize

**Option: Self-localize by Visual Markers**

Required functionalities: **Recognize ArUco Visual Markers**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Situation awareness	|	Visual markers localizer | droneVisualMarkersLocalizerROSModule.launch	|
|	Situation awareness |	Obstacle detector visual marks	|droneObstacleProcessor2dVisualMarksROSModule.launch	|
|	Situation awareness  |	Obstacle distance calculator | droneObstacleDistanceCalculationROSModule.launch	|
| Situation awareness | Self localizer | droneEKFStateEstimatorROSModule.launch	|

#### Functionality: Control Trajectory

Required functionalities: **Self-localize**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Motor system	|	Basic actions controller |	droneMidLevelAutopilotROSModule.launch	|
|	Motor system	|	Trajectory controller	|	droneTrajectoryControllerROSModule.launch	|

#### Functionality: Follow Image

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
| Feature extraction | Tracker eye | droneTrackerEyeROSModule.launch	|
| Motor system | Visual servoing control | DroneIBVSControllerROSModule.launch	|
| Motor system  | OpenTLD translator | droneOpenTLDTranslatorROSModule.launch	|

Required launchers: 

`${AEROSTACK_STACK}/launchers/ardrone_launch/launch_files/opentld_for_IBVSController.launch`

`${AEROSTACK_STACK}/launchers/ardrone_launch/launch_files/opentld_gui_for_IBVSController.launch`

NOTE: To activate this functionality for the AR Drone it is necessary to copy the files from the config folder:

`ardrone_camera_bottom.yaml`

`ardrone_camera_front.yaml` 

to the folder in the home directory:

`.ros/camera_info/` 

#### Functionality: Avoid Obstacles

Required functionalities: **Control Trajectory**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Planning system	|	Trajectory planner	|	droneTrajectoryPlanner2dROSModule.launch	|
|	Planning system	|	Yaw commander	|	droneYawCommanderROSModule.launch	|

#### Functionality: Execute Actions

Required functionalities: **Avoid Obstacles**, **Follow Image**

**Option: Simple Actions**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Executive system	|	Manager of actions	|	droneManagerOfActionsROSModule.launch	|

**Option: Advanced Actions**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Executive system	|	Behavior manager	|	behavior_manager_process.launch	|
|	Executive system	|	Manager of actions	|	droneManagerOfActionsROSModule.launch	|
|	Supervision system|	Action monitor	|	action_monitor_process.launch	|

#### Functionality: Mission Planning

**Option: Mission Schedule Processor**

Required functionalities: **Execute actions (Option Simple Actions)**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Planning system	|	Mission planner	|	droneMissionSheduleProcessorROSModule.launch	|

**Option: Task-based Mission Planning**

Required functionalities: **Execute actions (Option Advanced Actions)**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Planning system	|	Mission planner	| task_based_mission_planner_process.launch	|
|	Planning system	|	Action specialist	|	action_specialist_process.launch	|

#### Functionality: User Interface of Ground Control Station

**Option: Alphanumeric User Interface**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Ground control system	|	Graphical User Interface	|	droneInterface_jp_ROSModule.launch	|

**Option: Graphical User Interface**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Ground control system	|	Graphical User Interface	|	human_machine_interface_process.launch	|

**Option: Natural User Interface: Speech**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Ground control station | Speech module	|	droneSpeechROSModule.launch	|
|	Ground control station 	|	Sound module	|	droneSoundROSModule.launch	|

Required launcher: 

`${AEROSTACK_STACK}/launchers/sound_play.launch`

**Option: Natural User Interface: Leap Motion**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Ground control station 	|	Leap motion	|	droneLeapMotionDroneControlUserInterfaceROSModule.launch	|

#### Functionality: Swarm Coordination

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Communication system	|	Communication manager	|	droneCommunicationManagerROSModule.launch	|

#### Functionality: Process Monitoring (Required for All Functionalities)

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Supervision system  |	Process monitor	|	process_monitor_process.launch	|