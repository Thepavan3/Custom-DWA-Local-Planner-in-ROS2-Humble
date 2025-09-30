# Custom-DWA-Local-Planner-in-ROS2-Humble



> This project demonstrates autonomous navigation of a TurtleBot3 Burger in Gazebo using a Custom Dynamic Window Approach (DWA) local planner

---

## Project Overview
This project implements a **Custom Dynamic Window Approach (DWA) Local Planner** for TurtleBot3 in Gazebo using **ROS 2 Humble**.  
The planner is coded **from scratch** in C++ (without using `nav2_dwb_controller`).

The planner:
- Implements DWA algorithm from scratch:
  - Samples velocity commands within dynamic constraints.
  - Predicts trajectories for each velocity sample.
  - Evaluates trajectories using a cost function:
    - Distance to goal
    - Obstacle avoidance
    - Path smoothness
  - Selects the best `cmd_vel` for safe and efficient navigation.
- Subscribes to:
  - `/odom` (odometry)
  - `/scan` (LaserScan)
- Publishes to:
  - `/cmd_vel` (robot velocity command)
- Visualizes planned trajectories using **RViz Markers**.
- Tested on TurtleBot3 Burger in **Gazebo Classic (11.x).**



## Prerequisites

- OS: Ubuntu 24.04 LTS
- ROS Version: ROS2 Humble
- Simulator: Gazebo Classic (11.10.2)
- Version Control: git





## Installation & Setup
### 1. Install ROS2 Humble and TurtleBot3 Simulation

Ensure you have ROS2 Humble installed:
```bash
sudo apt update
sudo apt install ros-humble-desktop
```
Install TurtleBot3 and Gazebo simulation

### 2. Clone the Repository

Navigate to your ROS2 workspace and clone the repository:
```bash

# Create workspace if not exists
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src

# Clone required packages
git clone https://github.com/ROBOTIS-GIT/turtlebot3.git -b humble-devel
git clone https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git -b humble-devel


cd ~/ros2_ws/src
git clone https://github.com/Thepavan3/Custom-DWA-Local-Planner-in-ROS2-Humble.git
```
### 3. Build the Package
```bash


cd ~/ros2_ws
rm -rf build install log
colcon build --symlink-install
source install/setup.bash

```
### 4. Launch the Simulation


#### Terminal 1 – Launch Gazebo with TurtleBot3
```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```
This will launch Gazebo with TurtleBot3 in turtlebot3_world.

#### Terminal 2 – Run the DWA Planner
```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
export TURTLEBOT3_MODEL=burger
ros2 run custom_dwa_planner dwa_planner
```
It will start the Custom DWA Planner and send the robot to required goal (2, 1).

    For Example (2, 1)

#### Terminal 3 – Optional: Visualize Trajectories in RViz

    rviz2

1. Set Fixed Frame: odom.
2. Add MarkerArray display.

Launch RViz to visualize the robot, path, and obstacles.



## Running the Simulation

A helper script is provided to launch everything at once.

1. Make the script executable

       chmod +x ~/run_turtlebot3.sh
   

2. Run the script

       ./run_turtlebot3.sh


This will:

- Launch Gazebo with TurtleBot3 in turtlebot3_world.

- Start the Custom DWA Planner and automatically send the goal (2, 1).

- Launch RViz to visualize the robot, path, and obstacles.

## Script Breakdown

run_turtlebot3.sh
```bash
#!/bin/bash

# Terminal 1: Gazebo
gnome-terminal -- bash -c "
source /opt/ros/humble/setup.bash;
source ~/ros2_ws/install/setup.bash;
export TURTLEBOT3_MODEL=burger;
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py;
exec bash
"

sleep 5

# Terminal 2: DWA Planner with automatic goal
gnome-terminal -- bash -c "
source /opt/ros/humble/setup.bash;
source ~/ros2_ws/install/setup.bash;
export TURTLEBOT3_MODEL=burger;
echo '2 1' | ros2 run custom_dwa_planner dwa_planner;
exec bash
"

# Terminal 3: RViz
gnome-terminal -- bash -c "
source /opt/ros/humble/setup.bash;
source ~/ros2_ws/install/setup.bash;
rviz2;
exec bash
"
```

## Visualization

RViz shows:

- Robot position
- Local planner trajectory
- Obstacles & sensor data


## Known Issues & Future Work

> ⚠️ Note: The planner is still under development. While it successfully navigates and avoids obstacles, the trajectories are not always smooth and the obstacle avoidance behavior still requires further tuning and optimization.

- Add global planner & SLAM integration.
- Test with multiple goals.
- Extend to TurtleBot3 Waffle.



## Results & Visualization  

### Simulation Snapshots  
<img width="1920" height="1080" alt="Working project" src="https://github.com/user-attachments/assets/50bc8f7d-3ad4-4584-baa8-2aac8129961f" />

### Demonstration Video  

https://github.com/user-attachments/assets/70816e07-5386-4467-8dda-2ad74806dd29


