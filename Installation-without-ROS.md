You may install only the [grasp_planning_graspit][grasp_planning_graspit] package using
cmake. If you want to use any of the other packages, you will need with ROS and
should instead use [the install instructions with catkin][install_with_catkin].

The library *libgrasp_planning_graspit.so* compiled in package
[grasp_planning_graspit][grasp_planning_graspit] includes
all the GraspIt! code. No headers or libraries from the original GraspIt! code are
required. This also means that you should not link *libgrasp_planning_graspit.so* to 
another library which links original GraspIt! code already, such as my [graspit fork][graspit_fork].
However, you *may* use the graspit fork instead (and not compile the GraspIt! code
into *libgrasp_planning_graspit.so*), in which case you need to compile
with cmake -DBUILD_GRASPIT:BOOL=false.

### Step 1. Install required system packages

Following system libraries are required:

- SoQt4 (ubuntu package *libsoqt4-dev*)
- Coin (ubuntu package *libcoin80-dev*)
- Qt4 (ubuntu package *libqt4-dev*)
- Blas and Lapack (ubuntu packages *libblas-dev* and *liblapack-dev*)
- QHull (ubuntu package libqhull-dev)
- Eigen3 (ubuntu package libeigen3-dev)
- currently, there are still boost development library depencendies: filesystem, system, thread, program-options

For example, if you are on Ubuntu/Debian, install them with:

``sudo apt-get install libsoqt4-dev libcoin80-dev libqt4-dev libblas-dev liblapack-dev libqhull-dev libeigen3-dev``

Additionally, at the moment the libraries still depend on boost, though this may be moved to c++11 in due time. Meanwhile, install boost dependencies with:

``sudo apt-get install libboost-filesystem-dev libboost-system-dev libboost-thread-dev libboost-program-options-dev``


### Step 2. Building with cmake 

Compile dependencies and grasp_planning_graspit with cmake.

**Install graspit**

You will need to compile and install [graspit][graspit] first.

You may not want to build the gtests. To remove building the
tests, set the follwing line in ``<graspit-dir>/CMakeLists.txt``:

```cmake
set (BUILD_TESTS false)
```

If you would like to build the test, you may need to compile the gtest libraries
if you get a cmake error.
See the bottom of the page for instructions on how to do this.

```
cd <graspit-dir>
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=<graspit-install-location> ..
make
make install
```

**Compile grasp_planning_graspit**

```
cd <grasp_planning_graspit-dir>
mkdir build
cd build
cmake -DGRASPIT_PATH=<graspit-install-location> -DCMAKE_INSTALL_PREFIX=<install-location> ..
make
make install
```

You may skip setting the GRASPIT\_PATH if the graspit library
was installed in a default location (e.g. /usr/local).


### Step 3. Setting up GraspIt!

If you want to use the original GraspIt! simulator to inspect results as described in [this tutorial][GraspitSimulatorTutorial],
or if you want to load graspit *world files*, you will need to set up GraspIt! first.

**1. Create environment variable**

You will need to create an environment variable called GRASPIT to point to the root folder of the [graspit][graspit] repository.

```
echo "export GRASPIT=<graspit-install-location>/share" >> ~/.bashrc    
source ~/.bashrc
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

### Step 4 [optional]. Generate doxygen documentation

To generate the doxygen documentation:

``make grasp_planning_graspit_doc``

you can then find the documentation in your build directory.

When installing the packages, the documentation will install into the SHARE destination.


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

[grasp_planning_graspit]: https://github.com/JenniferBuehler/graspit-pkgs/tree/master/grasp_planning_graspit
[install_with_catkin]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Installation 
[graspit]: https://github.com/JenniferBuehler/graspit
[GraspitSimulatorTutorial]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/The-Graspit-simulator
[jaco_graspit_sample]: https://github.com/JenniferBuehler/graspit-pkgs/tree/master/jaco_graspit_sample
[graspit_fork]: https://github.com/JenniferBuehler/graspit
