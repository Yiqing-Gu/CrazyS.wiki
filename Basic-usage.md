### 1. A simple start

Launching the simulation is quite simple, so as customizing it: it is enough to run in a terminal the command

```console
$ roslaunch rotors_gazebo crazyflie2_hovering_example.launch
```

> **Note** The first run of gazebo might take considerably long, as it will download some models from an online database. To avoid any problems when starting the simulation for the first time, you may run the `gazebo` command in the terminal line.

By default the state estimator is disabled since on-board Crazyflie's sensors are replaced by the odometry one. For running the simulation by taking into account the Crazyflie's IMU and the complementary filter, it is enough to give a command that turns on the flag `enable state estimator`:

```console
$ roslaunch rotors_gazebo crazyflie2_hovering_example.launch enable_state_estimator:=true
```

***

### 2. Working theory

The visual outcome will see the nano-quadcopter taking off after 5s (time after which the hovering example node publishes the trajectory to follow) and flying one meter above the ground, at the same time keeping near to zero the position components along x and y-axis.

The whole process is the following: the desired trajectory coordinates (x_r, y_r, z_r and \psi_r) are published by the `hovering_example` node on the topic `command/trajectory`, to whom the `position_controller` node (i.e., the Crazyflie controller) is subscribed. The drone state (`odometry_sensor1/odometry` topic) and the references are used to run the control strategy designed for the position tracking. The outputs of the control algorithm consist into the actuation commands (\omega_1, \omega_2, \omega_3 and \omega_4) sent to Gazebo (`command/motor_speed`) for the physical simulation and the corresponding graphical rendering, so to visually update the aircraft position and orientation. When the state estimator is turned off, the drone orientation (\phi_k, \theta_k and \psi_k) and angular velocities (p_k, q_k and r_k) published on the topic odometry are replaced by the ideal values coming from the odometry sensor.

***

### 3. Something more...

There are some basic launch files where you can load the different multicopters with additional sensors. They can all be found in `~/catkin_ws/src/CrazyS/rotors_gazebo/launch`. Such scenarios are better explained in the [RotorS](https://github.com/ethz-asl/rotors_simulator) repository.

The `world_name` argument looks for a `.world` file with a corresponding name in `~/catkin_ws/src/CrazyS/rotors_gazebo/worlds`. By default, all launch files, with the exception of those that have the world name explicitly included in the file name, use the empty world described in `basic.world`.

Using the `csvFilesStoring` variable is possible to enable (true) or disable (false) the data storage. The log files are saved in the home directory (the path can be easily changed modifying the `position_controller.cpp` file). The recording time can be set via the `csvFilesStoringTime` while the user account can be set via the `user_account` variable. Of course, the log features can be used with and without the complementary filter.

```console
$ roslaunch rotors_gazebo crazyflie2_hovering_example.launch csvFilesStoring:=true
```

An alternative controller is available on the repository. For running the simulation by using the Internal Model Control as described in [#27](https://github.com/gsilano/CrazyS/issues/27), [#28](https://github.com/gsilano/CrazyS/issues/28), [#29](https://github.com/gsilano/CrazyS/issues/29), and [#48](https://github.com/gsilano/CrazyS/issues/48) simply run

```console
$ roslaunch rotors_gazebo crazyflie2_internal_model_controller.launch
```

or

```console
$ roslaunch rotors_gazebo crazyflie2_internal_model_controller_vi_sensor.launch
```

while a simple swarm example is available at

```console
$ roslaunch rotors_gazebo crazyflie2_swarm_hovering_example.launch
```

> **Note** There is also a draft of the Mellinger's controller implementation in the package. This is a NOT WORKING example. As soon as the problems are resolved, a working version will be made available.

The package also provides a launch file for piloting the Crazyflie using a PC joystick. To run the simulation simple copy and paste the command in the following in a terminal window

```console
$ roslaunch rotors_gazebo crazyflie2_with_joy.launch
```

> **Note** As explained in [#90](https://github.com/gsilano/CrazyS/issues/90), the recent updates in the xacro file format may break the simulation. To avoid these issue, simply downgrade the version of `xacro` to the 1.13.3 version. Remove `xacro` and `xacro-1.14.11.egg-info` directories from `/opt/ros/noetic/lib/python3/dist-packages` folder using `sudo rm -r ...` command and install the 1.13.3 version of xacro using `pip3 install xacro==1.13.3`. This avoid further modifications to the launch files.

Credit: [gsilano](https://github.com/gsilano/CrazyS/commits?author=gsilano)