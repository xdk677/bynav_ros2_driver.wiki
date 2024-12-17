# ROS2的使用
## ros2安装
https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html
## 1、环境验证：
### 一个命令栏发送：
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_cpp talker
### 一个命令栏监听：
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_py listener

2、  解压文件及编译

解压后的文件夹

配置NMEA语句输出

配置其他语句输出

配置网口或者串口参数，组合导航IMU参数

配置差分
Set up your environment by sourcing the following file.
# Replace ".bash" with your shell if you're not using bash
# Possible values are: setup.bash, setup.sh, setup.zsh
source /opt/ros/humble/setup.bash

# 安装依赖
运行脚本文件 install_dependencies.sh
1. 在线安装
./install_dependencies.sh online

2. 离线安装
./install_dependencies.sh offline

# 编译
运行脚本文件 build.sh
bash build.sh



# 加载环境
. install/setup.bash

# 运行
支持串口和网口两种通信方式
1. 串口
ros2 launch bynav_ros_driver connect_tty.launch.py

2. 网口
ros2 launch bynav_ros_driver connect_net.launch.py


在 launch 文件中可以修改串口和网口连接信息
在config文件夹下的ntrip_parameters.yaml文件中可以启用ntrip和配置ntrip相关参数。
**注意：**
1. 修改完源码中的配置文件后需要重新运行下脚本文件 build.sh
2. 如果需要使用IMU的相关数据，那么使用前需要根据具体的IMU型号在 launch 文件中配置 IMU 频率以及 gyro 和 acc 的 scale
3. 如果脚本文件无法执行，可以通过下面的指令增加可执行权限
```shell
chmod +x build.sh
chmod +x [install_dependencies.sh](https://install_dependencies.sh/)

正常运行
使用Foxglove查看结果
https://docs.foxglove.dev/docs/connecting-to-data/ros-foxglove-bridge/

