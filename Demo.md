## Demos

This page describes the instructions to run the demos in various environments using diverse robot configurations.

The repository provides launch and config files for several scenarios that can be tested out of the box.
These are organized in the [launch](https://github.com/ntnu-arl/gbplanner_ros/tree/gbplanner3/gbplanner/launch) folder inside the `gbplanner` package. 
A folder is created for each UAV type with folders for **Gazebo (gz)** or **Gazebo Classic (gzc)** containing the ros launch files for the various demo environments.
An example directory structure looks like this:

```
launch
├── uav
│   ├── gz
│   │   ├── uav_gz_cargo_inspection.launch
│   │   └── uav_gz_cave_exploration.launch
│   └── gzc
│       ├── uav_gzc_bwt_inspection.launch
│       ├── uav_gzc_cave_exploration.launch
│       ├── uav_gzc_niosh_exploration.launch
│       └── uav_gzc_subt_final_exploration.launch
└── ugv
    └── gzc
        ├── ugv_gzc_niosh_exploration.launch
        └── ugv_gzc_urban_exploration.launch

```

## GBPlanner Control Panel
![GBPlanner Control Panel](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/gbplanner_control_panel/gbplanner_control_panel_exp.png)

The GBPlanner Control panel in RViz provides the main commands used to operate the planner.
- **_Start Planner_ :** starts continuous autonomous planning.
- **_Start Single Planner_ :** runs the planner once and generates a single path.
- **_Stop Planner_ :** stops the planner and commands the robot to stop immediately.
- **_Go Home_ :** commands the robot to return to its home position.
- **_Initialization_ :** performs an initialization motion to clear the volume around the robot in the volumetric map.
- **_Plan to Waypoint_ :** plans a path to the selected goal using only the currently known free space.
- **_Operation Mode_ :** switches between exploration and target-reach modes.

The available operation modes are:
- **_Operation Mode (EXP)_ :** autonomous exploration.
- **_Operation Mode (WP)_ :** target-reach behavior.

**NOTE:** The **_Plan to Waypoint_** command and the target-reach mode serve different purposes. **_Plan to Waypoint_** searches only through known free space, while target reach can make progress toward a goal through unknown space by exploring along the way.

## Running the Demos
A demo can be started by launching the corresponding ROS launch file:
```
roslaunch gbplanner <robot type>_<simulator type>_<demo type>.launch
```
For expample:
```
roslaunch gbplanner uav_gzc_cave_exploration.launch
```

### GBPlanner Control Panel
For every demo:
1. Wait for the simulator and RViz to finish loading.
2. Press **_Initialization_**.
3. Wait for the initialization motion to complete.
4. Start the required behavior.

Initialization must always be performed before starting the planner.

### Exploration demos 
The Exploration demos start in **_Operation Mode (EXP)_**. To start autonomous exploration:
1. Press **_Initialization_**.
2. Confirm that the panel shows **_Operation Mode (EXP)_**.
3. Press **_Start Planner_**.


### Target Reach demos
1. Press **_Operation Mode (EXP)_** to switch to **_Operation Mode (WP)_**.
2. Select **_2D Nav Goal_** in the RViz toolbar.
3. Set the desired goal.
4, Press **_Start Planner_**.


### Inspection demos
Inspection demos automatically switch between exploration and inspection. To run an inspection demo:

1. Press **_Initialization_**.
2. Press **_Start Planner_**.

Target-reach behavior is not supported in inspection demos.



## Demo Environments
We provide the following demos.
### UAV Exploration/Target Reach
1. Underground cave (using Gazebo Classic Simulator)
```bash
roslaunch gbplanner uav_gzc_cave_exploration.launch
```
![Cave](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/envs/gzc_cave.gif)

2. NIOSH mine: Underground multi-branched mine (using Gazebo Classic Simulator)
```bash
roslaunch gbplanner uav_gzc_niosh_exploration.launch
```
![Niosh](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/envs/niosh.png)

3. Environment used during the DARPA Subterranean Challenge Final Event (using Gazebo Classic Simulator)
```bash
roslaunch gbplanner uav_gzc_subt_final_exploration.launch
```
![subt_final](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/envs/subt_final.png)

4. Underground cave (using Gazebo Simulator)
```bash
roslaunch gbplanner uav_gz_cave_exploration.launch
```
![gz_cave](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/envs/gzc_cave.gif)

### UAV Inspection
1. Exploration and Inspection of a Ballast Water Tank with a LiDAR and a static camera (using Gazebo Classic Simulator)
```bash
roslaunch gbplanner uav_gzc_bwt_inspection.launch
```
![bwt](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/envs/bwt_insp.png)

2. Exploration and Inspection of a Cargo Tank with a LiDAR and an actuated camera (using Gazebo Simulator)
```bash
roslaunch gbplanner uav_gz_cargo_act_cam_inspection.launch
```
![cargo_hold](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/envs/cargo_hold.png)

### UGV Exploration
1. Simplified model of the NIOSH underground multi-branched mine (using Gazebo Classic Simulator)
```bash
roslaunch gbplanner ugv_gzc_niosh_exploration.launch
```
![NioshSimple](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/envs/niosh_simple_ugv.png)

2. Underground multi-level factory (using Gazebo Classic Simulator)
```bash
roslaunch gbplanner ugv_gzc_urban_exploration.launch
```
![urban](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/envs/urban.png)

## Using custom world
To use a custom world file either in Gazebo or Gazebo Classic, follow these steps:
1. Create a simulation launch file similar to one of the demo launch files in the `arl_gazebo_sim` package, e.g. [this](https://github.com/ntnu-arl/arl_gazebo_sim_ros/blob/main/arl_gazebo_sim/gzc/uav_sim/launch/uav_gzc_cave_exploration.launch#L21).
2. Update the path to the world file [here](https://github.com/ntnu-arl/arl_gazebo_sim_ros/blob/3ab08992f7fb425552cce06b87529bcf6fe91ccb/arl_gazebo_sim/gzc/uav_sim/launch/uav_gzc_cave_exploration.launch#L11).
3. Make sure to add the path to your models to the [`GAZEBO_MODEL_PATH`](https://github.com/ntnu-arl/arl_gazebo_sim_ros/blob/3ab08992f7fb425552cce06b87529bcf6fe91ccb/arl_gazebo_sim/gzc/uav_sim/launch/uav_gzc_cave_exploration.launch#L21).
4. Create a planner launch file similar to one of the demo files in the `gbplanner` package, e.g. [this](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/gbplanner/launch/uav/gzc/uav_gzc_cave_exploration.launch).
5. Add the path to your newly created simulation launch in your planner launch file [here](https://github.com/ntnu-arl/gbplanner_ros/blob/f13e8ee456951bfa9009f5cc7d24ee5505449c06/gbplanner/launch/uav/gzc/uav_gzc_cave_exploration.launch#L22).
6. Create a config folder similar to the demo ones, e.g. [this](https://github.com/ntnu-arl/gbplanner_ros/tree/gbplanner3/gbplanner/config/uav/gzc/cave_exploration), for the parameter files. Details about the various parameters can be found in the wiki [here](https://github.com/ntnu-arl/gbplanner3_wiki/wiki/Parameters).
7. Update the path to the config folder [here](https://github.com/ntnu-arl/gbplanner_ros/blob/f13e8ee456951bfa9009f5cc7d24ee5505449c06/gbplanner/launch/uav/gzc/uav_gzc_cave_exploration.launch#L5). **Note:** this path is relative to the path `$(find gbplanner)/config/`.