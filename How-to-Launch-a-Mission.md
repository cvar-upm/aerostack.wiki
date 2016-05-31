Go to the folder that contains launchers. The sub-folder examples includes different pre-configured .sh files that launch the set of processes for different mission types:

```
$ cd ${AEROSTACK_STACK}/launchers
```

List the content of this folder to see the existing launchers:

```
$ ls examples
```

Select the .sh file that corresponds to the mission that you want to launch (you can read the comments of the files to know their mission goals). If you selected the file *examples/simulated_quadrotor.sh*, write the following to launch the mission:

```
$ ./examples/simulated_quadrotor.sh
```
