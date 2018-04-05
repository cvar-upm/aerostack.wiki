## Capability: Execution engine

Required capabilities: **Path planning**, **Setpoint-based flight control**, **Vision-based flight control**

### Option: Execution of simple actions 

| Process | System |  Launcher  |
| :-------| :------- | :-------- |
|Manager of actions	|Executive system	|	droneManagerOfActionsROSModule.launch	|

### Option: Execution of behaviors 

| Process | System |  Launcher  |
| :-------| :------- | :-------- |
| Behavior coordinator | Executive system |behavior_coordinator_process.launch	|
| Behavior specialist | Executive system |behavior_specialist_process.launch	|
| Resource manager | Executive system |resource_manager_process.launch	|

## Capability: Mission plan interpretation

### Option: Mission schedule processor

Required capabilities: **Execution engine (option simple actions)**

| Process |System |   Launcher  |
| :-------| :------- | :-------- |
| Mission plan interpreter | Planning system | droneMissionSheduleProcessorROSModule.launch	|

### Option: Task-based mission plan interpreter

Required capability: **Belief management**, **Execution engine (option behaviors)**

|  Process | System | Launcher  |
| :-------| :------- | :-------- |
| Mission plan interpreter | Planning system | task_based_mission_planner_process.launch |

### Option: Python-based mission plan interpreter**

Required capability: **Belief management**, **Execution engine (option behaviors)**

|  Process | System | Launcher  |
| :-------| :------- | :-------- |
| Mission plan interpreter | Planning system | python_based_mission_interpreter_process.launch |

