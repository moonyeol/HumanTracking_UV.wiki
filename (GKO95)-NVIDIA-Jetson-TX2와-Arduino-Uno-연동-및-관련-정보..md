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

## ROS 설치
본 절차는 JetPack 4.2에 시도하였으며, JetPack 4.2.2에는 시도되지 않았다.

임베디드 리눅스 위키(eLinux)에는 Jetson에 설치할 수 있는 라이브러리 등을 소개하고 요구사항 및 설치법을 소개한다. ROS 부문에서는 JetPack 4.2는 지원한다고 하였으나, 4.2.2는 잘 모르겠다.


## `catkin`