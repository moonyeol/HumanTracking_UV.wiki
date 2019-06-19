인명추적드론 프로젝트에 대한 위키입니다.

# 라이브러리 설치
본 프로젝트를 진행하기 위해 필요한 라이브러리 혹은 소프트웨어 설치 및 방법을 설명한다. 리눅스 기반으로 진행된 프로젝트이므로 윈도우와 상당히 다르다는 점을 고려하여 차후에도 손쉽게 설치할 수 있도록 기록하는 차원에서 생성된 부문이다.

## OpenCV 4.0
*출처: http://docs.opencv.org/4.0.1/d7/d9f/tutorial_linux_install.html*

Install the packages needed to build OpenCV 4.0 using the following commands:
```
[compiler] sudo apt-get install build-essential
[required] sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
[optional] sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
```

OpenCV 4.0을 Python이 아닌 리눅스에서 직접 빌드하여 설치하는 방법을 설명한다.
비록 <code>libjasper-dev</code> 패키지는 선택적이지만, Ubuntu 17.0 이상 버전에는 더이상 지원되지 않는다:
```
E: Unable to locate package libjasper-dev
```
위와 같은 오류가 발생하였을 시 아래의 코드를 통해 설치할 수 있다.
```
$ sudo add-apt-repository "deb http://security.ubuntu.com/ubuntu xenial-security main"
$ sudo apt update
$ sudo apt install libjasper1 libjasper-dev
```

## YOLOv3