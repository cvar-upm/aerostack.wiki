The environment of the robot is specified in a series of configuration files which follow XML syntax. To change the configuration follow these steps.

## 1. Copy Example Configuration Files

- Create a new directory for your configs in *$AEROSTACK_STACK/configs/*:

		$ mkdir $AEROSTACK_STACK/configs/drone1
	
- Copy all mission files from one of the example missions (for example *search_in_a_square*):

		$ cp $AEROSTACK_STACK/configs/examples/missions/search_in_a_square/* $AEROSTACK_STACK/configs/drone1/
		
- Copy all vehicle files according to the vehicle you want to use (for example *ardrone*):

		$ cp $AEROSTACK_STACK/configs/examples/vehicles/ardrone/* $AEROSTACK_STACK/configs/drone1/

## 2. Modify the Drone Position and Orientation

You have to modify 2 files, making sure the values are consistent:

- Content of the file *ekf_state_estimator_config.xml*:

```xml
<position>
	<x>4.0</x>
	<y>4.0</y>
	<z>0.0</z>
</position>
<attitude>
	<yaw>0.00</yaw>
	<pitch>0.00</pitch>
	<roll>0.00</roll>
</attitude>
```

- Content of the file *params_localization_obs.txt*:

```xml
<params>
	<x_0>4.0</x_0>
	<y_0>4.0</y_0>
	<z_0>0.0</z_0>
	<yaw_0>0.00</yaw_0>
	<pitch_0>0.00</pitch_0>
	<roll_0>0.00</roll_0>
</params>
```
The tags x, y and z reflect the position (in meters) relative to the map's origin.
The yaw, pitch and roll tags reflect the drone's orientation (in degrees). The value yaw = 0.00 places the drone on the Y axis facing the positive direction and incrementing this value means rotating clockwise.

## 3. Obstacle Positioning

Set obstacles by modifying the following two files:

- In the file *params_localization_obs.xml* you can add poles by defining their 4 faces:

```xml
<params>
<!-- Pole 1 -->
	<Aruco id="45" x="5.0" y="3.8" z="1.3" roll="0" pitch="0" yaw="-90"/>
	<Aruco id="46" x="4.8" y="4.0" z="1.3" roll="0" pitch="0" yaw="180"/>
	<Aruco id="47" x="5.0" y="4.2" z="1.3" roll="0" pitch="0" yaw="90"/>
	<Aruco id="48" x="5.2" y="4.0" z="1.3" roll="0" pitch="0" yaw="0"/>
</params>
```

- Make sure the pole you specified earlier is also defined in the file *obstacle_config.xml*:

```xml
<obstaclesInMap>
	<pole description="Naranja 1">
	<id>40000</id>
	<radius>0.2 0.2</radius>
	<aruco>
		<id aruco_id = "45"/>
		<id aruco_id = "46"/>
		<id aruco_id = "47"/>
		<id aruco_id = "48/>
	</aruco>
	</pole>
</obstaclesInMap>
```

## 4. Changing Map Dimensions

In order to modify the map's dimensions, you need to change 2 files:

- The file *configFile.xml* contains the actual limits of the map, specified by an inferior limit and a size:

```xml
<map>
	<config>
		<initPoint>0.0 -1.0</initPoint>
		<dimensions>9.0 14.0</dimensions>
	</config>
</map>
```
- In the file *obstacle_config.xml* you have to define 4 walls that run along the edges of the map. Make sure they're consistent with the limits you defined earlier:

```xml
<obstaclesInMap>
	<!-- borders (Virtual Obstacles): 10000-19999 -->
	<rectangle description="bottom side">
		<id>10000</id>
		<centerPoint>4.5 -1.5</centerPoint>
		<size>10.0 0.3</size>
		<yawAngle>0.0</yawAngle>
		<virtual description="define a virtual object">1</virtual>
	</rectangle>

	<rectangle description="right side">
		<id>10001</id>
		<centerPoint>9.5 6.0</centerPoint>
		<size>0.3 15.0</size>
		<yawAngle>0.0</yawAngle>
		<virtual description="define a virtual object">1</virtual>
	</rectangle>

	<rectangle description="top side">
		<id>10002</id>
		<centerPoint>4.5 13.5</centerPoint>
		<size>10.0 0.3</size>
		<yawAngle>0.0</yawAngle>
		<virtual description="define a virtual object">1</virtual>
	</rectangle>

	<rectangle description="left side">
		<id>10003</id>
		<centerPoint>-0.5 6.0</centerPoint>
		<size>0.3 15.0</size>
		<yawAngle>0.0</yawAngle>
		<virtual description="define a virtual object">1</virtual>
	</rectangle>
</obstaclesInMap>
```

## 5. Verify the Changes

After the environment is configured correctly, you can verify the changes using the RViz interface that presents a 3D image similar to this:

[[images/RobotEnvironment.png]]
