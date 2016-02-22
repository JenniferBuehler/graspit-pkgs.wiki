You can use the original GraspIt! simulator to inspect your graspit files and also to do the planning.

My [fork of the graspit repository][graspit] contains the original GraspIt source and compiles
with the instructions on [the installation wiki page][Installation]. The simulator executable will
therefore also compile.

### Setting up the simulator

For instructions on how to set up the simulator, please refer to the [installation instructions (Step 3)][Installation].

In particular, make sure you have set the $GRASPIT environment variable.
If you would like to use the Jaco example hand delivered in this repository, also add the soft-links to your $GRASPIT
models as described in the instructions.

### Running the simulator and open the world

Run the original simulator with

``rosrun graspit graspit_simulator``

Before you can start planning with the GraspIt simulator, you will need the GraspIt world and model files. 

*If you do not have the graspit format for your robot:* 
* You can generate a GraspIt format for your robot with the [urdf2graspit][urdf2graspit] package using your robot URDF description.    
* You can try the [jaco example files][KinovaJaco] delivered in the directory [jaco_graspit_sample][jaco_graspit_sample] of this package.
However keep in mind that this is not an ideal hand to grasp, as the joints in the middle of the fingers are not actuated (the way they work cannot be simulated).
It is planned to provide other example hands.
* You can also try the hands which come in the ``$GRASPIT/models`` directory, or loading example worlds from the ``$GRASPIT/worlds`` directory.

**Example**

To load the world with the Jaco example, make sure you have added soft-links to the jaco robot as
described in step 3 of the [installation instructions][Installation].

Then, go to ``File -> Open`` (or click on the folder symbol) 
and open the [jaco_graspit_sample][jaco_graspit_sample]/worlds/jaco_robot_world.xml world file.

### Planning with GraspIt

Here is how you use the GraspIt EigenGrasp planner:

* To load up your robot, open the world file which includes the object. 
* To start planning, go to ``Grasp --> EigenGrasp Planner`` and change any options, or leave them on default.
* If the hand contact points are not loaded yet (checkbox "preset contact" on the top right unchecked), you need to load them first, otherwise the planning results are not going to be very good.
* Click on ``Init`` to initialize the algorihm (I usually use Axis-angle). Then, click on the ``>`` symbol to start planning and watch the hand try different positions.
* Each time you run the planning, you may get different results.

For more information on how to plan with GraspIt, please refer to the [official documentation](http://www.cs.columbia.edu/~cmatei/graspit/). A more detailed tutorial is planned to be added here at a later time.

### Where to next?

Now you should be familiar with the GraspIt! Eigengrasp planner and are ready to try out the C++ 
interface to control the planner yourself. [This tutorial][APITutorial] will guide you through a simple example.

[graspit]: https://github.com/JenniferBuehler/graspit
[graspit_README]: https://github.com/JenniferBuehler/graspit/blob/master/README.markdown
[KinovaJaco]: https://github.com/JenniferBuehler/jb-ros-packs/wiki/Kinvoa-Jaco-arm-example
[urdf2graspit]: https://github.com/JenniferBuehler/jb-ros-packs/wiki/urdf2graspit
[jaco_graspit_sample]: https://github.com/JenniferBuehler/jb-ros-packs/tree/master/jaco_arm/jaco_graspit_sample
[Installation]: https://github.com/JenniferBuehler/jb-ros-packs/wiki/Installation
[APITutorial]: https://github.com/JenniferBuehler/jb-ros-packs/wiki/GraspIt-CPP-API-Tutorial
