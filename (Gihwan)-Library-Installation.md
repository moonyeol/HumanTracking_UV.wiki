# 인간추적 무인차량

## 하드웨어 및 소프트웨어



* NVIDIA Jetson Nano
  * Sandisk microSDXC Extreme 64 GB U3 Class-10 A1 V30

## 설치: CUDA 10.0

CUDA 10.0을 설치하기 전에 학습에 사용할 컴퓨터가 CUDA를 사용할 수 있는 여건이 되는지 확인해야 한다. 점검 사항은 GPU의 CUDA, 지원가능 리눅스 체계, 그리고 GCC 설치 여부를 확인한다. 본 내용은 [*NVIDIA CUDA Installation Guide for Linux (리눅스를 위한 NVIDIA CUDA 사전설치 점검사항)*](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#pre-installation-actions)을 참조하였다.

1. **GPU의 CUDA 사용가능 여부 확인:** 

   아래의 코드는 현재 리눅스 체계에서 인식한 GPU를 확인하는 터미널 명령어이지만 CUDA를 확인하지 않는다.

   ```
   $ lspci | grep -i nvidia
   ```

   CUDA 사용가능 여부 확인은 NVIDIA에서 제공하는 [*CUDA 사용가능한 GPU 목록*](https://developer.nvidia.com/cuda-gpus)을 확인해야 한다. 터미널에서 인식한 GPU가 목록에 없을 경우, 이는 컴퓨터가 CUDA를 사용할 수 없는 GPU를 탑재하였음을 의미한다. CUDA를 사용하기 위해서는 반드시 목록에 명시된 GPU를 사용해야 한다.

   본 프로젝트에서 사용한 GPU는 GeForce GTX 1060 Ti 및 GeForce GTX 1070을 사용하였다.

2. **지원가능 리눅스 체계 여부 확인:**

   아래의 코드는 현재 리눅스가 어떠한 운영체계 기반 하에 돌아가고 있는지를 확인한다.

   ```
   $ uname -m && cat /etc/*release
   ```

   CUDA를 사용하기 위해서는 적어도 운영체계는 64비트이어야 한다. 지원 가능한 리눅스 운영체계 내용은 [*시스템 요구사항*](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#system-requirements) 내용을 참고하도록 한다.

   본 프로젝트에서 사용한 리눅스 체계는 Ubuntu 18.04.02 LTS를 사용하였다.

3. **시스템 GCC 설치 여부 확인:**

   아래의 코드는 현재 리눅스 시스템에 개발에 사용될 GCC가 설치되었는지 확인한다.

   ```
   $ gcc -v
   ```

   만일 GCC가 설치되지 않았으면 `sudo apt-get install gcc` 명령어를 입력하여 설치할 수 있다.

위의 요구사항을 전부 만족하면 본격적으로 CUDA 설치를 진행한다. CUDA는 [*리눅스를 위한 CUDA 설치*](https://developer.nvidia.com/cuda-downloads?target_os=Linux) 웹페이지를 확인하여 설치할 수 있으나, 간편하게 NVIDIA SDK Manager을 사용하면 CUDA 이외의 인공지능 학습 및 사용에 필요한 관련 라이브러리와 패키지를 한 번에 설치해 준다.

NVIDIA SDK Manager은 [*NVIDIA JetPack*](https://developer.nvidia.com/embedded/jetpack) 웹페이지에서 다운로드를 할 수 있다. SDK Manager는 상황에 따른 개발자들이 필요한 SDK를 제공하는데, 본 프로젝트에서는 NVIDIA 테그라 플랫폼(i.e., NVIDIA Jetson TX series, Jetson Nano)에 적용될 수 있는 NVIDIA JetPack SDK를 사용한다. JetPack SDK는 자동적으로 가장 최신의 JetPack 4.2 솔루션을 제공하며 (2019년 6월 기준), 솔루션 안에는 L4T 32.1(Linux for Tegra)이란 NVIDIA에서 제공하는 테그라 플랫폼 전용 리눅스 배포판 및 CUDA와 cuDNN 등이 포함되어 있다.

NVIDIA Jetson Nano는 다른 테그라 플랫폼과 달리 내장 저장공간이 존재하지 않으며, JetPack은 따로 microSD 카드에 설치되어야 한다 (구매시 미포함). 이는 또한 JetPack 설치방식이 기존의 테그라 플랫폼과 달리 microSD에 직접 설치한다.

JetPack 4.2는 컴퓨터에 다음 라이브러리를 설치한다:

* CUDA 10.0
* OpenCV 3.3.1
* VisionWorks 1.6
* NVIDIA Nsight Graphics
* NVIDIA Nsight Systems

JetPack 4.2는 테그라에 다음 소프트웨어 및 라이브러리를 설치한다:

* L4T 32.1 및 드라이버
* Multimedia API 32.1
* CUDA Toolkit 10.0 (L4T)
* cuDNN 7.3
* TensorRT 5.0
* OpenCV 3.3.1
* VisionWorks 1.6

## 설치: OPENCV 4.0.1

본 프로젝트는 YOLOv3 학습 모델을 OpenCV에 사용할 수 있도록 하기 위해서는 OpenCV 3.4.2 이상이어야 한다. 그러나 JetPack 4.2는 자동적으로 3.3.1을 설치하는 관계로 새로 설치해야 할 필요가 있다. 그 전에 충돌을 방지하기 위해 JetPack 4.2로부터 설치된 OpenCV 3.3.1을 우선적으로 제거해야 한다.

----



*출처: http://docs.opencv.org/4.0.1/d7/d9f/tutorial_linux_install.html*

본 부문은 OpenCV 4.0.1을 리눅스에 빌드하는 절차를 설명한다.

다음 명령어를 입력하여 OpenCV 4.0.1을 빌드하기 위해 필요한 패키지를 설치한다:
```
[컴파일러] sudo apt-get install build-essential
[필수요소] sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
[선택요소] sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libdc1394-22-dev
```

출처 사이트에서는 <code>libjasper-dev</code> 패키지를 선택요소로 넣었지만, Ubuntu 17.0 이상 버전에는 더이상 지원되지 않는다:
```
E: Unable to locate package libjasper-dev
```
위와 같은 오류가 발생하였을 시 아래의 코드를 통해 설치할 수 있다.
```
sudo add-apt-repository "deb http://security.ubuntu.com/ubuntu xenial-security main"
sudo apt update
sudo apt install libjasper1 libjasper-dev
```

빌드를 하는데 필요한 패키지를 설치한 다음에는 OpenCV 4.0.1을 빌드하기 위한 코드 파일들이 받아야 한다. 

## YOLOv3