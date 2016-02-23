If you want to use the original GraspIt! simulator to inspect results as described in [this tutorial][GraspitSimulatorTutorial],
or if you want to load graspit *world files*, you will need to set up GraspIt!.

**1. Create environment variable**

You will need to create an environment variable called GRASPIT to point to the directory with your robot and object model files
and the world files. You may find a set of ready-to use models and worlds in the *share* folder of
your *grasp_planning_graspit* install directory, or alternatively also the [graspit][graspit_fork] repository, if you have it.

For example, to use the *share* folder of your grasp_planning_graspit install:

```
echo "export GRASPIT=<grasp_planning_graspit-install-location>/share" >> ~/.bashrc    
source ~/.bashrc
```

In general, you will need to set *$GRASPIT* to the directory in which you can find the folders *models* and *worlds*,
which can be any location of your choice.

If you do not have the folders *models* or *worlds*, create the following
structure:

```
cd $GRASPIT
mkdir -p models/robots
mkdir worlds
```

**2. Soft-link your robot files**

You will also need to add a soft link to your robots graspit files in the $GRASPIT directory.
Your robots graspit files should be organised in the same directory structure as the models/ and worlds/ directories in the $GRASPIT directory:

- models/robots/YOUR\_ROBOT
   - eigen: contains eigen.xml    
   - iv: contains all inventor geometry folders    
   - YOUR\_ROBOT.xml    
   - virtual: contains contacts.vgr      
- worlds: 
    - YOUR\_ROBOT\_world.xml

All your GraspIt robot, model and world files must be located in the *models* and *world*
directories in the *$GRASPIT* directory. It is enough if you create soft links to your
robot directory models/robots/YOUR\_ROBOT in the folder *$GRASPIT/models/robots*
(same for your objects which belong into *$GRASPIT/models/objects*).

```
cd $GRASPIT/models/robots
ln -s <path-to: models/robots/YOUR\_ROBOT>
cd $GRASPIT/models/objects
ln -s <path-to: models/objects/YOUR\_OBJECT.xml>
ln -s <path-to: models/objects/YOUR\_OBJECT.iv>
```

For example, if you want to use the example Jaco hand provided with this repository, you can use the
example files in the directory [jaco_graspit_sample][jaco_graspit_sample]:

```
cd $GRASPIT/models/robots/
ln -s <path-to-jaco_graspit_sample>/models/robots/jaco_robot/
cd $GRASPIT/models/objects/
ln -s <path-to-jaco_graspit_sample>/models/objects/small_cube.xml
ln -s <path-to-jaco_graspit_sample>/models/objects/small_cube.iv
```

[graspit_fork]: https://github.com/JenniferBuehler/graspit
