
This catalog shows the available behaviors provided by Aerostack. They are presented according to the following categories: 
- Motion behaviors
- Behaviors for environment understanding

## Motion behaviors

**Behavior** `TAKE_OFF`

The robot takes off vertically from the surface to the normal altitude. If the altitude argument is not given, the robot reaches a default altitude. **Type:** goal-based behavior.

**Behavior** `LAND`

The robot lands vertically in the current position. This behavior assumes that the floor is static. **Type:** goal-based behavior.

**Behavior** `KEEP_HOVERING`

The robot keeps hovering. Hovering is a maneuver in which the robot is maintained in nearly motionless flight over a reference point at a constant altitude and on a constant heading. This behavior does not avoid moving obstacles. **Type:** recurrent behavior.

**Behavior** `KEEP_MOVING`

The robot keeps moving at a constant speed in some direction (forward, backward, left,right). If the speed value is not given a default value is considered. This behavior does not avoid obstacles. **Type:** recurrent behavior.

| Arguments    |   Format  |  Example |  
| :-----------| :---------| :--------|
| DIRECTION |{FORWARD, BACKWARD, LEFT, RIGHT}|DIRECTION: FORWARD |			
| SPEED |number (m/sec)|SPEED: 12|

**Behavior** `ROTATE`

The robot rotates some degrees in a certain axis (yaw). **Type:** goal-based behavior.

| Arguments    |   Format  |  Example |  
| :-----------| :---------| :--------|			
| ANGLE |number (degrees)|ANGLE: 90|
| RELATIVE_ANGLE |number (degrees)|RELATIVE_ANGLE: 90|

**Behavior** `WAIT`

The robot keeps doing the action while waiting for timeout or seeing a certain visual marker or both. **Type:** goal-based behavior.

| Arguments    |   Format  |  Example |  
| :-----------| :---------| :--------|
| TIMEOUT| number(seconds) | TIMEOUT:30 |			
| UNTIL_OBSERVED_VISUAL_MARKER | number (visual marker id)|UNTIL_OBSERVED_VISUAL_MARKER: 1|

**Behavior** `FOLLOW_OBJECT_IMAGE`

The robot follows the image of a moving object, keeping a certain constant distance between the robot and the object. The operator selects the image to follow through the user interface. **Type:** recurrent behavior.

**Action** `GO_TO_POINT`

The vehicle goes to a given poin avoiding obstacles. The trajectory follows horizontal movements in two dimensions (2D). The point can be expressed using absolute coordinates (argument “coordinates”) or coordinates relative to the vehicle (argument “relative coordinates”). **Type:** goal-based behavior.

| Arguments    |   Format  |  Example |  
| :-----------| :---------| :--------|
| COORDINATES |Tuple of 3 numbers x, y, z (meters)|COORDINATES: (1.23, 2, 0.5)|	
| RELATIVE_COORDINATES |Tuple of 3 numbers x, y, z (meters)|RELATIVE_COORDINATES: (1.23, 2, 0.5)|			 


## Behaviors for environment understanding


**Behavior** `PAY_ATTENTION_TO_VISUAL_MARKERS`

The robot pays attention to visual markers. **Type:** recurrent behavior.

**Behavior** `SELF_LOCALIZE_BY_ODOMETRY`

The robot self localizes using odometry. **Type:** recurrent behavior.

**Behavior** `SELF_LOCALIZE_BY_VISUAL_MARKERS`

The robot self localizes using visual markers (ArUco markers). **Type:** recurrent behavior.

**Behavior** `VERIFY`

The robot checks if a condition is satisfied. The result is true if the condition is satisfied. Otherwise, the result is false. **Type:** deliberative behavior.

| Arguments    |   Format  |  Example |  Comments | 
| :-----------| :---------| :--------|:--------|
| MARKER_IS_OBSERVED |integer| MARKER_IS_OBSERVED: 3||			
| HOVERING |Boolean (TRUE/FALSE)|HOVERING: TRUE| Not implemented yet|			 
| OBSTACLE_DISTANCE |number|OBSTACLE_DISTANCE: 0.5| Not implemented yet|	
| VOICE_COMMAND|text|VOICE_COMMAND: "land"| Not implemented yet|

