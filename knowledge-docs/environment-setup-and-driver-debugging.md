# Environment Setup and Driver Debugging

[中文](../知识文档/环境搭建与驱动调试.md) | English

## Introduction

This document describes how to configure the system environment on Jetson Nano to correctly launch the LiDAR and camera.

## Jetson Nano System Installation

### Flashing Tutorial

The flashing process for BASE-A and BASE-B are different, mainly due to SD card vs eMMC. The following tutorial uses BASE-B as an example.

#### Hardware Requirements:

1. Personal computer
2. Jetson power supply
3. Micro-USB data cable
4. Jumper cap

#### Software Requirements:

1. Install VMWare virtual machine on your computer, with Ubuntu 18.04 inside
2. Download [NVIDIA SDK Manager](https://developer.nvidia.com/sdk-manager) (the .deb version)

#### Flashing Process:

1. Install and launch SDK Manager
2. Connect Jetson Nano (short FC REC and GND with jumper cap)
3. Start flashing (uncheck Host Machine)
4. After flashing, remove jumper and complete Ubuntu installation

## Remote Connection

Configure a wireless network card for Nano. Use NoMachine for remote desktop (recommended over VNC).

## Environment Configuration

```
Ubuntu 18.04
ROS1 Melodic
PCL 1.8
Eigen 3.3.4
OpenCV 4.2
```

### ROS Installation

Recommended: [ROS one-click installation](https://blog.csdn.net/m0_73745340/article/details/135281023)

### Library Installation

- **PCL and Eigen**: Included with system
- **OpenCV**: Download from [opencv.org](https://opencv.org/releases/) (version 4.2 required for FAST-LIVO2)
- **Sophus**: May require fixing compilation errors
- **Vikit**: Required for FAST-LIVO2

## LiDAR and Camera Driver Installation

### LiDAR Driver

1. Install Livox-SDK2
2. Install livox_ros_driver2 (clone from official repository)

### Camera Driver

1. Install mvs_ros_driver
2. Requires MVS client version 2.1.2

## Common Issues

- **exit code -11**: See [LIV_handhold issue #58](https://github.com/xuankuzcr/LIV_handhold/issues/58)
- **exit code -6**: Check camera external trigger mode and wiring connections