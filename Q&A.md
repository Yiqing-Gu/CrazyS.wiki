### 1. What should I do if I could not find my ubuntu version?

A: The ROS, gazebo and CrazyS cannot support all Ubuntu versions now. If there are no corresponding instruction for your ubuntu system, please use the version mentioned in the link.

***

### 2. I accidentally upgraded my ubuntu system (For example, from 18.04 to 20.04). Does that matter?

A: ROS, Gazebo and CrazyS are very sensitive to system version. They may not 100% support latest system and system upgrade may cause unknown issues or errors. Mentioned versions in the link are strongly recommended.

***

### 3. I could not start my simulation or example simulation.

A: Now we have three possible solutions to that problem:

i) Make sure you sourced your code:

`echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc`

`source ~/.bashrc`

ii) Workspace may cause some errors. By removing and building workspace again, the problem may get solved. Using Linux commands to remove workspace folder and rebuilding workspace by following creating workspace and building workspace in installation instructions for ROS, Gazebo and CrazyS.

iii) It may be related to Gazebo and losing packages. Please run following commands.

`sudo apt-get remove ros-melodic-gazebo* gazebo*`

`sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'`

`wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -`

`sudo apt-get update`

`sudo apt-get install gazebo9 gazebo9-* ros-melodic-gazebo-*`

`sudo apt upgrade`

***

### 4. There is an error in “REST request for accessing api.ignition.org”

A: Update the pre-installed Gazebo version.

`sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'`

`wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -`

`sudo apt update`

`sudo apt install gazebo9 gazebo9-* ros-melodic-gazebo-*`

`sudo apt upgrade`

***

### 5. There is an error about "Could not find a package configuration file provided by "mav_msgs"

A: Make sure you cloned mav_comm package by using `git clone -b med18_gazebo9 https://github.com/gsilano/mav_comm.git`
