[Home]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Home
[Installation]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Installation
[GettingStarted]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Getting-started
[APITutorial]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/GraspIt-CPP-API-Tutorial
[ROSWrapper]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/grasp_planning_graspit_ros
[ROSTutorial]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/GraspIt-API-ROS-Wrapper
[Jaco]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Kinvoa-Jaco-arm-example
[Urdf2graspitTut]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Conversion-with-urdf2graspit
[Urdf2graspit]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/urdf2graspit
[GraspItAPI]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/GraspIt-CPP-API
[GraspItSimulator]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/The-Graspit-simulator

Welcome to the graspit-pkgs wiki!

The packages provided in this repository offer a C++ API and ROS services for [GraspIt!](http://www.cs.columbia.edu/~cmatei/graspit/), including an example set-up with the Kinova Jaco hand.

This wiki covers the following topics:

* [Installation][Installation]: Describes how to install the packages.
* [Getting started][GettingStarted]: Recommended first steps.
* *Tutorials:*
    * [GraspIt ROS services][ROSTutorial]: Use services to build a database and run the planner.
    * [Graspit simulator][GraspItSimulator]: How to use the GraspIt! simulator.
    * [GraspIt C++ API][APITutorial]: Access GraspIt! with the C++ API.
    * [Conversion with urdf2graspit][Urdf2graspitTut]: Convert your robot to the GraspIt format.
* [Kinova Jaco example][Jaco]: Example set-up with Kinova Jaco arm. 
* [urdf2graspit][Urdf2graspit]: package to convert from URDF to GraspIt format.
* [grasp_planning_graspit][GraspitAPI]: package with the GraspIt! C++ API.
* [grasp_planning_graspit_ros][ROSWrapper]: ROS Wrapper for grasp_planning_graspit.

#### Notes

- The *ivcon* package is heavily based on 3rd party software, including a few bug fixes or other changes, ported to the catkin/cmake build environment.

- The packages were developed testing on the Jaco hand only so far, so if you have any problems with other hands, please report the issue. Thanks!
