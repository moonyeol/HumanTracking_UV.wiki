# NVIDIA JETSON TX2
본 내용은 NVIDIA Jetson TX2에 대한 정보를 포함한다.

## J17 UART 직렬통신 모듈
NVIDIA Jetson TX2의 J17 직렬통신 모듈은 `/sys/class/tty/ttyTHS2`에서 접속할 수 있다. 그러나 본 파일은 카메라 모듈과도 관계가 있으므로 제대로 작동이 되지 않으면 카메라 모듈을 제거하고 시도해 보도록 한다.
> 참조: *NVIDIA 포럼 - [tx2-uarts](https://devtalk.nvidia.com/default/topic/1001264/jetson-tx2/tx2-uarts/)*

```shell
sudo su
echo (value) > /dev/ttyTHS2
```

# ROS
ROS(Robot Operating System)은 로봇과 같은 다양한 기계적 장치를 제어하는데 사용되는 미들웨어(middleware)이다.

## ROS Installation
The installation has been proven on JetPack 4.2 and is presumed to be work fine on JetPack 4.2.2 as well. For installation of ROS, refer to the eLinux.org which provides information and database related to Linux for embedded system.

Following is the copy of instruction provided by eLinux.org for installing Melodic ROS under JetPack 4.2.
```makefile
# enable all Ubuntu packages:
$ sudo apt-add-repository universe
$ sudo apt-add-repository multiverse
$ sudo apt-add-repository restricted

# add ROS repository to apt sources
$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
$ sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654

# install ROS Base
$ sudo apt-get update
$ sudo apt-get install ros-melodic-ros-base

# add ROS paths to environment
$ sudo sh -c 'echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc'
$ source ~/.bashrc
```

This installs ROS package, build (presumably, catkin for `catkin_make` command), and communication library only.

## RPLidar Install

Packages needed to run RPLidar A1 is not included and requires separate installation. Although packages for ROS can be installed using `sudo apt install` command, official RPLidar website recommend building the package based on the GitHub *[robopeak/rplidar_ros](https://github.com/robopeak/rplidar_ros)*.

Before proceeding, make sure to create catkin workspace directory as follows:
```makefile
mkdir -p ~/catkin_ws/src
```
This is very crucial as `catkin_make` command which is used to build the ROS packages specifically does not work elsewhere but only at `~/catkin_ws/` if left for the default setting. All the ROS packages that need to be built should be cloned to the source directory. For this example:
```makefile
cd ~/catkin_ws/src
git clone https://github.com/robopeak/rplidar_ros
```

To build the package(s), simply move back to the root of catkin workspace and execute the build command.
```makefile
cd ~/catkin_ws
catkin_make
```
명령어 `catkin_make`가 구체적으로 어떻게 동작하는지는 [여기](http://wiki.ros.org/catkin/commands/catkin_make) 문서에서 확인할 수 있다. 요약하자면, 두 개의 명령어 `cmake`와 `make`를 하나의 명령어로 통합시킨 것으로 볼 수 있다. rplidar_ros를 빌드하였으면 결과적으로 rplidarNode 및 rplidarNodeClient를 빌드하였다고 나타난다. This creates two directories: `build` and `devel`(development). As you may have guessed, `build` directory is where the sources (aka. ros packages) are built.

After the build follows installation. This too works almost like `make install` command but in catkin counterpart.
```makefile
cd ~/catkin_ws
catkin_make install
```
This will create a file called `install` directory. Inside contains `setup.bash`, just like `devel`.

Before running RPLidar, sourcing `setup.bash` is needed which overlay either install or development space onto the environment. Note you should use either the install space or the devel space, not both at the same time. The devel space is useful when you are developing on the packages in your workspace because then you don't have to invoke the install target each time, which is particularly useful when developing on Python or when running tests.

The install space is useful when you are ready to distribute or 'install' the packages in your workspace.

RPLidar A1 activation code and its result:
```makefile
$ roslaunch rplidar_ros view_rplidar.launch
... logging to /home/gko95/.ros/log/a4dc6c52-daa9-11e9-ba2b-6c299583e07d/roslaunch-ubuntu-l-gko95-2398.log
Checking log directory for disk usage. This may take awhile.
Press Ctrl-C to interrupt
Done checking log file disk usage. Usage is <1GB.

started roslaunch server http://ubuntu-l-gko95:43015/

SUMMARY
========

PARAMETERS
 * /rosdistro: melodic
 * /rosversion: 1.14.3
 * /rplidarNode/angle_compensate: True
 * /rplidarNode/frame_id: laser
 * /rplidarNode/inverted: False
 * /rplidarNode/serial_baudrate: 115200
 * /rplidarNode/serial_port: /dev/ttyUSB0

NODES
  /
    rplidarNode (rplidar_ros/rplidarNode)
    rviz (rviz/rviz)

auto-starting new master
process[master]: started with pid [2409]
ROS_MASTER_URI=http://localhost:11311

setting /run_id to a4dc6c52-daa9-11e9-ba2b-6c299583e07d
process[rosout-1]: started with pid [2424]
started core service [/rosout]
process[rplidarNode-2]: started with pid [2429]
ERROR: cannot launch node of type [rviz/rviz]: rviz
ROS path [0]=/opt/ros/melodic/share/ros
ROS path [1]=/home/gko95/catkin_ws/src
ROS path [2]=/opt/ros/melodic/share
[ INFO] [1568875776.838766886]: RPLIDAR running on ROS package rplidar_ros. SDK Version:1.9.0
RPLIDAR S/N: 53919AF0C5E29DD2B6E39DF5D0423116
[ INFO] [1568875779.348158915]: Firmware Ver: 1.24
[ INFO] [1568875779.348201830]: Hardware Rev: 5
[ INFO] [1568875779.349635031]: RPLidar health status : 0
[ INFO] [1568875779.896687540]: current scan mode: Express, max_distance: 12.0 m, Point number: 4.0K , angle_compensate: 1

```



http://wiki.ros.org/catkin/Tutorials/workspace_overlaying

Explanation on sourcing file on every new terminal.
https://answers.ros.org/question/206876/how-often-do-i-need-to-source-setupbash/