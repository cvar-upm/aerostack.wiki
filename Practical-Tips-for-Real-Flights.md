This section includes a set of practical tips to take into account in real flights.

### Multi-drone flight

In order to avoid drone collissions during the flight, you have to publish manually a message in the missionState topic after the complete initialization of Aerostack.
```bash
rostopic pub -1 /<DRONE_ID>/missionState std_msgs/Bool "data: true"
``` 
You must publish the previous message for each drone you are using. 

### Correct topics for Aruco-based localization

If the flight requires aruco-based positioning, be sure that you use the topics ```ArucoSlam_EstimatedPose``` and ```ArucoSlam_EstimatedSpeeds``` in your launcher, instead of ```EstimatedPose_droneGMR_wrt_GFF``` and ```EstimatedSpeed_droneGMR_wrt_GFF```.

### Collect data about flight

To record the data of the flight you just have to run the following script before starting the mission. 
```bash
#!/bin/bash

OUTFILE=$1
TOPICS="/public_event /rosout /rosout_agg /societyBroadcast /tf"

for i in $*; do
  if [[ "$i" != "$1" ]]; then
    DRONE_ID="drone$i"
    TOPICS="$TOPICS /$DRONE_ID/ArucoSlam_EstimatedPose   /$DRONE_ID/ArucoSlam_EstimatedPose_v2   /$DRONE_ID/ArucoSlam_EstimatedSpeeds   /$DRONE_ID/ArucoSlam_LandarmkList   /$DRONE_ID/EstimatedPose_droneGMR_wrt_GFF   /$DRONE_ID/EstimatedPose_iRobotGMR_wrt_droneGMR   /$DRONE_ID/EstimatedSpeed_droneGMR_wrt_GFF   /$DRONE_ID/SOEstimatedPose   /$DRONE_ID/SOEstimatedSpeeds   /$DRONE_ID/altitude   /$DRONE_ID/approved_action     /$DRONE_ID/ardrone/image_raw/compressed     /$DRONE_ID/ardrone/imu   /$DRONE_ID/ardrone/land   /$DRONE_ID/ardrone/mag   /$DRONE_ID/ardrone/navdata   /$DRONE_ID/ardrone/odometry   /$DRONE_ID/ardrone/reset   /$DRONE_ID/ardrone/takeoff   /$DRONE_ID/arucoObservation   /$DRONE_ID/aruco_eye/aruco_observation     /$DRONE_ID/aruco_eye/aruco_observation_image/image_raw/compressed     /$DRONE_ID/battery     /$DRONE_ID/camera/front/image_raw/compressed     /$DRONE_ID/cmd_vel   /$DRONE_ID/command/dAltitude   /$DRONE_ID/command/dYaw   /$DRONE_ID/command/high_level   /$DRONE_ID/command/pitch_roll   /$DRONE_ID/command_PBVS/Altitude   /$DRONE_ID/completed_action   /$DRONE_ID/completed_mission   /$DRONE_ID/controller_image_features   /$DRONE_ID/controller_image_features_feedback   /$DRONE_ID/current_task   /$DRONE_ID/distanceToObstacles   /$DRONE_ID/droneControllerYawRefCommand   /$DRONE_ID/droneManagerStateDoContinue   /$DRONE_ID/droneManagerStatus   /$DRONE_ID/droneMissionHLCommandAck   /$DRONE_ID/droneMissionPlannerCommand   /$DRONE_ID/droneMissionPoint   /$DRONE_ID/dronePointToLook   /$DRONE_ID/dronePositionRefs   /$DRONE_ID/droneSpeedsRefs   /$DRONE_ID/droneTrajectoryAbsRefCommand   /$DRONE_ID/droneTrajectoryController/controlMode   /$DRONE_ID/droneTrajectoryRefCommand   /$DRONE_ID/droneYawToLook   /$DRONE_ID/eventString   /$DRONE_ID/event   /$DRONE_ID/get_bounding_box   /$DRONE_ID/ground_speed   /$DRONE_ID/imu   /$DRONE_ID/initiated_action   /$DRONE_ID/isInTheSystem   /$DRONE_ID/is_object_on_frame   /$DRONE_ID/magnetometer   /$DRONE_ID/missionState   /$DRONE_ID/obstacles   /$DRONE_ID/pointToLook   /$DRONE_ID/pressure   /$DRONE_ID/process_alive_signal   /$DRONE_ID/process_error   /$DRONE_ID/process_error_unified_notification   /$DRONE_ID/processes_performance   /$DRONE_ID/requested_action   /$DRONE_ID/rotation_angles   /$DRONE_ID/self_detected_process_error   /$DRONE_ID/skills_list   /$DRONE_ID/societyPose   /$DRONE_ID/status   /$DRONE_ID/temperature   /$DRONE_ID/tracking_object   /$DRONE_ID/trajectoryControllerPositionReferencesRebroadcast   /$DRONE_ID/trajectoryControllerSpeedReferencesRebroadcast   /$DRONE_ID/trajectoryControllerTrajectoryReferencesRebroadcast   /$DRONE_ID/wifiIsOk"
  fi
done

rosbag record -O $OUTFILE $TOPICS
```
Run the script like this:
```bash
./rosbag-multidrone.sh outfile.bag <DRONE_ID_1> <DRONE_ID_2> ... <DRONE_ID_N>
```
Where DRONE_ID is the number id of the drone.