# 简介

本文档介绍如何使用FAST-Calib算法来进行外参标定

https://github.com/hku-mars/FAST-Calib

![](assets/外参标定——FAST-Calib/file-20260519141915957.png)

# 环境条件与算法部署

## 环境条件（虚拟机）

```
Ubuntu 20.04

ROS1 noetic

PCL 1.10

OpenCV 4.2
```

## 算法部署

在工作空间calib_ws下拉取源码：

```Plain
cd calib_ws/src
git clone https://github.com/hku-mars/FAST-Calib.git
```

（若github速度慢可用https://gitee.com/qqtianyatianya/FAST-Calib）

运行以下代码编译：

```Plain
cd calib_ws
catkin_make 
```

# 运行官方示例

（教程参考：[Fast-Calib 多款Livox雷达与RGB相机标定记录](https://blog.csdn.net/nenchoumi3119/article/details/151068882?ops_request_misc=%257B%2522request%255Fid%2522%253A%252222f223fb6b2173b370059d7d05c2cea6%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=22f223fb6b2173b370059d7d05c2cea6&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~top_positive~default-1-151068882-null-null.142^v102^pc_search_result_base8&utm_term=FAST-Calib&spm=1018.2226.3001.4187)）

![](assets/外参标定——FAST-Calib/file-20260519141941980.png)

这里重点讲一下基于mid360的标定，官方示例中没有提供mid360的多视角数据包，因此测试时我们既可以只进行单视角的一次标定，也可以尝试单视角标定多次再融合，但是之后在进行我们自己设备的标定时要录制多视角的bag再进行融合标定。

# 用我们自己的设备进行标定

（教程参考:[FAST-Calib 激光雷达与相机联合标定教程 (Docker版)-CSDN博客](https://blog.csdn.net/m0_71265409/article/details/155454640?ops_request_misc=&request_id=&biz_id=102&utm_term=FAST-Calib&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduweb~default-0-155454640.142^v102^pc_search_result_base8&spm=1018.2226.3001.4187)，教程虽是Docker版，但是大致流程是一样的）

![](assets/外参标定——FAST-Calib/file-20260519141957186.png)

使用实验室已有的标定板，经测量，尺寸与官方一致。

## 录制rosbag

先启动雷达（rvizlaunch）和相机的驱动。

再运行如下命令录制rosbag：

```Bash
rosbag record /livox/lidar /livox/imu left_camera/image
```

要求：

1. 录制过程中保持设备和标定板静止。
    
2. 标定板离地有一定距离。
    
3. 设备离标定板3-5米左右，且最好垂直。
    
4. 录制时长5-10秒即可。
    

## 获取静态图像

使用[教程](https://blog.csdn.net/m0_71265409/article/details/155454640?ops_request_misc=&request_id=&biz_id=102&utm_term=FAST-Calib&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduweb~default-0-155454640.142^v102^pc_search_result_base8&spm=1018.2226.3001.4187)提供的脚本`scripts/extract_image_from_bag.py`

```Bash
python3 scripts/extract_image_from_bag.py calib_data/data/my_calib.bag
```

## 参数配置

### 相机内参

![](assets/外参标定——FAST-Calib/file-20260519142019533.png)

- `fx`, `fy`: 焦距 (像素单位)。
    
- `cx`, `cy`: 主点坐标 (图像中心)。
    
- `k1`, `k2`, `p1`, `p2`: 畸变系数。
    

### 标定板参数

![](assets/外参标定——FAST-Calib/file-20260519142028595.png)

- `marker_size`: 二维码边长。
    
- `delta_width/height...`: 标记间的距离。
    
- `circle_radius`: 圆形特征半径。
    

若标定板与官方一致，则无需修改。

### 过滤器参数

这是非常重要的一步。

![](assets/外参标定——FAST-Calib/file-20260519142039148.png)

可以使用官方提供的脚本，路径为`FAST-Calib/scripts/distance_filter_tool.py`。

也可通过播放rosbag，用肉眼对标定板的点云范围进行确认，但是需要多次调整来确定最佳参数。

### 确认输入路径

![](assets/外参标定——FAST-Calib/file-20260519142046956.png)

## 启动标定

运行以下代码：

```Bash
roslaunch fast_calib calib.launch
```

程序启动后会自动打开rviz。你应该能看到：

- 白色点云：原始雷达数据。
    
- 绿色/红色平面：算法检测到的标定板位置。
    
- 终端输出：实时检测进度和 RMSE 误差值。
    

![](assets/外参标定——FAST-Calib/file-20260519142101161.png)

![](assets/外参标定——FAST-Calib/file-20260519142106618.png)

关于 RMSE (均方根误差)：

含义：雷达特征点投影到相机图像后的平均距离误差。

评价标准：

- < 1 cm (0.01m): 极好，精度极高。
    
- 1-3 cm: 一般，可用。
    
- > 3 cm: 较差，建议重做标定或检查内参。
    

本次测量RMSE为0.0051m，说明标定结果准确。

## 输出结果

标定结果默认保存在 `output/` 目录。

![](assets/外参标定——FAST-Calib/file-20260519142115839.png)

输出文件说明：

1. single_calib_result.txt: 最终结果。

![](assets/外参标定——FAST-Calib/file-20260519142130220.png)

2. colored_cloud.pcd: 彩色点云。

使用如下命令查看点云：

```Bash
pcl_viewer colored_cloud.pcd
```

![](assets/外参标定——FAST-Calib/file-20260519142137884.png)

将图像颜色投射到雷达点云上。这是验证标定效果最直观的方式。

3. qr_detect.png: 标定板检测图。

![](assets/外参标定——FAST-Calib/file-20260519142154192.png)

# 问题：

## 设备启动问题

### 问题描述

由于项目初期我们对设备的了解甚少，因此我们对如何启动设备没有概念，原本官方设备是带有一块触摸屏的，但是我们认为这块屏幕仅仅只是用于实时监视重建效果，而我们当时只是想着要尽快把算法复现出来，这些功能之后再去改进，同时不加屏幕也可以简化支架设计，因此我们没有购置屏幕，支架上也没有预留位置，这就导致我们现在要启动设备必须外接显示器，鼠标和键盘才行，启动十分麻烦，同时还不便移动。

### 解决方案

因为再配置屏幕就需要重新设计支架，而当前我们的首要任务还是先把整个流程跑通，所以这个事情只能之后再安排，现在的解决办法是使用远程桌面，首先给nano配置一个无线网卡，然后让电脑和nano连接同一个wifi，就可以实现在电脑上用远程桌面控制nano了。
[环境搭建与驱动调试](环境搭建与驱动调试.md)

## 点云格式问题

### 问题描述

在我们勉强录制完了bag后，我们就打算开始运行算法做标定，但是我们再重新看教程（[Fast_livo2_ros2复现教程](https://blog.csdn.net/qq_62275910/article/details/151625713?ops_request_misc=&request_id=&biz_id=102&utm_term=FAST-Calib&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduweb~default-3-151625713.142^v102^pc_search_result_base8&spm=1018.2226.3001.4187)）的时候发现我们在录制bag的时候点云格式出现了问题。我们用msg_MID360.launch的方式启动了雷达，而这个方式使用的点云格式是livox自定义的点云格式，但是FAST-Calib需要的点云格式是PointCloud2，因此标定算法无法正常进行。

![](assets/外参标定——FAST-Calib/file-20260519142238185.png)

### 解决方案

下次录制bag时要用rviz_MID360.launch这个launch文件来启动雷达。