# ROS 2 SLAM Mapping with TurtleBot3

This project demonstrates real-time SLAM mapping using ROS 2 Humble, TurtleBot3, Gazebo, RViz2, and SLAM Toolbox.

The robot is manually driven inside a Gazebo simulation while SLAM Toolbox builds an occupancy grid map using LiDAR scan data.

## Demo

![SLAM Mapping Demo](media/demo.gif)

## Screenshot

![SLAM Mapping Screenshot](media/screenshot.png)

## Final Map

Generated map files are included in the `maps/` directory:

```text
maps/turtlebot3_slam_map.pgm
maps/turtlebot3_slam_map.yaml
```

## Features

* Real-time SLAM mapping
* TurtleBot3 Gazebo simulation
* RViz2 visualization
* LiDAR-based occupancy grid generation
* TF frame visualization
* Saved map output for future Nav2 navigation projects

## System

Tested with:

* Ubuntu 22.04
* ROS 2 Humble
* TurtleBot3 Burger
* Gazebo Classic
* SLAM Toolbox
* RViz2

## Dependencies

Install TurtleBot3 and SLAM Toolbox:

```bash
sudo apt update
sudo apt install ros-humble-turtlebot3 ros-humble-turtlebot3-simulations ros-humble-slam-toolbox ros-humble-nav2-map-server
```

Set the TurtleBot3 model:

```bash
echo "export TURTLEBOT3_MODEL=burger" >> ~/.bashrc
source ~/.bashrc
```

## Run the Project

### Terminal 1: Start Gazebo

```bash
source /opt/ros/humble/setup.bash
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

### Terminal 2: Start SLAM Toolbox

```bash
source /opt/ros/humble/setup.bash
ros2 launch slam_toolbox online_async_launch.py use_sim_time:=true
```

### Terminal 3: Start RViz2

```bash
source /opt/ros/humble/setup.bash
rviz2
```

In RViz2:

* Set Fixed Frame to `map`
* Add `Map` display with topic `/map`
* Add `LaserScan` display with topic `/scan`
* Add `TF` display

### Terminal 4: Drive the Robot

```bash
source /opt/ros/humble/setup.bash
export TURTLEBOT3_MODEL=burger
ros2 run turtlebot3_teleop teleop_keyboard
```

Use:

```text
w = forward
a = turn left
d = turn right
x = stop
```

## Save the Map

After mapping the environment:

```bash
mkdir -p ~/ros2_ws/maps
ros2 run nav2_map_server map_saver_cli -f ~/ros2_ws/maps/turtlebot3_slam_map
```

This creates:

```text
turtlebot3_slam_map.pgm
turtlebot3_slam_map.yaml
```

## ROS 2 Concepts Used

* Topics
* TF frames
* LaserScan data
* Occupancy grid maps
* SLAM
* Simulation time
* RViz visualization
* Gazebo simulation

## Future Improvements

* Use the saved map with Nav2
* Add autonomous goal navigation
* Add launch files
* Add custom RViz configuration
* Compare manual mapping with autonomous exploration

## Author

Parsa Yadollahi
