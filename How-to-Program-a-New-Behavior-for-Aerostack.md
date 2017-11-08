Aerostack includes a behavior-based execution system that helps simplify the configuration of robots' mission plans. Each behavior is implemented as a separate process (see [[how to program a new process for Aerostack]]) that uses the class BehaviorProcess that, in its turn, is subclass of [[the class RobotProcess]].

## Steps to create a new behavior

#### Step 1. Create a new package
The name of the package should be  `behavior_<name>`. As an example, the package for the behavior `TAKE_OFF` is called `behavior_take_off`.

#### Step 2. Edit the files CMakeLists and package.xml

In order to develop a new behavior, the class `BehaviorProcess` must be inherited. To inherit the class in C++, the file `CMakeLists.txt` and `package.xml` must have the following lines:

**File** ***CMakeLists.txt***
```
find_package(catkin REQUIRED
COMPONENTS
roscpp
behavior_process
droneMsgsROS
)

catkin_package(
INCLUDE_DIRS ${BEHAVIOR_TAKE_OFF_INCLUDE_DIR}
CATKIN_DEPENDS
roscpp
behavior_process
droneMsgsROS
)
```

**File** ***package.xml***
```xml
<build_depend>behavior_process</build_depend>
<build_depend>droneMsgsROS</build_depend>

<run_depend>behavior_process</run_depend>
<run_depend>droneMsgsROS</run_depend>
```

#### Step 3. Create the header and implementation files

To use the class BehaviorProcess the header file needs to have the following structure:

```c++
class BehaviorTakeOff : public BehaviorProcess
{
...
};
```

Then, the following functions should be implemented:

```c++
private: //BehaviorProcess
void ownSetUp();
void ownStart();
void ownRun();
void ownStop();
std::tuple<bool, std::string> ownCheckSituation();
```
These functions give a behavior the ability to:

- Prepare the execution (set up)

- Start the execution (start)

- Stop the execution (stop)

- Supervise the execution (run)

- Verify if the behavior can be executed in that situation (check situation)

#### Step 4. Include the behavior in the catalog

The behavior catalog is the file`behavior_catalog.yaml`. The catalog includes information about each behavior to describe how to use it. This information includes the allowable arguments of each behavior, the compatibility with other behaviors, etc.

It is important to include the the information of a new behavior in the catalog in order to be able to check its format and to coordinate its execution with the execution of other behaviors.

There are some important aspects to consider in this file:

- NO tabs should be used. Spaces are used instead (two spaces).

- Capabilities represent a group of processes that need to be activated before the behavior starts.

- Incompatibilities represent inconsistencies among behaviors.

Some examples of the behavior catalog: 
 
- An example of a behavior with no capabilities associated and no incompatibilities is written in the following lines:
```yaml
- behavior: TAKE_OFF
```
- An example of a behavior with no capabilities associated and some incompatibilities is written in the following lines:
```yaml
- behavior: TAKE_OFF
incompatibilities: motion

- behavior: LAND
incompatibilities: motion

behavior_lists:
- name: motion
behaviors:
- TAKE_OFF
- LAND
```

- An example of a behavior with capabilities associated and some incompatibilities is written in the following lines:
```yaml
- behavior: TAKE_OFF
incompatibilities: motion

- behavior: LAND
incompatibilities: motion

- behavior: GO_TO_POINT
capabilities: TRAJECTORY

behavior_lists:
- name: motion
behaviors:
- TAKE_OFF
- LAND

capability_descriptors:
- capability: TRAJECTORY
process_sequence: [droneTrajectoryController]
```
**NOTE:** Every process written inside the tag process_sequence should be the name of the service that starts the process. For example, for the process `droneTrajectoryController`, the service `/droneX/droneTrajectoryController/start` has to be called. So, inside the catalog you don't have to write the whole path.

#### Step 5. Launch the behavior
After the behavior is described inside the catalog (and the process is added to the launchers), to activate a behavior it just need to be called using the service `activate_behavior`. An example is:
```bash
rosservice call /drone1/activate_behavior "behavior:            
name: 'TAKE_OFF'   
arguments: ''"   
```

One important point is the name of the behavior, it needs to be the same as the one written in the catalog and without the `behavior_`.

## Example behaviors

The following lines represents the definition file and the implementation file of a behavior.

header file:
```c++
#ifndef TAKE_OFF_H
#define TAKE_OFF_H

//System
#include <string>
#include <tuple>
// ROS
#include <ros/ros.h>
#include "std_srvs/Empty.h"
#include <geometry_msgs/Vector3Stamped.h>

// Aerostack msgs
#include <droneMsgsROS/BehaviorEvent.h>
#include <droneMsgsROS/dronePose.h>
#include <droneMsgsROS/droneCommand.h>
#include <droneMsgsROS/setInitDroneYaw_srv_type.h>
#include<droneMsgsROS/ConsultBelief.h>
//Aerostack libraries
#include <behavior_process.h>


class BehaviorTakeOff:public BehaviorProcess
{
//Constructor
public:
BehaviorTakeOff();
~BehaviorTakeOff();

private:
ros::NodeHandle node_handle;

//Congfig variables
std::string drone_id;
std::string drone_id_namespace;
std::string my_stack_directory;
std::string behavior_name_str;
std::string estimated_pose_str;
std::string controllers_str;
std::string rotation_angles_str;
std::string initialize_yaw_str;
std::string execute_query_srv;

//Subscriber---
ros::Subscriber estimated_pose_sub;
ros::Subscriber rotation_angles_sub;
ros::Publisher controllers_pub;
ros::ServiceClient initialize_yaw_cli;
ros::ServiceClient query_client;
//Message
droneMsgsROS::dronePose estimated_pose_msg;
droneMsgsROS::dronePose static_pose;
geometry_msgs::Vector3Stamped rotation_angles_msg;
//Timer staticity_timer;
bool first_position;
bool is_finished;
private: //BehaviorProcess
void ownSetUp();
void ownStart();
void ownRun();
void ownStop();
std::tuple<bool, std::string> ownCheckSituation();

private:
void endingImplementation();
bool monitor();

public: //Callbacks
void estimatedPoseCallBack(const droneMsgsROS::dronePose&);
void rotationAnglesCallback(const geometry_msgs::Vector3Stamped&);
};


#endif
```


And for the implementation file:
```c++
#include "../include/behavior_take_off.h"

BehaviorTakeOff::BehaviorTakeOff() : BehaviorProcess()
{

}

BehaviorTakeOff::~BehaviorTakeOff()
{

}


void BehaviorTakeOff::ownSetUp()
{
node_handle.param<std::string>("drone_id", drone_id, "1");
node_handle.param<std::string>("drone_id_namespace", drone_id_namespace, "drone"+drone_id);
node_handle.param<std::string>("my_stack_directory", my_stack_directory,
"~/workspace/ros/quadrotor_stack_catkin/src/quadrotor_stack");

estimated_pose_str = "estimated_pose";
node_handle.param<std::string>("controllers_topic", controllers_str, "command/high_level");
node_handle.param<std::string>("rotation_angles_topic", rotation_angles_str, "rotation_angles");
node_handle.param<std::string>("initialize_yaw_srv", initialize_yaw_str, "droneOdometryStateEstimator/setInitDroneYaw");
node_handle.param<std::string>("consult_belief",execute_query_srv,"consult_belief");
}

void BehaviorTakeOff::ownStart()
{
/*Initialize topics*/
estimated_pose_sub = node_handle.subscribe(estimated_pose_str, 1000, &BehaviorTakeOff::estimatedPoseCallBack, this);
rotation_angles_sub = node_handle.subscribe(rotation_angles_str, 1000, &BehaviorTakeOff::rotationAnglesCallback, this);
controllers_pub = node_handle.advertise<droneMsgsROS::droneCommand>(controllers_str, 1, true);
initialize_yaw_cli = node_handle.serviceClient<droneMsgsROS::setInitDroneYaw_srv_type>(initialize_yaw_str);
query_client = node_handle.serviceClient <droneMsgsROS::ConsultBelief> (execute_query_srv);

/*behavior implementation*/
std_msgs::Header header;
header.frame_id = "behavior_take_off";

droneMsgsROS::droneCommand msg;
msg.header = header;
msg.command = droneMsgsROS::droneCommand::TAKE_OFF;
controllers_pub.publish(msg);
estimated_pose_msg.z = 0;
first_position = false;
is_finished = false;
}

void BehaviorTakeOff::ownRun()
{
if(!is_finished){
monitor();
}
}

//ownRun
void BehaviorTakeOff::ownStop()
{
std::cout << "ownStop" << std::endl;
std_msgs::Header header;
header.frame_id = "behavior_land";

droneMsgsROS::droneCommand msg;
msg.header = header;
msg.command = droneMsgsROS::droneCommand::HOVER;
controllers_pub.publish(msg);

estimated_pose_sub.shutdown();
rotation_angles_sub.shutdown();
controllers_pub.shutdown();
initialize_yaw_cli.shutdown();
}

std::tuple<bool,std::string> BehaviorTakeOff::ownCheckSituation()
{
droneMsgsROS::ConsultBelief query_service;
std::ostringstream capturador;
capturador << "battery_level(self,LOW)";
std::string query(capturador.str());
query_service.request.query = query;
query_client.call(query_service);
if(query_service.response.success)
{
return std::make_tuple(false,"Error: Battery low, unable to perform action");
}
std::ostringstream capturador2;
capturador2<<"flight_state(self,FLYING)";
std::string query2(capturador2.str());
query_service.request.query = query2;
query_client.call(query_service);
if(query_service.response.success)
{
return std::make_tuple(false,"Error: Already flying");
}

return std::make_tuple(true,"");
}

//Private functions
bool BehaviorTakeOff::monitor()
{
double precision_take_off = 0.1;

//Check achievement
if(std::abs(std::abs(estimated_pose_msg.z) - 0.7) < precision_take_off){
BehaviorProcess::setFinishEvent(droneMsgsROS::BehaviorEvent::GOAL_ACHIEVED);
BehaviorProcess::setFinishConditionSatisfied(true);
endingImplementation();
is_finished = true;
return true;
}

//Check timeout
if(timerIsFinished()){
BehaviorProcess::setFinishEvent(droneMsgsROS::BehaviorEvent::TIME_OUT);
BehaviorProcess::setFinishConditionSatisfied(true);
endingImplementation();
is_finished = true;
return true;
}
return false;
}

void BehaviorTakeOff::endingImplementation()
{
droneMsgsROS::setInitDroneYaw_srv_type init_yaw_msg;
init_yaw_msg.request.yaw_droneLMrT_telemetry_rad = (rotation_angles_msg.vector.z)*(M_PI/180.0);
initialize_yaw_cli.call(init_yaw_msg);

droneMsgsROS::droneCommand msg;
msg.command = droneMsgsROS::droneCommand::HOVER;
controllers_pub.publish(msg);
}

//Custom topic Callbacks
void BehaviorTakeOff::estimatedPoseCallBack(const droneMsgsROS::dronePose& message){
if(!first_position)
static_pose = message;
estimated_pose_msg = message;
}

void BehaviorTakeOff::rotationAnglesCallback(const geometry_msgs::Vector3Stamped& message){
rotation_angles_msg = message;
}
```
Finally, the main file should look like the one below:

```c++
#include "../include/behavior_take_off.h"

int main(int argc, char** argv){
ros::init(argc, argv, ros::this_node::getName());

std::cout << ros::this_node::getName() << std::endl;

BehaviorTakeOff behavior;
behavior.setUp();
ros::Rate rate(10);
while(ros::ok()){
behavior.run();
ros::spinOnce();
rate.sleep();
}
return 0;
}
```