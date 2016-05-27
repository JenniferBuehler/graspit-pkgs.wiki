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

- SoQt4 (ubuntu package *libsoqt4-dev*)
- Coin (ubuntu package *libcoin80-dev*)
- Qt4 (ubuntu package *libqt4-dev*)
- Blas and Lapack (ubuntu packages *libblas-dev* and *liblapack-dev*)
- QHull (ubuntu package libqhull-dev)

For example, if you are on Ubuntu/Debian, install them with:

```
sudo apt-get install \
    libsoqt4-dev \
    libcoin80-dev \
    libqt4-dev \
    libblas-dev \
    liblapack-dev \
    libqhull-dev
```

### Step 2. Install required catkin packages

The following catkin packages are required:

- Standard ROS packages
- [eigen\_conversions](http://wiki.ros.org/eigen_conversions)
- [manipulation\_msgs](http://wiki.ros.org/manipulation_msgs), see also [this git repo](https://github.com/ros-interactive-manipulation/manipulation_msgs.git)
- [household_objects_database](http://wiki.ros.org/household_objects_database), see also [this git repo](https://github.com/ros-interactive-manipulation/household_objects_database)
- [household_objects_database_msgs](http://wiki.ros.org/household_objects_database_msgs), see also [this git repo](https://github.com/ros-interactive-manipulation/household_objects_database_msgs)
- [object_recognition_msgs](http://wiki.ros.org/object_recognition_msgs)
- [urdf2inventor][urdf2inventor_wiki] in repository [urdf-tools-pkgs][urdf-tools-pkgs]
- [baselib_binding][baselib_binding_wiki] in repository [convenience-pkgs][convenience-pkgs]
- [roslint](http://wiki.ros.org/roslint) (only while the packages are still in beta)
- This repository itself: [graspit-pkgs](https://github.com/JenniferBuehler/graspit-pkgs)

If you would like to use the examples with the Jaco arm for the [urdf2graspit tutorial][urdf2graspit_tutorial], you will also need this repository:

- [jaco-arm-pkgs][jaco-arm-pkgs]


Please follow instructions in the [wiki of jaco-arm-pkgs][jaco-arm-pkgs-wiki] and [urdf2inventor][urdf2inventor_wiki] for installation instructions.

**Install mandatory dependencies**

On Ubuntu/debian, you may install the ROS packages using the package manager

```
sudo apt-get install \
    ros-<distro>-eigen-conversions \
    ros-<distro>-household-objects-database \
    ros-<distro>-household-objects-database-msgs \
    ros-<distro>-manipulation-msgs \
    ros-<distro>-object-recognition-msgs \
    ros-<distro>-roslint
```

**Temporary step as of 27/05/2016**

You will also need to add my fork of graspit to you catkin workspace:


```
cd <your-catkin-ws>/src
git clone https://github.com/JenniferBuehler/graspit.git
```

This dependency will be removed within the next few days.

**Install urdf-tools-pkgs, convenience-pkgs and graspit-pkgs**

Add the following git repositories to your catkin workspace:

```
cd <your-catkin-ws>/src
git clone https://github.com/JenniferBuehler/convenience-pkgs.git
git clone https://github.com/JenniferBuehler/urdf-tools-pkgs.git
git clone https://github.com/JenniferBuehler/graspit-pkgs.git
```

*Hint*: Alternatively to cloning the repositry directly into the catkin source folder, you
may also clone the repositories elsewhere and then create a softlink to the main folders
in your catkin source directory:    
```
cd <your-catkin-ws>/src
ln -s <path to graspit-pkgs>
``` 

*Important to know:* The library *libgrasp_planning_graspit.so* which is build here
will conflict with the library built in [my graspit fork][graspit_fork], or the library
built by the [original graspit code][graspit]. So you may not link both of these 
libraries into the same target.    
The reason for this is that the GraspIt! code is
actually compiled statically into *libgrasp_planning_graspit.so*. There is a way around
this, which is described in the instructions for 
[building grasp_planning_graspit with cmake][install_only_cmake].

*Notes about ivcon package dependencies:* The package *ivcon* is required
for the urdf2graspit package. By default, the sources are pulled from
the [ivcon repository][ivcon], a static library is compiled, and included in
the urdf2graspit sources. If you have a copy of [ivcon][ivcon] in your catkin
workspace, you may optionally choose to use your existing ivcon package
instead of pulling it from the git repository. To do this, set the cmake
variable **BUILD_IVCON** to false in the [urdf2graspit CMakeLists.txt][urdf2graspit_CMakeLists.txt].yy

**Compile**
 
To compile, you can now use catkin\_make as usual:

```
cd ..
catkin_make
```

### Step 3. Setting up GraspIt!

If you want to use the original GraspIt! simulator as described in [this tutorial][GraspitSimulatorTutorial],
or if you want to load graspit *world* files, you will need to set up GraspIt! first.

Follow the instructions on [this wiki page][SetUpGraspit].


### Step 4 [Optional]. Generate doxygen documentation

You can generate doxygen documentation for the following packages:

```
catkin_make grasp_planning_graspit_doc
catkin_make grasp_planning_graspit_ros_doc
```

the documentation will be generated in the directories:

``<your-catkin-ws>/build/graspit-pkgs/<package-name>/docs/html/``

When installing the packages with *catkin_make install*,
the documentation will install into the CATKIN_PACKAGE_SHARE_DESTINATION/doc destination.

[graspit]: https://github.com/graspit-simulator/graspit
[graspit_fork]: https://github.com/JenniferBuehler/graspit
[ros_control]: http://wiki.ros.org/ros_control
[gazebo_ros_control]: http://wiki.ros.org/gazebo_ros_control
[gazebo_ros]: http://wiki.ros.org/gazebo_ros
[VelocityPositionControllers]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Controlling-joints-with-velocity-commands
[grasp_planning_graspit]: https://github.com/JenniferBuehler/graspit-pkgs/tree/master/grasp_planning_graspit
[install_only_cmake]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Installation-without-ROS 
[GraspitSimulatorTutorial]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/The-Graspit-simulator
[jaco_graspit_sample]: https://github.com/JenniferBuehler/graspit-pkgs/tree/master/jaco_graspit_sample
[kinova_ros]: https://github.com/Kinovarobotics/kinova-ros
[SetUpGraspit]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Setting-up-GraspIt
[urdf2graspit_tutorial]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Conversion-with-urdf2graspit
[jaco-arm-pkgs]: https://github.com/JenniferBuehler/jaco-arm-pkgs
[jaco-arm-pkgs-wiki]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/
[ivcon]: https://github.com/JenniferBuehler/ivcon
[urdf2graspit CMakeLists.txt]: https://github.com/JenniferBuehler/graspit-pkgs/blob/master/urdf2graspit/CMakeLists.txt
[baselib_binding_wiki]: https://github.com/JenniferBuehler/convenience-pkgs/wiki/baselib_binding
[convenience-pkgs]: https://github.com/JenniferBuehler/convenience-pkgs
[urdf-tools-pkgs]: https://github.com/JenniferBuehler/urdf-tools-pkgs
[urdf2inventor]: https://github.com/JenniferBuehler/urdf-tools-pkgs/tree/master/urdf2inventor
[urdf2inventor_wiki]: https://github.com/JenniferBuehler/urdf-tools-pkgs/wiki/urdf2inventor
