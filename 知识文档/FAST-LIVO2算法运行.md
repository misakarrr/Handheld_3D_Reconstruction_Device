参考教程[Fast-LIVO2复现之Mid360适配](https://gitee.com/gwmunan/ros2/wikis/%E5%AE%9E%E6%88%98%E6%95%99%E7%A8%8B/Fast-LIVO2%E5%A4%8D%E7%8E%B0%E4%B9%8BMid360%E9%80%82%E9%85%8D#%E4%BD%BF%E7%94%A8%E8%AE%BE%E5%A4%87)

# 更改参数

Fast Livo2的结构目录介绍：

![](assets/FAST-LIVO2算法运行/file-20260519142400086.png)

## 雷达配置文件

在congfig目录下，效仿avia.yaml配置文件，新建mid360.yaml

```YAML
common:
  img_topic: "/left_camera/image"
  lid_topic: "/livox/lidar"
  imu_topic: "/livox/imu"
  img_en: 1
  lidar_en: 1
  ros_driver_bug_fix: false

extrin_calib:
  extrinsic_T: [-0.011, -0.02329, 0.04412] #雷达到 IMU 的平移向量
  extrinsic_R: [1, 0, 0, 0, 1, 0, 0, 0, 1] #雷达到 IMU 的旋转矩阵
  Rcl: [ -0.110782,  -0.993824,  -0.006501, #相机到 LiDAR 的旋转矩阵
         0.038980,   0.002192,  -0.999237,
         0.993080,  -0.110951,   0.038497]
  Pcl: [ -1.176800,  -0.947855,   2.829643] #相机到 LiDAR 的平移向量

time_offset: 
  imu_time_offset: 0.0
  img_time_offset: 0.1
  exposure_time_init: 0.0

preprocess:
  point_filter_num: 1
  filter_size_surf: 0.1
  lidar_type: 1 # Livox Avia LiDAR
  scan_line: 4 #扫描线数量，MID360为4
  blind: 0.8

vio:
  max_iterations: 5
  outlier_threshold: 1000 # 78 100 156 #100 200 500 700 infinite
  img_point_cov: 100 # 100 1000 
  patch_size: 8
  patch_pyrimid_level: 4
  normal_en: true
  raycast_en: false
  inverse_composition_en: false
  exposure_estimate_en: true
  inv_expo_cov: 0.1

imu:
  imu_en: true
  imu_int_frame: 30
  acc_cov: 0.5 # 0.2
  gyr_cov: 0.3 # 0.5
  b_acc_cov: 0.0001 # 0.1
  b_gyr_cov: 0.0001 # 0.1

lio:
  max_iterations: 5
  dept_err: 0.02
  beam_err: 0.05
  min_eigen_value: 0.0025 # 0.005
  voxel_size: 0.5
  max_layer: 2
  max_points_num: 50
  layer_init_num: [5, 5, 5, 5, 5]

local_map:  
  map_sliding_en: false
  half_map_size: 100
  sliding_thresh: 8

uav:
  imu_rate_odom: false
  gravity_align_en: false

publish:
  dense_map_en: true
  pub_effect_point_en: false 
  pub_plane_en: false
  pub_scan_num: 1
  blind_rgb_points: 0.0

evo:
  seq_name: "CBD_Building_01"
  pose_output_en: false

pcd_save:
  pcd_save_en: false
  colmap_output_en: false # need to set interval = -1
  filter_size_pcd: 0.15
  interval: -1
  # how many LiDAR frames saved in each pcd file;
  # -1 : all frames will be saved in ONE pcd file, may lead to memory crash when having too much frames.
```

修改部分：

```
extrin_calib:
  extrinsic_T: [-0.011, -0.02329, 0.04412] #雷达到 IMU 的平移向量
  extrinsic_R: [1, 0, 0, 0, 1, 0, 0, 0, 1] #雷达到 IMU 的旋转矩阵
  Rcl: [ -0.110782,  -0.993824,  -0.006501, #相机到 LiDAR 的旋转矩阵
         0.038980,   0.002192,  -0.999237,
         0.993080,  -0.110951,   0.038497]
  Pcl: [ -1.176800,  -0.947855,   2.829643] #相机到 LiDAR 的平移向量
```

```
  lidar_type: 1 # Livox Avia LiDAR
  scan_line: 4 #扫描线数量，MID360为4
```

## 相机配置文件

在congfig目录下，效仿camara_pinhole.yaml配置文件，新建camara_pinhole_mid360.yaml两个文件

```YAML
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

## 主启动文件

效仿mapping_avia.launch新建一个mapping_mid360.launch文件

```XML
<launch>
<!-- Launch file for Livox AVIA LiDAR -->

    <arg name="rviz" default="true" />

    <rosparam command="load" file="$(find fast_livo)/config/mid360.yaml" />

    <node pkg="fast_livo" type="fastlivo_mapping" name="laserMapping" output="screen">
        <rosparam file="$(find fast_livo)/config/camera_pinhole_mid360.yaml" />
    </node>
    
    <group if="$(arg rviz)">
        <node launch-prefix="nice" pkg="rviz" type="rviz" name="rviz" args="-d $(find fast_livo)/rviz_cfg/fast_livo2.rviz" />
    </group>
    
    <node pkg="image_transport" type="republish" name="republish" args="compressed in:=/left_camera/image raw out:=/left_camera/image" output="screen" respawn="true"/>

launch-prefix="gdb -ex run --args"
launch-prefix="valgrind --leak-check=full"
</launch>   
```

修改部分：

```
<rosparam command="load" file="$(find fast_livo)/config/mid360.yaml" />
```

```
<rosparam file="$(find fast_livo)/config/camera_pinhole_mid360.yaml" />
```

# 启动建图

## 启动雷达和相机驱动

```Bash
roslaunch livox_ros_driver2 msg_MID360.launch #先启动雷达
roslaunch mvs_ros_driver mvs_camera_trigger.launch #再启动相机
```

## 启动主节点

```Bash
roslaunch fast_livo mapping_mid360.launch
```

# 问题

## 没有显示出点云和图像

### 问题描述：

![](assets/FAST-LIVO2算法运行/file-20260519142444927.png)

### 问题分析：

可能的原因：雷达和相机的时间戳没有同步

![](assets/FAST-LIVO2算法运行/file-20260519142501747.png)

![](assets/FAST-LIVO2算法运行/file-20260519142507256.png)

![](assets/FAST-LIVO2算法运行/file-20260519142512937.png)

![](assets/FAST-LIVO2算法运行/file-20260519142518430.png)

经过反复的检查，都没有在/home/scswcj/下找到timeshare，因此怀疑是雷达驱动的问题

源代码中有这一部分：

![](assets/FAST-LIVO2算法运行/file-20260519142528657.png)

但是我查看在nano上安装的雷达驱动的代码，发现没有这一部分

![](assets/FAST-LIVO2算法运行/file-20260519142536071.png)

因此我才发觉可能是我在安装雷达驱动的时候安装了Livox官方的livox_ros_driver2，而没有安装FAST-LIVO2官方提供的修改后的livox_ros_driver2，所以雷达驱动在启动时不会创建timeshare文件，导致时间同步错误。

### 解决办法：

重新安装雷达驱动。

![](assets/FAST-LIVO2算法运行/file-20260519142557318.png)

安装完成后再启动驱动，发现timehshare文件成功创建。

![](assets/FAST-LIVO2算法运行/file-20260519142605390.png)

时间同步也成功了。

![](assets/FAST-LIVO2算法运行/file-20260519142611076.png)

再启动建图，发现成功了。

![](assets/FAST-LIVO2算法运行/file-20260519142617027.png)