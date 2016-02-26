Welcome to the graspit-pkgs wiki!

The packages provided in this repository offer a C++ API and ROS services for [GraspIt!][GraspIt]

#### Acknowledgement

The packages use the original [GraspIt!][GraspIt] source which is available in [the graspit repository][graspit].
A few changes to this original source can be found in [my fork of graspit][graspit_fork].

This package compiles the GraspIt! source from [my fork of graspit][graspit_fork] into the library built with
the [grasp_planning_graspit][grasp_planning_graspit] package.

*No headers or libraries of the original source are installed with this package!*

The only exception is that the executable, *graspit_simulator*, is installed under the name *graspit_simulator_standalone*.
With this configuration, this package will not clash with another installation of GraspIt!.
As soon as the original GraspIt! code is available as ROS/ubuntu package, this will become a dependency, and
the graspit code will not be pre-compiled into the library of [grasp_planning_graspit][grasp_planning_graspit] any more.


#### Notes

- The packages were developed testing on the Jaco hand only so far, so if you have any problems with other hands, please report the issue. Thanks!
- The *ivcon* package is heavily based on 3rd party software, including a few bug fixes or other changes, ported to the catkin/cmake build environment.


[GraspIt]: http://www.cs.columbia.edu/~cmatei/graspit/

[Home]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Home
[Installation]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Installation
[GettingStarted]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Getting-started
[APITutorial]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/GraspIt-CPP-API-Tutorial
[ROSWrapper]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/grasp_planning_graspit_ros
[ROSTutorial]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/GraspIt-API-ROS-Wrapper
[Urdf2graspitTut]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Conversion-with-urdf2graspit
[Urdf2graspit]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/urdf2graspit
[GraspItAPI]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/GraspIt-CPP-API
[GraspItSimulator]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/The-Graspit-simulator
[graspit]: https://github.com/graspit-simulator/graspit
[graspit_fork]: https://github.com/JenniferBuehler/graspit
[grasp_planning_graspit]: https://github.com/JenniferBuehler/graspit-pkgs/tree/master/grasp_planning_graspit
