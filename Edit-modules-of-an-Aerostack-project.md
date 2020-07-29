This page describes the required steps to modify the modules of an Aerostack project.

- Download the installation script file: 

        $ git clone https://github.com/Vision4UAV/aerostack_installer.git ~/temp

- Execute the following script to edit the modules of a project called "my_project" (another project name can be used):
      
        $ ~/temp/edit_project_modules.sh projects/my_project

- Then, a window is presented to select Aerostack modules for this project. The next image shows an example of this window.

[[Files/ProjectModulesEditor.png]]

Some modules can be added or removed by selecting or de-selecting them.

Once the modules have been selected and this window is closed, the required Aerostack modules for the project are downloaded and compiled. 

This application also generates the file `$AEROSTACK_STACK/projects/my_project/project_modules.txt` which includes the list of modules of the project. For example, the module related to PID control is expressed in the following way:

        [submodule "stack/motor_system/quadrotor_pid_controller"]
           path = stack/motor_system/quadrotor_pid_controller
           url = https://bitbucket.org/visionaerialrobotics/quadrotor_pid_controller.git

## Configure the project to use a particular commit of a module

If you want to use a particular branch or commit of a module (instead of using the last commit) you can edit the file  `project_modules.txt` and add a line with the specific head point using the word "HEAD". For example, with the following lines, the selected commit is 825c59c:

        [submodule "stack/motor_system/quadrotor_pid_controller"]
           path = stack/motor_system/quadrotor_pid_controller
           url = https://bitbucket.org/visionaerialrobotics/quadrotor_pid_controller.git
           HEAD = 825c59c