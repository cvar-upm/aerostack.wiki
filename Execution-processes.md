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