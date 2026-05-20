# FAST-LIVO2 Algorithm Running

[中文](../知识文档/FAST-LIVO2算法运行.md) | English

## Reference Tutorial

[Fast-LIVO2 Reproduction - Mid360 Adaptation](https://gitee.com/gwmunan/ros2/wikis/%E5%AE%9E%E6%88%98%E6%95%99%E7%A8%8B/Fast-LIVO2%E5%A4%8D%E7%8E%B0%E4%B9%8BMid360%E9%80%82%E9%85%8D#%E4%BD%BF%E7%94%A8%E8%AE%BE%E5%A4%87)

## Parameter Configuration

### LiDAR Configuration File

Create `mid360.yaml` in config directory (similar to avia.yaml):

```yaml
common:
  img_topic: "/left_camera/image"
  lid_topic: "/livox/lidar"
  imu_topic: "/livox/imu"
  img_en: 1
  lidar_en: 1
  ros_driver_bug_fix: false

extrin_calib:
  extrinsic_T: [-0.011, -0.02329, 0.04412]  # LiDAR to IMU translation
  extrinsic_R: [1, 0, 0, 0, 1, 0, 0, 0, 1]  # LiDAR to IMU rotation
  Rcl: [-0.110782, -0.993824, -0.006501,     # Camera to LiDAR rotation
        0.038980, 0.002192, -0.999237,
        0.993080, -0.110951, 0.038497]
  Pcl: [-1.176800, -0.947855, 2.829643]      # Camera to LiDAR translation

preprocess:
  lidar_type: 1      # Livox Avia LiDAR
  scan_line: 4       # MID360 has 4 scan lines
```

### Camera Configuration File

Create `camera_pinhole_mid360.yaml`:

```yaml
cam_model: Pinhole
cam_width: 1280
cam_height: 1024
scale: 0.5
cam_fx: 1294.89
cam_fy: 1294.37
cam_cx: 649.997
cam_cy: 475.041
cam_d0: -0.0976003
cam_d1: 0.14428
cam_d2: -0.00193563
cam_d3: -0.00188539
```

### Main Launch File

Create `mapping_mid360.launch` (similar to mapping_avia.launch):

```xml
<launch>
    <arg name="rviz" default="true" />
    <rosparam command="load" file="$(find fast_livo)/config/mid360.yaml" />
    <node pkg="fast_livo" type="fastlivo_mapping" name="laserMapping" output="screen">
        <rosparam file="$(find fast_livo)/config/camera_pinhole_mid360.yaml" />
    </node>
    <group if="$(arg rviz)">
        <node launch-prefix="nice" pkg="rviz" type="rviz" name="rviz" args="-d $(find fast_livo)/rviz_cfg/fast_livo2.rviz" />
    </group>
    <node pkg="image_transport" type="republish" name="republish" args="compressed in:=/left_camera/image raw out:=/left_camera/image" output="screen" respawn="true"/>
</launch>
```

## Start Mapping

### Launch LiDAR and Camera Drivers

```bash
roslaunch livox_ros_driver2 msg_MID360.launch  # Start LiDAR first
roslaunch mvs_ros_driver mvs_camera_trigger.launch  # Then start camera
```

### Launch Main Node

```bash
roslaunch fast_livo mapping_mid360.launch
```

## Issues

### Point Cloud and Image Not Displaying

**Problem**: No point cloud or image shown in RViz

**Analysis**: Likely time synchronization issue between LiDAR and camera

**Solution**: Reinstall LiDAR driver using FAST-LIVO2's modified version (not official Livox driver). This creates the required `timeshare` file for time synchronization.

After reinstalling:
1. `timeshare` file successfully created
2. Time synchronization successful
3. Mapping runs successfully