# Handheld 3D Reconstruction Device

English | [中文](README.zh.md)

A handheld 3D reconstruction device based on Jetson Nano and FAST-LIVO2 algorithm.

## Project Overview

This project aims to build a low-cost, portable handheld 3D reconstruction system. The device integrates LiDAR, industrial camera, and IMU, using the open-source FAST-LIVO2 algorithm for real-time 3D point cloud reconstruction. The entire system is based on the Jetson Nano edge computing platform, supporting mobile operations for rapid 3D modeling of indoor/outdoor scenes.

## Hardware Devices

| Device | Model | Description |
|--------|-------|-------------|
| Computing Platform | Jetson Nano | Main controller running Ubuntu system and algorithm |
| Camera | Hikvision MV-CU013-A0UC | 6mm lens, provides color images |
| LiDAR | Livox MID360 | Provides 3D point cloud data |
| Microcontroller | STM32F103C8T6 | Handles time synchronization between LiDAR and camera |
| Battery | LIPO | Powers the entire device |
| Display | 7" Capacitive Touch Screen | Connected via HDMI for real-time monitoring |

### Cables

- USB3.0 to Micro-B cable
- Basler camera 6Pin trigger cable
- M12 1-to-3 function cable
- HDMI cable

## System Architecture

The device uses STM32 to generate PWM signals for hardware time synchronization between LiDAR and camera. Jetson Nano receives LiDAR data via Ethernet and camera images via USB, running FAST-LIVO2 algorithm for real-time mapping. The entire system is powered by LIPO battery, with display for real-time reconstruction monitoring.

## FAST-LIVO2 Algorithm Overview

FAST-LIVO2 is an open-source LiDAR-Inertial-Visual Odometry algorithm developed by the MARS Lab at the University of Hong Kong. The algorithm fuses LiDAR, IMU, and camera data to achieve high-precision, robust real-time 3D reconstruction. Key features include:

- **Multi-sensor Fusion**: Tightly couples LiDAR point clouds, IMU inertial data, and camera images to improve localization and mapping accuracy
- **Real-time Performance**: Optimized for embedded platforms (like Jetson Nano), supporting real-time operation
- **Robustness**: Maintains stable performance in complex scenarios with lighting changes and textureless areas
- **Lightweight**: Algorithm design is lightweight, suitable for deployment on resource-constrained edge devices

Source repositories:

FAST-LIVO2: [https://github.com/hku-mars/FAST-LIVO2](https://github.com/hku-mars/FAST-LIVO2.git)

LIV_handheld: [https://github.com/xuankuzcr/LIV_handhold](https://github.com/xuankuzcr/LIV_handhold.git)

## Documentation Directory

This repository contains the following technical documents, recording the complete process from hardware selection to algorithm operation:

1. [Hardware Devices](knowledge-docs/hardware.md) - Device list and cable descriptions
2. [Environment Setup and Driver Debugging](knowledge-docs/environment-setup-and-driver-debugging.md) - Jetson Nano system installation, ROS environment configuration, LiDAR and camera driver installation
3. [Device Connection Scheme](knowledge-docs/device-connection-scheme.md) - Hardware connection diagrams, bracket design and improvements
4. [Hikvision Camera Intrinsic Calibration](knowledge-docs/hikvision-camera-intrinsic-calibration.md) - Using ROS calibration toolkit for camera intrinsic calibration
5. [Extrinsic Calibration - FAST-Calib](knowledge-docs/extrinsic-calibration-fast-calib.md) - Using FAST-Calib algorithm for LiDAR-camera joint calibration
6. [FAST-LIVO2 Algorithm Running](knowledge-docs/fast-livo2-algorithm-running.md) - Algorithm configuration file modification and mapping startup process

## 3D Printed Bracket (CAD Models)

This project includes custom handheld device assembly brackets for each hardware module. All structural drawings are open-source and can be directly 3D printed. Related model files are located in the [`3d-printed-bracket`](./3d-printed-bracket/) directory:

- **SolidWorks Source Files**: Contains part files like `base.SLDPRT`, `camera-mount.SLDPRT`, `part3-screen.SLDPRT`, and assembly file `assembly2.SLDASM`. Convenient for developers to make secondary modifications.
- **STL Print Files**: Located in [`3d-printed-bracket/STL`](./3d-printed-bracket/STL/) directory, can be directly imported into slicing software (like Cura, PrusaSlicer, etc.) for 3D printing.

**Printing Recommendations**:
* Recommended materials: PLA+ or PETG (ensure sufficient structural strength to support LiDAR and battery)
* Assembly instructions can be found in the [Device Connection Scheme](knowledge-docs/device-connection-scheme.md) documentation.

## Quick Start

1. Configure Jetson Nano system environment according to [Environment Setup and Driver Debugging](knowledge-docs/environment-setup-and-driver-debugging.md)
2. Connect hardware according to [Device Connection Scheme](knowledge-docs/device-connection-scheme.md)
3. Complete camera intrinsic calibration according to [Hikvision Camera Intrinsic Calibration](knowledge-docs/hikvision-camera-intrinsic-calibration.md)
4. Complete LiDAR-camera joint calibration according to [Extrinsic Calibration - FAST-Calib](knowledge-docs/extrinsic-calibration-fast-calib.md)
5. Start mapping according to [FAST-LIVO2 Algorithm Running](knowledge-docs/fast-livo2-algorithm-running.md)

## Acknowledgments

- [FAST-LIVO2](https://github.com/hku-mars/FAST-LIVO2) - Open-source LiDAR-Inertial-Visual Odometry algorithm
- [FAST-Calib](https://github.com/hku-mars/FAST-Calib) - Open-source LiDAR-camera calibration tool
- [Livox SDK2](https://github.com/Livox-SDK/Livox-SDK2) - Livox LiDAR SDK
- [livox_ros_driver2](https://github.com/Livox-SDK/livox_ros_driver2) - Livox ROS driver
- [mvs_ros_driver](https://github.com/HIKROBOT/mvs_ros_driver) - Hikvision industrial camera ROS driver