# Hikvision Camera Intrinsic Calibration

[中文](../知识文档/海康工业相机内参标定.md) | English

## Introduction

This document describes how to use the ROS camera calibration toolkit to calibrate the Hikvision industrial camera intrinsic parameters.

## Prerequisites

### Hardware Requirements

- Hikvision industrial camera
- Checkerboard calibration pattern

### Software Requirements

```bash
sudo apt install ros-noetic-camera-calibration
```

Camera SDK: [Hikrobotics](https://www.hikrobotics.com/)

## Calibration Process

### Install Hikvision Camera Driver

1. Create workspace:
```bash
mkdir -p ~/hikrobotics_camera_ws/src
```

2. Clone driver:
```bash
cd ~/hikrobotics_camera_ws/src
git clone https://github.com/gloryhry/HIKRobotics-Camera-ROS-Driver.git
```

3. Modify configuration files (camera.yaml, ost.yaml) with your camera serial number and resolution

4. Compile:
```bash
cd ~/hikrobotics_camera_ws
catkin_make
```

### Launch Camera

```bash
cd ~/hikrobotics_camera_ws
source devel/setup.bash
roslaunch hik_camera_driver camera.launch
```

### Camera Calibration

1. Open rviz and add camera topic `/camera/image/image`

2. Run calibration program:
```bash
rosrun camera_calibration cameracalibrator.py --size 14x10 --square 0.05 image:=/camera/image
```

3. Follow software instructions to complete calibration