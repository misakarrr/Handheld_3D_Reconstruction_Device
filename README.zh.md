# 手持三维重建设备

[English](README.md) | 中文

基于 Jetson Nano 和 FAST-LIVO2 算法的手持三维重建设备。

## 项目简介

本项目旨在搭建一套低成本、便携式的手持三维重建系统。设备集成了激光雷达（LiDAR）、工业相机和惯性测量单元（IMU），通过 FAST-LIVO2 开源算法实现实时三维点云重建。整套系统基于 Jetson Nano 边缘计算平台，支持移动作业，适用于室内/室外场景的快速三维建模。

## 硬件设备

| 设备 | 型号 | 说明 |
|------|------|------|
| 计算平台 | Jetson Nano | 主控单元，运行 Ubuntu 系统与算法 |
| 相机 | 海康工业相机 MV-CU013-A0UC | 6mm 镜头，提供彩色图像 |
| 激光雷达 | Livox MID360 | 提供三维点云数据 |
| 微控制器 | STM32F103C8T6 | 负责雷达与相机的时间同步 |
| 电池 | LIPO 锂电池 | 为整套设备供电 |
| 显示屏 | 7寸电容触摸屏 | 通过 HDMI 连接，用于实时监视 |

### 线材

- USB3.0 转 Micro-B 线
- Basler 相机 6Pin 触发线
- M12 一分三功能线
- HDMI 数据线

## 系统架构

设备通过 STM32 产生 PWM 信号，实现激光雷达与相机的硬件时间同步。Jetson Nano 通过网口接收雷达数据，通过 USB 接收相机图像，运行 FAST-LIVO2 算法进行实时建图。整套系统由 LIPO 电池供电，显示屏用于实时查看重建效果。

## FAST-LIVO2 算法简介

FAST-LIVO2 是由香港大学 MARS 实验室开发的开源激光雷达-惯性-视觉里程计算法。该算法融合了 LiDAR、IMU 和相机三种传感器数据，能够实现高精度、鲁棒的实时三维重建。其核心特点包括：

- **多传感器融合**：紧密耦合 LiDAR 点云、IMU 惯性数据和相机图像，提升定位与建图精度
- **实时性**：针对嵌入式平台（如 Jetson Nano）进行了优化，支持实时运行
- **鲁棒性**：在光照变化、纹理缺失等复杂场景下仍能保持稳定性能
- **轻量化**：算法设计轻量，适合在资源受限的边缘设备上部署

源仓库：

FAST-LIVO2：[https://github.com/hku-mars/FAST-LIVO2](https://github.com/hku-mars/FAST-LIVO2.git)

LIV_handheld：[https://github.com/xuankuzcr/LIV_handhold](https://github.com/xuankuzcr/LIV_handhold.git)

## 知识文档目录

本仓库包含以下技术文档，记录了从硬件选型到算法运行的完整过程：

1. [硬件设备](知识文档/硬件设备.md) - 设备清单与线材说明
2. [环境搭建与驱动调试](知识文档/环境搭建与驱动调试.md) - Jetson Nano 系统安装、ROS 环境配置、雷达与相机驱动安装
3. [设备连接方案](知识文档/设备连接方案.md) - 硬件连接示意图、支架设计与改进
4. [海康工业相机内参标定](知识文档/海康工业相机内参标定.md) - 使用 ROS 标定工具包进行相机内参标定
5. [外参标定——FAST-Calib](知识文档/外参标定——FAST-Calib.md) - 使用 FAST-Calib 算法进行雷达-相机联合标定
6. [FAST-LIVO2 算法运行](知识文档/FAST-LIVO2算法运行.md) - 算法配置文件修改与启动建图流程

## 3D打印支架 (CAD Models)

本项目包含为各硬件模块定制的手持设备组装支架，所有的结构件图纸均开源，可以直接进行3D打印。相关模型文件位于 [`3d-printed-bracket`](./3d-printed-bracket/) 目录下：

- **SolidWorks 源文件**：包含 `base.SLDPRT`、`camera-mount.SLDPRT`、`part3-screen.SLDPRT` 等零件文件，以及整体的装配体 `assembly2.SLDASM`。方便有需求的开发者进行二次修改。
- **STL 打印文件**：位于 [`3d-printed-bracket/STL`](./3d-printed-bracket/STL/) 目录下，可直接导入切片软件（如 Cura, PrusaSlicer 等）进行3D打印。

**打印建议**：
* 推荐材料：PLA+ 或 PETG（需保证一定的结构强度以支撑雷达与电池）
* 组装说明可参考知识文档中的 [设备连接方案](知识文档/device-connection-scheme.md)。

## 快速开始

1. 按照 [环境搭建与驱动调试](知识文档/environment-setup-and-driver-debugging.md) 配置 Jetson Nano 系统环境
2. 按照 [设备连接方案](知识文档/device-connection-scheme.md) 连接硬件
3. 按照 [海康工业相机内参标定](知识文档/hikvision-camera-intrinsic-calibration.md) 完成相机内参标定
4. 按照 [外参标定——FAST-Calib](知识文档/extrinsic-calibration-fast-calib.md) 完成雷达-相机联合标定
5. 按照 [FAST-LIVO2 算法运行](知识文档/fast-livo2-algorithm-running.md) 启动建图

## 致谢

- [FAST-LIVO2](https://github.com/hku-mars/FAST-LIVO2) - 开源激光雷达-惯性-视觉里程计算法
- [FAST-Calib](https://github.com/hku-mars/FAST-Calib) - 开源激光雷达-相机标定工具
- [Livox SDK2](https://github.com/Livox-SDK/Livox-SDK2) - Livox 激光雷达 SDK
- [livox_ros_driver2](https://github.com/Livox-SDK/livox_ros_driver2) - Livox ROS 驱动
- [mvs_ros_driver](https://github.com/HIKROBOT/mvs_ros_driver) - 海康工业相机 ROS 驱动