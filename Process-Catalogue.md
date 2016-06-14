
This catalogue shows the available processes provided by Aerostack organized according to their functionalities. The catalogue shows the launcher and the system corresponding to each process.

#### Functionality: Interface with an Aerial Platform

**Option: ARDrone**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Hardware interface	|	Drivers platform	|	driverParrotARDroneROSModule	|

> NOTE: Other aerial platforms not described here can also be used with Aerostack (e.g., Asctec Pelican, Bebop, etc.).

**Option: RViz-Based Simulator**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Simulation system	|	Simulator	|	SimulatorRvizROSModule	|


#### Functionality: Recognize ArUco Visual Markers

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Feature extraction	|	Aruco eye	  |	droneArucoEyeROSModule  	|

#### Functionality: Self-localize

**Option: Self-localize by Visual Markers**

Required functionalities: **Recognize ArUco Visual Markers**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Situation awareness	|	Visual markers localizer	|	droneVisualMarkersLocalizerROSModule	|
|	Situation awareness |	Obstacle detector visual marks	|droneObstacleProcessor2dVisualMarksROSModule	|
|	Situation awareness  |	Obstacle distance calculator	|	droneObstacleDistanceCalculationROSModule	|
|	Situation awareness  |	Self localizer	|	droneEKFStateEstimatorROSModule	|

#### Functionality: Control Trajectory

Required functionalities: **Self-localize**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Motor system	|	Basic actions controller |	droneMidLevelAutopilotROSModule	|
|	Motor system	|	Trajectory controller	|	droneTrajectoryControllerROSModule	|

#### Functionality: Follow Image

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
| Feature extraction | Tracker eye | droneTrackerEyeROSModule	|
| Motor system | Visual servoing control | DroneIBVSControllerROSModule	|
| Motor system  | OpenTLD translator | droneOpenTLDTranslatorROSModule	|

> **IMPORTANT:** To activate this functionality for the AR Drone it is necessary to copy the files `ardrone_camera_bottom.yaml` and `ardrone_camera_front.yaml` (which are in the configs folder) to the folder `.ros/camera_info/` (in the home folder).

#### Functionality: Avoid Obstacles

Required functionalities: **Control Trajectory**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Planning system	|	Trajectory planner	|	droneTrajectoryPlanner2dROSModule	|
|	Planning system	|	Yaw commander	|	droneYawCommanderROSModule	|

#### Functionality: Execute Actions

Required functionalities: **Avoid Obstacles**, **Follow Image**

**Option: Simple Actions**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Executive system	|	Manager of actions	|	droneManagerOfActionsROSModule	|

**Option: Advanced Actions**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Executive system	|	Behavior manager	|	behavior_manager_process	|
|	Executive system	|	Manager of actions	|	droneManagerOfActionsROSModule	|
|	Supervision system|	Action monitor	|	action_monitor_process	|

#### Functionality: Mission Planning

**Option: Mission Schedule Processor**

Required functionalities: **Execute actions (Option Simple Actions)**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Planning system	|	Mission planner	|	droneMissionSheduleProcessorROSModule	|

**Option: Task-based Mission Planning**

Required functionalities: **Execute actions (Option Advanced Actions)**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Planning system	|	Mission planner	| task_based_mission_planner_process	|
|	Planning system	|	Action specialist	|	action_specialist_process	|

#### Functionality: User Interface of Ground Control Station

**Option: Alphanumeric User Interface**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Ground control system	|	Graphical User Interface	|	droneInterface_jp_ROSModule	|

**Option: Graphical User Interface**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Ground control system	|	Graphical User Interface	|	human_machine_interface_process	|

**Option: Natural User Interface: Speech**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Ground control station | Speech module	|	droneSpeechROSModule	|
|	Ground control station 	|	Sound module	|	droneSoundROSModule	|

**Option: Natural User Interface: Leap Motion**

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Ground control station 	|	Leap motion	|	droneLeapMotionDroneControlUserInterfaceROSModule	|

#### Functionality: Swarm Coordination

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Communication system	|	Communication manager	|	droneCommunicationManagerROSModule	|

#### Functionality: Process Monitoring (Required for All Functionalities)

| System |  Process | Launcher  |
| :-------| :------- | :-------- |
|	Supervision system  |	Process monitor	|	process_monitor_process	|