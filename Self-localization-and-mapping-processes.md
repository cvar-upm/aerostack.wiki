| Process | System | Launcher  |
| :-------| :------- | :-------- |
| Self Localization Selector | Situation awareness |self_localization_selector_process.launch	|

### Option: Self-localization by Aruco visual markers 

Required capability: **Aruco visual markers recognition**

| Process | System | Launcher  |
| :-------| :------- | :-------- |
| Visual markers localizer | Situation awareness |droneVisualMarkersLocalizerROSModule.launch	|
| Obstacle detector visual marks |Situation awareness	|droneObstacleProcessor2dVisualMarksROSModule.launch	|
| Obstacle distance calculator | Situation awareness	|droneObstacleDistanceCalculationROSModule.launch	|
| Self localizer | Situation awareness	|droneEKFStateEstimatorROSModule.launch	|