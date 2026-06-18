# ROS2 Swarm Robotics Simulation

## Overview

This project demonstrates a swarm robotics simulation developed using ROS2 Humble, Gazebo, and RViz. The objective of the project is to explore decentralized multi-robot coordination where multiple robots operate autonomously in a shared environment while performing collaborative tasks.

The simulation provides a foundation for studying swarm intelligence, autonomous navigation, task allocation, area exploration, and multi-agent coordination. Each robot operates independently while sharing information through ROS2 communication mechanisms.

## Features

* Multi-robot simulation using ROS2 Humble
* Custom robot model developed using URDF/Xacro
* Gazebo-based simulation environment
* RViz visualization and monitoring
* Decentralized swarm architecture
* Scalable framework for multiple robots
* Autonomous navigation and exploration
* ROS2 topic-based communication
* Foundation for task allocation and formation control research

## Technologies Used

### Robotics Framework

* ROS2 Humble
* TF2
* ROS2 Launch System

### Simulation Tools

* Gazebo
* RViz2

### Programming Languages

* Python
* XML (URDF/Xacro)

### Operating System

* Ubuntu 22.04

## Project Structure

```text
swarm_ws_sim/
│
├── src/
│   └── swarm_bot_1/
│       ├── launch/
│       │   └── simulation.launch.py
│       ├── rviz/
│       │   └── swarm_sim.rviz
│       ├── urdf/
│       │   └── robot.urdf.xacro
│       ├── package.xml
│       └── CMakeLists.txt
│
├── build/
├── install/
├── log/
└── README.md
```

## Installation

### Clone Repository

```bash
git clone https://github.com/ProfessionalSingle/swarm_ws_sim.git

cd swarm_ws_sim
```

### Install ROS2 Humble

```bash
sudo apt update

sudo apt install ros-humble-desktop-full -y
```

### Install Required Packages

```bash
sudo apt install ros-humble-gazebo-ros-pkgs -y

sudo apt install ros-humble-xacro -y

sudo apt install ros-humble-joint-state-publisher-gui -y

sudo apt install ros-humble-robot-state-publisher -y
```

### Build Workspace

```bash
source /opt/ros/humble/setup.bash

colcon build --symlink-install
```

### Source Workspace

```bash
source install/setup.bash
```

## Running the Simulation

Launch the robot simulation:

```bash
ros2 launch swarm_bot_1 simulation.launch.py
```

Open RViz for visualization:

```bash
rviz2
```

Load the provided RViz configuration:

```text
swarm_bot_1/rviz/swarm_sim.rviz
```

## Workflow

1. Launch the Gazebo simulation environment.
2. Spawn the custom robot model generated from URDF/Xacro.
3. Publish robot states using Robot State Publisher.
4. Visualize robot motion and sensor information in RViz.
5. Establish ROS2 communication between swarm agents.
6. Execute navigation and coordination behaviors.
7. Monitor swarm performance and robot interactions.

## Applications

* Swarm Robotics Research
* Multi-Robot Coordination
* Autonomous Exploration
* Warehouse Automation
* Search and Rescue Simulations
* Distributed Robotics Systems
* Academic Research and Learning

## Future Improvements

* Multi-robot spawning support
* Autonomous task allocation
* Formation control algorithms
* Reinforcement learning integration
* Decentralized decision-making
* Collaborative mapping
* Dynamic obstacle avoidance
* Real-world deployment on Raspberry Pi and Jetson platforms

## Screenshots

### Gazebo Simulation

Add a screenshot of the Gazebo environment here.

### RViz Visualization

Add a screenshot of the RViz visualization here.

### Robot Model

Add a screenshot of the robot model here.

## Learning Outcomes

Through this project, the following concepts were explored:

* ROS2 package development
* URDF/Xacro robot modeling
* Gazebo simulation
* RViz visualization
* ROS2 launch files
* Robot state publishing
* Multi-agent robotic systems
* Swarm robotics fundamentals


