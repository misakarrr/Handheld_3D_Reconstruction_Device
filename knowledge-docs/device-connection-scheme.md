# Device Connection Scheme

[中文](../知识文档/设备连接方案.md) | English

## Hardware Connection Diagram

![](assets/device-connection-scheme/file-20260519111600349.png)

MID360 function cable pin 8 connects to STM32 PB5, pin 10 connects to PA9.

### MID360 LiDAR

1. Power cables connected separately to power supply
2. Ethernet cable connected to host device
3. Function cables 8, 10 connected to STM32 PB5, PA9 for hardware time synchronization

### Hikvision Industrial Camera

1. Power cable connected to host for power supply
2. Signal function cable line0 signal wire 2 connected to STM32 A1 for external 10Hz PWM signal, wire 5 connected to ground

### 7" Capacitive Touch Screen

Connected to Jetson Nano via HDMI and USB cables.

### Jetson Nano

Connected to battery power, MID360 ethernet, screen, and camera power cables.

### STM32

Connected to Nano host via microUSB for power, connected to MID360 and Hikvision camera signal cables for time synchronization.

## Initial Bracket Design

![](assets/device-connection-scheme/file-20260519111615119.png)
*Note: All holes are 3mm diameter*

## Hardware Improvement Research

### Issues

1. Heavy cables at rear cause center of gravity shift, making device unstable on flat surfaces
2. MID360 needs ~12° downward angle for better front coverage
3. Messy cables, large volume, unstable connections
4. Need space for display screen

### Solutions

1. Enlarge base area for stability
2. Tilt top connection for 22.5° angle
3. Add screen mounting position

## New Bracket Design

![](assets/device-connection-scheme/file-20260519111747970.png)
![](assets/device-connection-scheme/file-20260519111753662.png)
![](assets/device-connection-scheme/file-20260519111759694.png)
![](assets/device-connection-scheme/file-20260519111817253.png)

Device now sits stably on flat surfaces. MID360 LiDAR tilted forward 22.5°, providing ~30° downward angle.