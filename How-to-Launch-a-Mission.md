Go to the folder that contains launchers: 

```
$ cd ${AEROSTACK_STACK}/launchers
```

It includes different pre-configured .sh files that launch the set of processes for different mission types. List the content of this folder to see the existing launchers:

```
$ ls
```

Select the .sh file that corresponds to the mission that you want to launch (you can read the comments of the files to know their mission goals). If you selected the file *simulated_quadrotor.sh*, write the following to launch the mission:

```
$ ./simulated_quadrotor.sh
```