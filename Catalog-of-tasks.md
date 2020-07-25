This catalog shows the available tasks that can be used in a mission. They are provided by robot behaviors of Aerostack. They are presented according to different categories: 


- [Motion tasks:](#motion-tasks)
  * [TAKE_OFF](#task-take_off)
  * [LAND](#task-land)   
  * [WAIT](#task-wait)  
  * [HOVER](#task-hover)
  * [MOVE_VERTICAL](#task-move_vertical)
  * [MOVE_AT_SPEED](#task-move_at_speed)
  * [ROTATE](#task-rotate)
  * [FOLLOW_PATH](#task-follow-path)
- [Navigation behaviors:](#navigation-behaviors)
  * [GENERATE_PATH_WITH_OCCUPANCY_GRID](#behavior-generate_path_with_occupancy_grid)
  * [GO_TO_POINT_WITH_OCCUPANCY_GRID](#behavior-go_to_point_with_occupancy_grid)
- [Behaviors for attention control:](#behaviors-for-attention-control)
  * [PAY_ATTENTION_TO_QR_CODE](#behavior-pay_attention_to_qr_code)
  * [PAY_ATTENTION_TO_ROBOT_MESSAGES](#behavior-pay_attention_to_robot_messages)
- [Behaviors for self localization:](#behaviors-for-self-localization)
  * [SELF_LOCALIZE_BY_ODOMETRY](#behavior-self_localize_by_odometry)
  * [SELF_LOCALIZE_AND_MAP_WITH_LIDAR](#behavior-self_localize_and_map_with_lidar)
- [Behaviors for communication:](#behaviors-for-communication)
  * [INFORM_OPERATOR](#behavior-inform_operator)
  * [INFORM_ROBOTS](#behavior-inform_robots)
  * [REQUEST_OPERATOR_ASSISTANCE](#behavior-request_operator_assistance)


It is important to note that there are two types of tasks: 

- **Goal-based tasks**. These tasks are defined to reach a final state (attain a goal). For example, the task TAKE_OFF ends when the drone has reached a certain height. 

- **Recurrent tasks**. These tasks perform an activity recurrently or maintain a desired state (for example, the task PAY_ATTENTION_TO_QR_CODES).

# **Motion tasks**

## Task `TAKE_OFF`

**Description:** The robot takes off vertically from a static surface. This task ends when the robot reaches a default altitude.

**Type:** Goal-based.

## Task `LAND`

**Description:** The robot lands vertically in the current position. 

## Task `WAIT`

**Description:** The robot waits until a certain condition is satisfied (e.g., duration). During this time the running tasks are not stopped.

**Type:** Goal-based.

| Arguments    |   Format  |  Example |  
| :-----------| :---------| :--------|
| duration| number(seconds) | duration: 30 |	

## Task `HOVER`

**Description:** The robot keeps hovering. Hovering is a maneuver in which the robot is maintained in nearly motionless flight over a reference point at a constant altitude and on a constant heading. This task does not avoid moving obstacles. 

**Type:** Recurrent.

## Task `MOVE_VERTICAL`

**Description:** The robot moves vertically a given distance. If the distance is positive, the robot moves upward. If the distance is negative, the robot moves downwards. 

**Type:** Goal-based.

| Arguments    |   Format  |  Example |  
| :-----------| :---------| :--------|
| distance | number (meters)| distance: 1.5|

## Task `MOVE_AT_SPEED`

**Description:** The robot keeps moving at a constant speed in some direction (forward, backward, left,right). If the speed value is not given a default value is considered (the maximum speed). This task does not avoid obstacles. 

**Type:** Recurrent.

| Arguments    |   Format  |  Example |  
| :-----------| :---------| :--------|
| direction |{FORWARD, BACKWARD, LEFT, RIGHT}|direction: FORWARD |			
| speed |number (m/sec)|speed: 0.8|

## Task `ROTATE`

**Description:** The robot rotates left or right a certain number of degrees (angle) on the vertical axis (yaw). The number of degrees can be expressed as an absolute value (argument “angle”) or relative to the robot (argument “relative_angle”).

**Type:** Goal-based.

| Arguments    |   Format  |  Example |  
| :-----------| :---------| :--------|			
| angle |number (degrees)|angle: 90|
| relative_angle |number (degrees)|relative_angle: 90|

## Task `FOLLOW_PATH`

**Description:** The robot tries to follow a path that is defined as a sequence of points. The robot assumes that there are not moving or unknown obstacles. When the parameter yaw has the value path_facing, the drone changes its yaw angle in order to face the next point (this is the value by default). If the parameter yaw is constant, the same yaw angle is maintained during the trajectory.

**Type:** Goal-based. 	

| Parameters    |   Format  |  Example |  
| :-----------| :---------| :--------|
| path: |sequence of 3D points (x,y,z) in meters| path: [ [1.1,1.1,0.7], [2.2,2.2,0.7], [3.3,3.3,2.5] ]|
| yaw: |allowed values {constant, path_facing} | yaw: constant|


# **Navigation tasks**

## Task `CLEAR_OCCUPANCY_GRID`

**Description:** This task clears the map represented as occupancy grid.

**Type:** Goal-based.

## Task `SAVE_OCCUPANCY_GRID`

**Description:** This task saves the map represented as an occupancy grid. Two new files are created: $AEROSTACK_PROJECT/maps/my_map.yaml (with parameters defining the map) and $AEROSTACK_PROJECT/maps/my_map.pgm (map image).

**Type:** Goal-based.

| Arguments    |   Format  |  Example |  
| :-----------| :---------| :--------|
| map_name | string | map_name: "$AEROSTACK_PROJECT/maps/my_map"|

> VERIFICAR QUE EL FORMATO DE ARGUMENTO ES CORRECTO

## Task `GENERATE_PATH`

**Description:** This task generates a path free of obstacles between the current position of the robot and the given destination. The result of this task is stored in the belief memory in the predicates: object(X, path) and path(X, Y), where Y is a list of 3D points. For example: object(32, path), path(32, ((1.1,1.1,0.7), (2.2,2.2,0.7), (3.3,3.3,0.7))). Note that the height value of each point (z value) is a constant value because the path is planned on a horizontal surface.

**Type:** Goal-based.

| Arguments    |   Format  |  Example |  
| :-----------| :---------| :--------|
| destination | Tuple of 3 numbers x, y, z (meters)| destination: [3.3,3.3,3.3]|


# **Tasks for attention control**

## Task `PAY_ATTENTION_TO_QR_CODES`

**Description:** The robot pays attention to QR codes. Each recognized code is stored as a belief with the following format: object(X, qr_code), code(X, Y), visible(X) where X is the object identifier (generated automatically) and Y is the recognized QR code (string). The predicate visible(X) is deleted when the QR code is not observed. We assume that the objects with QR codes are static (they don't move in the environment). We assume that there are not different objects with the same QR code.

**Type:** Recurrent.

## Task `PAY_ATTENTION_TO_ROBOT_MESSAGES`

**Description**: This task pays attention to messages sent by other robots. When the name of the message's receiver is the name of the own robot (or when there are messages from another robot broadcasted to all robots such as its position), the message is added to the belief memory of the own robot.

**Type:** Recurrent

# **Tasks for communication**

## Task `INFORM_OPERATOR`

**Description:** This task presents through a pop-up window a text message that the robot sends to the operator.

[[Files/MessageToOperator.png]]

**Type:** Goal-based.

| Name    |   Format  |  Example |  
| :-----------| :---------| :--------|
| message |String with the message to show|message: "Sensors detect a low level of light intensity in the environment where the aerial robot is flying."|	

## Task `REQUEST_OPERATOR_ASSISTANCE`

**Description:** This task shows a pop-up window with a question for the operator and several options to be selected as the answer. The robot will save the selected answer in the belief memory. For instance, in the example presented below, the predicates saved in the belief memory are: object(7,light), intensity(7, adequate). In this example, the object identifier (number 7) is automatically generated by the task.

[[Files/OperatorAssistanceRequest.png]]

**Type:** Goal-based.

| Name    |   Format  |  Example |  
| :-----------| :---------| :--------|
| question |String with the question for the operator | question: "What is the level of light intensity in the environment where the aerial robot is flying?"|
| predicate |String with the name of the predicate to be saved in the belief memory| predicate: "intensity"|
| object |String with the name of the object to be saved in the belief memory| belief_predicate_name: "light"|
| options | Array of strings with the possible answers to the question| options: ["too_low","adequate","too_high"]|

## Task `INFORM_ROBOTS`

**Description:** This task sends a text message to another robot. The other robot must have activated the task PAY_ATTENTION_TO_ROBOT_MESSAGES. The text message is an alphanumeric string without spaces. If a message is sent by drone110 to the receiver "drone120" and message "found_item_01", the belief memory of drone120 will include the following predicates in its belief memory:

- object(7, drone)
- name(7, drone110)
- object(9, message)
- sender(9, 7)
- content(9, found_item_01) 

**Type:** Goal-based.

| Arguments    |   Format  |  Example | 
| :-----------| :---------| :--------|
|receiver |String with the name of the receiver| receiver: "drone120"|
| message | String with the text of the message | message: "found_item_01"|


## Task `INFORM_POSITION_TO_ROBOTS`

**Description:** This task broadcast the position of the own robots to the rest of robots. The other robots must have activated the task PAY_ATTENTION_TO_ROBOT_MESSAGES to receive this information.
If the position of drone110 is informed to other robots, another robot (like drone120) will include the following predicates in its belief memory:

- object(7, drone)
- name(7, drone110)
- position (7, (0.7, 3.2, 5.4))

**Type:** Recurrent.