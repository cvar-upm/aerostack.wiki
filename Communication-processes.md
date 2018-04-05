## Capability: User interface of ground control station

### Option: Shell user interface

| Process | System |  Launcher  |
| :-------| :------- | :-------- |
| Shell User Interface | Ground control system | droneInterface_jp_ROSModule.launch	|

### Option: Graphical User Interface

| Process | System |  Launcher  |
| :-------| :------- | :-------- |
| Graphical User Interface |Ground control system	| graphical_user_interface gui.launch	|
| HUD |Ground control system	| first_view.launch	|

### Option: Speech-based communication

| Process | System |  Launcher  |
| :-------| :------- | :-------- |
| Speech module	|Ground control station | droneSpeechROSModule.launch	|
| Sound module	| Ground control station | droneSoundROSModule.launch	|

Required launcher: 

`${AEROSTACK_STACK}/launchers/sound_play.launch`

### Option: Communication with leap motion

| Process | System |  Launcher  |
| :-------| :------- | :-------- |
|		Leap motion	|Ground control station 	|	droneLeapMotionDroneControlUserInterfaceROSModule.launch	|

## Capability: Swarm Coordination

| Process | System |  Launcher  |
| :-------| :------- | :-------- |
| Communication manager	| Communication system	| droneCommunicationManagerROSModule.launch	|