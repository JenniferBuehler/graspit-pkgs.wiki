
You have two options on how to use the packages provided:

1. Install all included packages and compile with catkin
2. Build with cmake to use only the sub-package [grasp_planning_graspit][grasp_planning_graspit]

This wiki page is going to focus on installing with ROS and catkin.
If you would like to use only the sub-package [grasp_planning_graspit][grasp_planning_graspit]
(option #2), please refer to the instructions the wiki page about 
[building grasp_planning_graspit with cmake][install_only_cmake].

The installation as follows was tested on Ubuntu 14.04 with ROS Indigo and Jade.

### Step 1. Install required system packages

Following system libraries are required if you would like to use the specified packages.

For all graspit packages: grasp_planning_graspit, grasp_planning_graspit_ros, grasp_planning_graspit_msgs
- SoQt4 (ubuntu package *libsoqt4-dev*)
- Coin (ubuntu package *libcoin80-dev*)
- Qt4 (ubuntu package *libqt4-dev*)
- Blas and Lapack (ubuntu packages *libblas-dev* and *liblapack-dev*)
- QHull (ubuntu package libqhull-dev)

For example, if you are on Ubuntu/Debian, install them with:

``sudo apt-get install libsoqt4-dev libcoin80-dev libqt4-dev libblas-dev liblapack-dev libqhull-dev``

### Step 2. Install required catkin packages

The following catkin packages are required:

- Standard ROS packages
- [eigen\_conversions](http://wiki.ros.org/eigen_conversions)
- [manipulation\_msgs](http://wiki.ros.org/manipulation_msgs), see also [this git repo](https://github.com/ros-interactive-manipulation/manipulation_msgs.git)
- [household_objects_database](http://wiki.ros.org/household_objects_database), see also [this git repo](https://github.com/ros-interactive-manipulation/household_objects_database)
- [household_objects_database_msgs](http://wiki.ros.org/household_objects_database_msgs), see also [this git repo](https://github.com/ros-interactive-manipulation/household_objects_database_msgs)
- [object_recognition_msgs](http://wiki.ros.org/object_recognition_msgs)
- [MoveIt!](http://moveit.ros.org/)
- [roslint](http://wiki.ros.org/roslint) (only while the packages are still in beta)
- My fork of [graspit](https://github.com/JenniferBuehler/graspit). This is my fork of the original graspit source. 
- This repository itself: [graspit-pkgs](https://github.com/JenniferBuehler/graspit-pkgs)

And if you would like to use the examples with the Jaco arm, you will also need:

- [laser_filters](http://wiki.ros.org/laser_filters) [only for sensors_description needed by jaco_arm]
- [openni_launch](http://wiki.ros.org/openni_launch) [only for sensors_description needed by jaco_arm]
- [jaco_msgs][kinova_ros], the official Kinova jaco messages
- [control_msgs](http://wiki.ros.org/control_msgs) [for jaco_arm/jaco_gazebo]

*Note:* If you do not want to use the jaco arm examples, you may remove the following packages from graspit-pkgs:

- jaco_arm
- sensors_description


**Install mandatory dependencies**

On Ubuntu/debian, you may install the ROS packages using the package manager

```
sudo apt-get install \
    ros-<distro>-eigen-conversions \
    ros-<distro>-household-objects-database \
    ros-<distro>-household-objects-database-msgs \
    ros-<distro>-manipulation-msgs \
    ros-<distro>-object-recognition-msgs \
    ros-<distro>-moveit-core \
    ros-<distro>-moveit-planners-ompl \
    ros-<distro>-moveit-fake-controller-manager \
    ros-<distro>-moveit-simple-controller-manager \
    ros-<distro>-roslint
```

**Install Jaco arm dependencies [optional]**

```
sudo apt-get install ros-<distro>-control-msgs ros-<distro>-laser-filters ros-<distro>-openni-launch
cd <your-catkin-ws>/src
git clone https://github.com/Kinovarobotics/kinova-ros.git

```

You may remove all packages except *jaco_msgs* from the Kinovarobotics repository if
you like, as only *jaco_msgs* is required at this stage.

**Install graspit and graspit-pkgs**

Add the following git repositories to your catkin workspace:

```
cd <your-catkin-ws>/src
git clone https://github.com/JenniferBuehler/graspit.git
git clone https://github.com/JenniferBuehler/graspit-pkgs.git
```

*Hint*: Alternatively to cloning the repositries directly into the catkin source folder, you
may also clone the repositories elsewhere and then create a softlink to the main folders
in your catkin source directory:    
``ln -s <path to graspit-pkgs>`` 

**Check GTest building**

You may not want to build the gtests. To remove building the
tests, set the follwing line in ``<graspit-dir>/CMakeLists.txt``:

```cmake
set (BUILD_TESTS false)
```

If you would like to build the test, you may need to compile the gtest libraries
if you get a cmake error.
See the bottom of the page for instructions on how to do this.



**Compile**
 
To compile, you can now use catkin\_make as usual:

```
cd ..
catkin_make
```


### Step 3. Setting up GraspIt!

If you want to use the original GraspIt! simulator to inspect results as described in [this tutorial][GraspitSimulatorTutorial],
or if you want to load graspit *world files*, you will need to set up GraspIt! first.

**1. Create environment variable**

You will need to create an environment variable called GRASPIT to point to the root folder of the [graspit](https://github.com/JenniferBuehler/graspit) repository.

```
echo "export GRASPIT=<path to graspit>" >> ~/.bashrc    
source ~/.bashrc
```

**2. Soft-link your robot files**

You will also need to add a soft link to your robot graspit files in the $GRASPIT directory.
Your robots graspit files should be organised in the same directory structure as the models/ and worlds/ directories in the $GRASPIT directory:

- models/robots/YOUR\_ROBOT
   - eigen: contains eigen.xml    
   - iv: contains all inventor geometry folders    
   - YOUR\_ROBOT.xml    
   - virtual: contains contacts.vgr      
- worlds: 
    - YOUR\_ROBOT\_world.xml

All your GraspIt robot, model and world files must be located in the *models* and *world* directories in the *$GRASPIT* directory.
It is enough if you create soft links to your robot directory models/robots/YOUR\_ROBOT
in the folder *$GRASPIT/models/robots* (same for your objects which belong into *$GRASPIT/models/objects*).

```
cd $GRASPIT/models/robots
ln -s <path-to: models/robots/YOUR\_ROBOT>
cd $GRASPIT/models/objects
ln -s <path-to: models/objects/YOUR\_OBJECT.xml>
ln -s <path-to: models/objects/YOUR\_OBJECT.iv>
```

For example, if you want to use the [example Jaco hand][KinovaJaco] provided with this package, you can use the
example files in the directory [jaco_graspit_sample][jaco_graspit_sample]:

```
cd $GRASPIT/models/robots/
ln -s `rospack find jaco_graspit_sample`/models/robots/jaco_robot/
cd $GRASPIT/models/objects/
ln -s `rospack find jaco_graspit_sample`/models/objects/small_cube.xml
ln -s `rospack find jaco_graspit_sample`/models/objects/small_cube.iv
```


### Step 4 [Optional]. Generate doxygen documentation

You can generate doxygen documentation for the following packages:

```
catkin_make grasp_planning_graspit_doc
catkin_make grasp_planning_graspit_ros_doc
catkin_make jaco_joints_doc
catkin_make jaco_gazebo_doc
```

the documentation will be generated in the directories:

``<your-catkin-ws>/build/graspit-pkgs/<package-name>/docs/html/``

When installing the packages with *catkin_make install*,
the documentation will install into the CATKIN_PACKAGE_SHARE_DESTINATION destination.



### Appendix: Compiling gtest library

```
sudo apt-get install libgtest-dev
cd /usr/src/gtest
sudo cmake CMakeLists.txt
sudo make
```

Then, you will still need to copy or symlink libgtest.a
and libgtest_main.a to your /usr/lib folder

``sudo cp *.a /usr/lib``



[ros_control]: http://wiki.ros.org/ros_control
[gazebo_ros_control]: http://wiki.ros.org/gazebo_ros_control
[gazebo_ros]: http://wiki.ros.org/gazebo_ros
[KinovaJaco]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Kinvoa-Jaco-arm-example
[jaco_joints]: https://github.com/JenniferBuehler/graspit-pkgs/tree/master/jaco_arm/jaco_joints
[VelocityPositionControllers]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Controlling-joints-with-velocity-commands
[jaco_gazebo]: https://github.com/JenniferBuehler/graspit-pkgs/tree/master/jaco_arm/jaco_gazebo
[grasp_planning_graspit]: https://github.com/JenniferBuehler/graspit-pkgs/tree/master/grasp_planning_graspit
[install_only_cmake]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Installation-without-ROS 
[GraspitSimulatorTutorial]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/The-Graspit-simulator
[jaco_graspit_sample]: https://github.com/JenniferBuehler/graspit-pkgs/tree/master/jaco_arm/jaco_graspit_sample
[kinova_ros]: https://github.com/Kinovarobotics/kinova-ros
