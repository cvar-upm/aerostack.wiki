
| System |  Process | Launchers  |
| :-------| :------- | :-------- |
|	Hardware interface	|	Drivers platform	|	driverParrotARDroneROSModule	|
|	Feature extraction	|	Aruco eye	|	droneArucoEyeROSModule  	|
|	Feature extraction	|	Tracker eye	|	droneTrackerEyeROSModule	|
|	Situation awareness	|	Visual markers localizer	|	droneVisualMarkersLocalizerROSModule	|
|	Situation awareness / Environment understanding system	|	Obstacle detector visual marks	|	droneObstacleProcessor2dVisualMarksROSModule	|
|	Situation awareness / Environment understanding	system |	Obstacle distance calculator	|	droneObstacleDistanceCalculationROSModule	|
|	Situation awareness / Self localization and mapping system |	Self localizer	|	droneEKFStateEstimatorROSModule	|
|	Planning system	|	Trajectory planner	|	droneTrajectoryPlanner2dROSModule	|
|	Planning system	|	Yaw commander	|	droneYawCommanderROSModule	|
|	Planning system	|	Mission planner	|	droneMissionSheduleProcessorROSModule, task_based_mission_planner_process	|
|	Planning system	|	Action specialist	|	action_specialist_process	|
|	Executive system	|	Manager of actions	|	droneManagerOfActionsROSModule	|
|	Executive system	|	Behavior manager	|	behavior_manager_process	|
|	Motor system	|	Basic actions controller	|	droneMidLevelAutopilotROSModule	|
|	Motor system	|	Trajectory controller	|	droneTrajectoryControllerROSModule	|
|	Motor system / Visual tracking control system |	Visual servoing controller	|	DroneIBVSControllerROSModule	|
|	Motor system / Visual tracking control system |	OpenTLD translator	|	droneOpenTLDTranslatorROSModule	|
|	Supervision system / Performance monitoring system |	Process monitor	|	process_monitor_process	|
|	Supervision system / Performance monitoring system |	Action monitor	|	action_monitor_process	|
|	Communication system	|	Communication manager	|	droneCommunicationManagerROSModule	|
|	Ground control station / Natural user interface	|	Speech module	|	droneSpeechROSModule	|
|	Ground control station / Natural user interface	|	Sound module	|	droneSoundROSModule	|
|	Ground control station / Natural user interface	|	Leap motion	|	droneLeapMotionDroneControlUserInterfaceROSModule	|
|	Ground control system	|	Graphical User Interface	|	droneInterface_jp_ROSModule, human_machine_interface_process	|
|	Simulation system	|	Simulator	|	SimulatorRvizROSModule	|
