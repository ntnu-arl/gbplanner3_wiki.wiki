This page describes the instructions to run the demos in various environments using diverse robot configurations.

The repository provides launch and config files for several scenarios that can be tested out of the box.
These are organized in the [launch](https://github.com/ntnu-arl/gbplanner_ros/tree/gbplanner3/gbplanner/launch) folder inside the `gbplanner` package. 
A folder is created for each UAV type with folders for **Gazebo (gz)** or **Gazebo Classic (gzc)** containing the ros launch files for the various demo environments.
An example directory structure looks like this:
```
launch
 |
 ├── uav
 |    |
 |    ├── gz
 |    |   |
 |    |   ├── uav_gz_cave_exploration.launch
 |    |
 |    ├── gzc
 |        |
 |        ├── uav_gzc_cave_exploration.launch
 |
 ├── ugv
      |
      ├── gz
      |   |
      |   ├── ugv_gz_urban_exploration.launch
      |
      ├── gzc
          |
          ├── ugv_gzc_niosh_exploration.launch
```

To run a particular demo, you can launch the ros launch file corresponding to the demo:  
`roslaunch gbplanner <robot type>_<simulator type>_<demo type>.launch`

## Demo environments
We provide the following demos
### UAV Exploration
The following environments are provided for the Gazebo Classic Simulator:
1. Underground cave
```bash
roslaunch gbplanner uav_gzc_cave_exploration.launch
```
![Cave](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/envs/gzc_cave.gif)

2. NIOSH mine: Underground multi-branched mine
```bash
roslaunch gbplanner uav_gzc_niosh_exploration.launch
```
![Niosh](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/envs/niosh.png)

3. Environment used during the DARPA Subterranean Challenge Final Event
```bash
roslaunch gbplanner uav_gzc_subt_final_exploration.launch
```
![subt_final](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/envs/subt_final.png)

The following environments are provided for the Gazebo Simulator:
1. Underground cave
```bash
roslaunch gbplanner uav_gz_cave_exploration.launch
```
![gz_cave](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/envs/gzc_cave.gif)

### UAV Inspection
The following environments are provided for the Gazebo Classic Simulator:
1. Exploration and Inspection of a Ballast Water Tank with a LiDAR and a static camera
```bash
roslaunch gbplanner uav_gzc_bwt_inspection.launch
```
![bwt](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/envs/bwt_insp.png)

The following environments are provided for the Gazebo Simulator:
1. Exploration and Inspection of a Cargo Tank with a LiDAR and an actuated camera
```bash
roslaunch gbplanner uav_gz_cargo_act_cam_inspection.launch
```
![cargo_hold](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/envs/cargo_hold.png)

### UGV Exploration
The following environments are provided for the Gazebo Classic Simulator:
1. Simplified model of the NIOSH underground multi-branched mine
```bash
roslaunch gbplanner ugv_gzc_niosh_exploration.launch
```
![NioshSimple](https://github.com/ntnu-arl/gbplanner_ros/blob/gbplanner3/img/envs/niosh_simple_ugv.png)
2. Underground multi-level factory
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