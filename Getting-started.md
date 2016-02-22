### Step 1. Choose your robot model. 

You will have to choose the robot model you would like to do the planning for. 
To start, you may use the Example [Jaco arm][KinovaJaco]. The GraspIt! files for
it are provided in [jaco_arm/jaco_graspit_sample][jaco_graspit_sample].

*Note:* I had to adapt the URDF model in order to fit the actual robot. This is described in
[jaco_arm/jaco\_description/README.md][jaco_description_README].
The meshes around the finger bases are not well fitted. Designing new meshes it part of future work. 

If you want to use your own robot, you will need it in the graspit format.
If you do not have this, you can use the package 
[urdf2graspit][urdf2graspit] to convert from URDF to the GraspIt format. The tutorial on
[this wiki page][urdf2graspit_tutorial] describes how you can do this.

### Step 2. Run the Eigengrasp planner on the Jaco example

A quick way to start planning right away is to use the simple Eigengrasp planner
executable provided in the [grasp_planning_graspit][grasp_planning_graspit_wiki] package.
[This wiki page][grasp_planning_graspit_exe_tutorial]
includes a tutorial on how to plan with the example Jaco hand.

### Step 3. Start Planning using ROS services

You may also use the ROS services provided in the 
[grasp\_planning\_graspit\_ros][grasp_planning_graspit_ros] package to run the
Eigengrasp planner.
[This wiki page][grasp_planning_graspit_ros_tutorial]
includes a tutorial on how to plan with the example Jaco hand.

### Step 4. Try the original GraspIt! simulator

You can also use the original simulator to run planners and view your results.
Please refer to [this tutorial][graspit_simulator_tutorial] for instructions.

### Step 5. Try the example Jaco arm in Gazebo

Before you can start executing grasps, you will need to have a robot working in 
Gazebo which can execute Joint Trajectories and is set up with a motion planner
like MoveIt!. You can use the Jaco arm example provided in this repository.

The main [jaco wiki page][KinovaJaco] contains instructions on how to lauch the robot
with or without controllers and provides links to other tutorials related to the Jaco arm.

### Step 6. Start developing with graspit using the C++ API

You can now use GraspIt to plan your grasps by using the C++ API provided in the [grasp\_planning\_graspit][grasp_planning_graspit] package.
[This wiki page][grasp_planning_graspit_wiki] describes the package and includes a guide on how to get started,
including a link to [this tutorial to use the C++ API][grasp_planning_graspit_tutorial].



[KinovaJaco]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Kinvoa-Jaco-arm-example
[jaco_graspit_sample]: https://github.com/JenniferBuehler/graspit-pkgs/tree/master/jaco_arm/jaco_graspit_sample
[urdf2graspit]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/urdf2graspit
[jaco_description_README]: https://github.com/JenniferBuehler/graspit-pkgs/blob/master/jaco_arm/jaco_description/README.md
[urdf2graspit_tutorial]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Conversion-with-urdf2graspit
[grasp_planning_graspit]: https://github.com/JenniferBuehler/graspit-pkgs/tree/master/grasp_planning_graspit 
[grasp_planning_graspit_wiki]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/GraspIt-CPP-API
[grasp_planning_graspit_tutorial]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/GraspIt-CPP-API-Tutorial
[grasp_planning_graspit_exe_tutorial]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Eigengrasp-planner-example
[grasp_planning_graspit_ros]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/grasp_planning_graspit_ros
[grasp_planning_graspit_ros_tutorial]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/GraspIt-API-ROS-Wrapper
[graspit_simulator_tutorial]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/The-Graspit-simulator
