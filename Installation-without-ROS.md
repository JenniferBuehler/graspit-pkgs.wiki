You can install **only** the [grasp_planning_graspit][grasp_planning_graspit] package using
cmake. If you want to use any of the other packages, you will need with ROS and
should instead use [the install instructions with catkin][install_with_catkin].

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

```
sudo apt-get install \
    libsoqt4-dev \
    libcoin80-dev \
    libqt4-dev \
    libblas-dev \
    liblapack-dev \
    libqhull-dev \
    libeigen3-dev
```

Additionally, at the moment the libraries still depend on boost, though this may be moved to c++11 in due time. Meanwhile, install boost dependencies with:

```
sudo apt-get install \
    libboost-filesystem-dev \
    libboost-system-dev \
    libboost-thread-dev \
    libboost-program-options-dev
```


### Step 2. Building with cmake 

The library *libgrasp_planning_graspit.so* which is build in package
[grasp_planning_graspit][grasp_planning_graspit] **includes all the GraspIt! code** by default.
No headers or libraries from the original GraspIt! source are required.
This also means that you should not link libgrasp_planning_graspit.so to 
another library which links to original GraspIt! code already, such as 
the library *libgraspit.so* built by my [graspit fork][graspit_fork].
However, you may compile grasp_planning_graspit using libgraspit.so of my fork
*instead* of compiling the whole GraspIt! code into libgrasp_planning_graspit.so. Please read the note below **before you compile** if you would like to do this.

To compile grasp_planning_graspit with cmake:

```
cd <grasp_planning_graspit-dir>
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=<install-location> ..
make
make install
```

The process may take a while because it compiles the complete GraspIt! source into
a static library as well (unless you do ``-DBUILD_GRASPIT:BOOL=false`` which is optional and explained below).

Do not forget to add your ``<install-location>/lib`` directory to your LD_LIBRARY_PATH,
and you may also want to add ``<install-location>/bin`` to your PATH.

*Alternative: Linking against external libgraspit.so*    
To avoid statically building the graspit code into *libgrasp_planning_graspit.so*, you can link it against the *libgraspit.so* of my fork instead.
In this case you need to 
(a) compile the [graspit fork][graspit_fork] separately and 
(2) compile grasp_planning_graspit as above, but with cmake argument ``-DBUILD_GRASPIT:BOOL=false``, and additionally
passing the install location of the graspit fork with the cmake agrument ``-DCMAKE_PREFIX_PATH=<graspit-install-location>``. Note that ``<graspit-install-location>`` is *not* the location where you cloned the graspit fork, but the location where you installed the code with ``make install``.


### Step 3. Setting up GraspIt!

If you want to use the original GraspIt! simulator to inspect results as described in [this tutorial][GraspitSimulatorTutorial],
or if you want to load graspit *world files*, you will need to set up GraspIt! first.

Follow the instructions on [this wiki page][SetUpGraspit].

### Step 4 [optional]. Generate doxygen documentation

To generate the doxygen documentation:

``make grasp_planning_graspit_doc``

you can then find the documentation in your build directory in the folder *docs*.

When installing the packages, the documentation will install into the SHARE destination.


[grasp_planning_graspit]: https://github.com/JenniferBuehler/graspit-pkgs/tree/master/grasp_planning_graspit
[install_with_catkin]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Installation 
[GraspitSimulatorTutorial]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/The-Graspit-simulator
[graspit_fork]: https://github.com/JenniferBuehler/graspit
[SetUpGraspit]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/Setting-up-GraspIt 
