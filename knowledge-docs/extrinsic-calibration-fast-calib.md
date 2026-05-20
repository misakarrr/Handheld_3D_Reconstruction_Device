# Extrinsic Calibration - FAST-Calib

[中文](../知识文档/外参标定——FAST-Calib.md) | English

## Introduction

This document describes how to use FAST-Calib algorithm for extrinsic calibration between LiDAR and camera.

https://github.com/hku-mars/FAST-Calib

![](assets/extrinsic-calibration-fast-calib/file-20260519141915957.png)

## Environment Requirements (Virtual Machine)

```
Ubuntu 20.04
ROS1 Noetic
PCL 1.10
OpenCV 4.2
```

## Algorithm Deployment

```bash
cd calib_ws/src
git clone https://github.com/hku-mars/FAST-Calib.git
cd calib_ws
catkin_make
```

## Running Official Examples

![](assets/extrinsic-calibration-fast-calib/file-20260519141941980.png)

Note: Official examples don't include MID360 multi-view data packages. For testing, single-view calibration can be used, but for actual device calibration, record multi-view rosbag for fusion calibration.

## Calibrating with Our Device

![](assets/extrinsic-calibration-fast-calib/file-20260519141957186.png)

### Record Rosbag

Launch LiDAR and camera drivers first, then:
```bash
rosbag record /livox/lidar /livox/imu left_camera/image
```

Requirements:
1. Keep device and calibration board stationary during recording
2. Calibration board should be elevated from ground
3. Device should be 3-5 meters from board, preferably perpendicular
4. Record for 5-10 seconds

### Extract Static Images

```bash
python3 scripts/extract_image_from_bag.py calib_data/data/my_calib.bag
```

### Parameter Configuration

- Camera intrinsics (fx, fy, cx, cy, distortion coefficients)
- Calibration board parameters (marker size, distances)
- Filter parameters (very important)

### Start Calibration

```bash
roslaunch fast_calib calib.launch
```

RViz will open automatically showing:
- White point cloud: original LiDAR data
- Green/red planes: detected calibration board positions
- Terminal output: real-time detection progress and RMSE values

### RMSE Evaluation

- < 1 cm: Excellent
- 1-3 cm: Acceptable
- > 3 cm: Poor, recalibrate

Our result: RMSE = 0.0051m (accurate)

### Output Results

Saved in `output/` directory:
1. single_calib_result.txt: Final calibration results
2. colored_cloud.pcd: Colored point cloud
3. qr_detect.png: Calibration board detection image

## Issues

### Device Startup Issue

Initially lacked display screen, requiring external monitor. Solution: Use remote desktop via NoMachine.

### Point Cloud Format Issue

Recorded bag with wrong point cloud format (Livox custom instead of PointCloud2). Solution: Use rviz_MID360.launch to start LiDAR.