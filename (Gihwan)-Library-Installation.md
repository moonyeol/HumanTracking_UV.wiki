# 인간추적 무인차량

## 하드웨어 및 소프트웨어



* NVIDIA Jetson Nano
  * Sandisk microSDXC Extreme 64 GB U3 Class-10 A2 V30

## 라이브러리: CUDA 10.0

### CUDA 10.0 설치

CUDA를 설치하기 전에 전체적으로 리눅스 시스템에 설정해 주어야 할 것이 있다: 바로 BIOS에서 Secure Boot를 비활성화시키는 거다. Secure Boot가 그래픽 카드에 접속하는데 필요한 커널에 제약을 걸어버리기 때문에 정상적인 사용을 위해서는 Secure Boot를 비활성화 해야 한다.

Secure Boot 비활성화 이후, CUDA 10.0을 설치하기 전에 학습에 사용할 컴퓨터가 CUDA를 사용할 수 있는 여건이 되는지 확인해야 한다. 점검 사항은 GPU의 CUDA, 지원가능 리눅스 체계, GCC 설치 여부, 그리고 커널 버전 호환성을 확인한다. 본 내용은 [*NVIDIA CUDA Installation Guide for Linux (리눅스를 위한 NVIDIA CUDA 사전설치 점검사항)*](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#pre-installation-actions)을 참조하였다.

1. **GPU의 CUDA 사용가능 여부 확인:** 

   아래의 코드는 현재 리눅스 체계에서 인식한 GPU를 확인하는 터미널 명령어이지만 CUDA를 확인하지 않는다.

   ```makefile
   $ lspci | grep -i nvidia
   ```

   CUDA 사용가능 여부 확인은 NVIDIA에서 제공하는 [*CUDA 사용가능한 GPU 목록*](https://developer.nvidia.com/cuda-gpus)을 확인해야 한다. 터미널에서 인식한 GPU가 목록에 없을 경우, 이는 컴퓨터가 CUDA를 사용할 수 없는 GPU를 탑재하였음을 의미한다. CUDA를 사용하기 위해서는 반드시 목록에 명시된 GPU를 사용해야 한다.

   본 프로젝트에서 사용한 GPU는 GeForce GTX 1060 Ti 및 GeForce GTX 1070을 사용하였다.

2. **지원가능 리눅스 체계 여부 확인:**

   아래의 코드는 현재 리눅스가 어떠한 운영체계 기반 하에 돌아가고 있는지를 확인한다.

   ```makefile
   $ uname -m && cat /etc/*release
   ```

   CUDA를 사용하기 위해서는 적어도 운영체계는 64비트이어야 한다. 지원 가능한 리눅스 운영체계 내용은 [*시스템 요구사항*](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#system-requirements) 내용을 참고하도록 한다.

   본 프로젝트에서 사용한 리눅스 체계는 Ubuntu 18.04.02 LTS를 사용하였다.

3. **시스템 GCC 설치 여부 확인:**

   아래의 코드는 현재 리눅스 시스템에 개발에 사용될 GCC가 설치되었는지 확인한다.

   ```makefile
   $ gcc -v
   ```

   GCC가 설치되지 않았으면 개발에 필요한 패키지인 `gcc` 및 `g++` 그리고 `make` 등을 설치하는 아래의 명령어를 입력한다.
   
   ```makefile
   $ sudo apt install build-essential
   ```
   
   만일 GCC만 설치하기를 원하면 `sudo apt-get install gcc` 명령어를 입력하여 GCC만 설치할 수 있다.
   
4. **리눅스 커널의 버전 호환성 확인:**

   컴퓨터의 하드웨어와 직접적으로 상호작용을 하는 가장 작은 단위의 업데이트 가능한 소프트웨어를 커널(kernel)이라고 부른다. 이 커널이 제대로 작동하기 위해서는 동일한 버전의 커널 헤더 (kernel-header) 및 커널 개발 패키지(kernel development package; kernel-devel)가 필요하다.

   커널 헤더는 리눅스 커널 전용의 C 헤더 파일을 담고 있으며, 커널을 컴파일하는데 시스템 환경 정의 및 커널과 상호작용하는 코드에 다양한 함수를 제공한다. 커널 개발 피키지는 커널을 컴파일하고 커널의 일부로써 실행될 파일(예. 커널 모듈)을 담는 파일 패키지이다. 즉, 커널은 NVIDIA GPU 하드웨어를 정상적으로 실행하기 위해서 반드시 확인해야 하는 사항이다. 잘못된 커널 버전의 설치는 GPU의 정상적 실행을 보장하지 않는다.

   현재 리눅스에서 사용 중인 커널은 아래의 명령어로 확인할 수 있다.

   ```makefile
   $ uname -r 
   ```

   이를 토대로 커널 버전에 맞는 커널 헤더 및 커널 개발 패키지를 다음 명령어를 통해 설치한다.

   ```makefile
   $ sudo apt-get install linux-headers-$(uname -r)
   ```

위의 점검사항이 모두 확인되었으며 CUDA 설치가 가능하다고 판단될 시, [*CUDA Toolkit 10.0 Archive*](https://developer.nvidia.com/cuda-10.0-download-archive) 웹페이지에서 안내하는 절차를 그대로 이행한다. 아래는 .deb 확장장 (network) 방식을 채택하여 설치하였으며, .run 확장자는 다루지 않았다.

```
$ sudo dpkg -i cuda-repo-ubuntu1804_10.0.130-1_amd64.deb
$ sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/7fa2af80.pub
$ sudo apt-get update
$ sudo apt-get install cuda-10-0
```

.deb 확장자 파일로 설치를 하되 라이브러리 패키지를 CUDA 10.0으로 유지시키기 위해서는 마지막 4단계에서 `sudo apt-get install cuda-10-0`이라고 명시를 해야한다. 이를 명시하지 않을 경우 자동적으로 CUDA가 새 버전 출시 시 업그레이드되는 불상사를 격게 된다. 

위의 절차를 정상적으로 마쳤으면 CUDA 10.0 Toolkit 및 그래픽 드라이버가 설치되었을 거다. CUDA 10.0이 제대로 설치되었는지 확인하기 위해서는 아래의 명령어로 확인한다:

```
$ cat /usr/local/cuda/version.txt
```

마지막 4단계에서 `cuda-10-0`이라고 명시를 하였으면 `CUDA VERSION 10.0.130`과 같이 CUDA 10.0이라고 나타나지만, 라이브러리를 명시하지 않았으면 더 높은 버전의 CUDA가 설치되었을 거다.

POWER9 문서 내용은 무시하면 되며, 이에 대한 설명은 아래와 같다.

> NVIDIA에서 제공한 CUDA 설치 문서에서는 POWER9은 설치 이후에 반드시 점검해야 하는 사항이라고 설명한다. 심지어 POWER9 요소를 처리하지 않을 시 CUDA 드라이버는 실행되지 않는다고 하지만, POWER9는 간단히 설명하자면 IBM에서 제작한 고성능 *서버용* CPU이다. 심지어 대부분 사용자들은 자신들이 사용하는 CPU가 POWER9인지도 모르는 상황에서 NVIDIA가 거의 포괄적으로 일반화하여 반드시 작업하라거 설명한 것은 NVIDIA의 문서작성에 문제가 있음을 지적한다.

### CUDA 10.0 검증

검증을 위해 작업 중인 현재 터미널 창에 일시적 환경변수를 설정한다. 명령어 export를 통해 현재 터미널 창에서만 일시적 환경변수를 지정해 주고 이후 해당 터미널에서 실행되는 모든 프로세스에서도 설정한 환경변수를 바로 사용할 수 있도록 한다. 즉, 실수로 터미널 창을 닫았다면 아래의 명령어를 다시 입력해 주어야 한다는 의미이다.

```makefile
$ export PATH=/usr/local/cuda-10.0/bin${PATH:+:${PATH}}
```

CUDA Toolkit이 제대로 설치되었는지를 버전을 확인하여 알아볼 수 있다.

```makefile
$ nvcc -V
```

위의 명령어가 작동하지 않으면 방금 전에 언급한 환경변수 설정을 잘못한 것이다. `echo $PATH` 명령어를 통해 경로를 제대로 설정하였는지 확인한다.

CUDA Toolkit를 설치하는 과정에서 그래픽 드라이버도 같이 설치된다. 그래픽 드라이버 확인은 아래의 명령어로 확인할 수 있다.

```makefile
$ cat /proc/driver/nvidia/version
```

위의 명령어가 작동하지 않으면 Secure Boot가 활성화되어 있음을 의심해야 한다. BIOS에 들어가 제대로 꺼져있는지 확인하며, CUDA 및 그래픽 드라이버 재설치는 필요없다.

CUDA 및 그래픽 드라이버 버전을 확인한 것으로 설치가 제대로 되었으며, 컴퓨터에서 정상 작동한다는 보장을 할 수 없다. Ubuntu 18.04.02 LTS 기준으로 CUDA를 설치하면 `/usr/local/cuda-10.0/samples`에 CUDA 샘플을 돌릴 수 있는 파일들이 존재한다. 이들을 `~/NVIDIA_CUDA-10.0_Samples` 경로로 복사하여 빌드를 한다.

```makefile
$ mkdir ~/NVIDIA_CUDA-10.0_Samples
$ cd ~/NVIDIA_CUDA-10.0_Samples
$ cp -r /usr/local/cuda-10.0/samples/* .
$ make
```

빌드를 완료했으면 `./bin/x86_64/linux/release/deviceQuery`를 실행시킨다. 아래는 실행 시 나타난 하나의 예제이다.

```
./deviceQuery Starting...

 CUDA Device Query (Runtime API) version (CUDART static linking)

Detected 1 CUDA Capable device(s)

Device 0: "GeForce GTX 1070"
  CUDA Driver Version / Runtime Version          10.1 / 10.0
  CUDA Capability Major/Minor version number:    6.1
  Total amount of global memory:                 8112 MBytes (8505524224 bytes)
  (15) Multiprocessors, (128) CUDA Cores/MP:     1920 CUDA Cores
  GPU Max Clock rate:                            1683 MHz (1.68 GHz)
  Memory Clock rate:                             4004 Mhz
  Memory Bus Width:                              256-bit
  L2 Cache Size:                                 2097152 bytes
  Maximum Texture Dimension Size (x,y,z)         1D=(131072), 2D=(131072, 65536), 3D=(16384, 16384, 16384)
  Maximum Layered 1D Texture Size, (num) layers  1D=(32768), 2048 layers
  Maximum Layered 2D Texture Size, (num) layers  2D=(32768, 32768), 2048 layers
  Total amount of constant memory:               65536 bytes
  Total amount of shared memory per block:       49152 bytes
  Total number of registers available per block: 65536
  Warp size:                                     32
  Maximum number of threads per multiprocessor:  2048
  Maximum number of threads per block:           1024
  Max dimension size of a thread block (x,y,z): (1024, 1024, 64)
  Max dimension size of a grid size    (x,y,z): (2147483647, 65535, 65535)
  Maximum memory pitch:                          2147483647 bytes
  Texture alignment:                             512 bytes
  Concurrent copy and kernel execution:          Yes with 2 copy engine(s)
  Run time limit on kernels:                     Yes
  Integrated GPU sharing Host Memory:            No
  Support host page-locked memory mapping:       Yes
  Alignment requirement for Surfaces:            Yes
  Device has ECC support:                        Disabled
  Device supports Unified Addressing (UVA):      Yes
  Device supports Compute Preemption:            Yes
  Supports Cooperative Kernel Launch:            Yes
  Supports MultiDevice Co-op Kernel Launch:      Yes
  Device PCI Domain ID / Bus ID / location ID:   0 / 1 / 0
  Compute Mode:
     < Default (multiple host threads can use ::cudaSetDevice() with device simultaneously) >

deviceQuery, CUDA Driver = CUDART, CUDA Driver Version = 10.1, CUDA Runtime Version = 10.0, NumDevs = 1
Result = PASS
```

본 내용에서 확인해야 할 내용은 세 가지이다:

1. CUDA 사용 가능한 장치 탐색여부: `Detected 1 CUDA Capable device(s)`
2. 시스템에서 사용하고 있는 장치가 맞는지 확인 여부: `Device 0: "GeForce GTX 1070"`
3. 최종적 샘플 시험 결과: `Result = PASS`

이어서 동일한 경로에서 시스템과 그래픽 장치간 통신이 원활한지 `./bin/x86_64/linux/release/bandwidthTest`를 통해 대역폭 시험을 실행한다. 아래는 위와 동일한 시스템 및 그래픽 장치에서의 대역폭 시험 결과를 보여준다.

```
[CUDA Bandwidth Test] - Starting...
Running on...

 Device 0: GeForce GTX 1070
 Quick Mode

 Host to Device Bandwidth, 1 Device(s)
 PINNED Memory Transfers
   Transfer Size (Bytes)	Bandwidth(MB/s)
   33554432			12486.8

 Device to Host Bandwidth, 1 Device(s)
 PINNED Memory Transfers
   Transfer Size (Bytes)	Bandwidth(MB/s)
   33554432			12776.3

 Device to Device Bandwidth, 1 Device(s)
 PINNED Memory Transfers
   Transfer Size (Bytes)	Bandwidth(MB/s)
   33554432			192464.5

Result = PASS

NOTE: The CUDA Samples are not meant for performance measurements. Results may vary when GPU Boost is enabled.
```

본 내용에서 확인해야 할 내용은 두 가지이다:

1. 호스트 시스템 및 장치들의 그래픽 장치와의 통신으로 측정값이 나왔는지 확인 여부.
2. 최종적 대역폭 시험 결과: `Result = PASS`

만일 대역폭 통신 시험이 실패하였다면 탑재한 그래픽 장치가 CUDA 사용가능한 GPU가 아니거나 혹은 CUDA 설치가 제대로 되었는지 다시 확인할 필요가 있다.

### CUDA 10.0 제거

CUDA를 정상적인 절차를 거쳐 제거하기 위해서는 Toolkit 및 드라이버를 모두 삭제해야 한다. 아래는 .deb 확장자 파일로 설치한 경우 각각 CUDA 10.0 Toolkit 및 드라이버를 삭제하는 명령어이다.

```makefile
$ sudo apt-get --purge remove "*cublas*" "cuda*"
$ sudo apt-get --purge remove "*nvidia*"
```

.run 확장자로 설치하였을 경우는 삭제 방법이 다르므로 문서를 확인하도록 한다.

## 라이브러리: OpenCV 4.0.1

### OpenCV 4.0.1 설치


OpenCV 4.0.1에 대한 설치 방법은 [*OpenCV 공식 사이트*](http://docs.opencv.org/4.0.1/d7/d9f/tutorial_linux_install.html)에서도 명시되어 있으나, 본 문서에서는 각 절차에 대한 설명과 해석을 담아 이해를 도울 것이다. 설치는 Ubuntu 10.04을 통해서만 검증되었으므로, Ubuntu 18.04 LTS에도 작동할 수 있으나 일부 설치 과정에서는 문제가 생길 수가 있다. 그러므로 본 문서는 설치 중 발생할 수 있는 오류에 대한 대안과 주의사항을 알려주기 위해 작성되었다.

OpenCV 4.0.1를 설치하기 위해 필요한 라이브러리 및 패키지를 아래의 명령어를 통해 설치한다.
```makefile
$ sudo apt-get install build-essential
$ sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
$ sudo apt-get install python-dev python3-dev python-numpy python3-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libdc1394-22-dev
```

위의 명령어에서 설치한 것은 순서대로 다음과 같다:

1. 컴파일에 필요한 `gcc` 및 `make` 명령어를 사용할 수 있도록 하는 패키지를 설치.
2. OpenCV를 설치하는데 직접적으로 필요한 라이브러리 및 패키지 설치.
3. 그 외에 필수요소가 아닌 선택적 설치 요소이며 OpenCV에 사용하는데 유용한 패키지 설치.

공식 사이트에서는 `libjasper-dev` 패키지를 선택적 설치 요소라고 하였으나, 이를 설치하기를 희망하는 유저들은 해당 패키지를 다운로드할 수 없는 문제를 겪게된다. 그 이유는 본 패키지가 Ubuntu 17.0 이상 버전에는 더이상 지원되지 않기 때문이다.

```
E: Unable to locate package libjasper-dev
```
위와 같은 오류가 발생하였을 시 아래의 코드를 통해 설치할 수 있다.
```makefile
$ sudo add-apt-repository "deb http://security.ubuntu.com/ubuntu xenial-security main"
$ sudo apt update
$ sudo apt install libjasper1 libjasper-dev
```

본격적으로 설치를 진행하기 전에 OpenCV 소스코드를 처리할 개별의 작업폴더를 만들기를 권장한다. 본 예시에서는 작업폴더를 `OpenCV`라고 지정하였다. 그 안에 `wget` 명령어를 통해 OpenCV 설치에 필요한 소스파일들을 한꺼번에 다운로드할 수 있으며, 단 세 줄의 명령어면 된다.

```makefile
$ mkdir ~/OpenCV
$ cd ~/OpenCV
$ wget -O opencv-4.0.1 https://github.com/opencv/opencv/archive/4.0.1.zip
$ wget -O opencv_contrib-4.0.1 https://github.com/opencv/opencv_contrib/archive/4.0.1.zip
$ wget -O opencv_extra-4.0.1 https://github.com/opencv/opencv_extra/archive/4.0.1.zip
```

첫 번째로 다운로드한 `opencv-4.0.1` 파일은 OpenCV 4.0.1를 설치하는 주요 소스코드이며, 두 번째로 다운로드한 `opencv_contrib-4.0.1` 파일은 OpenCV 4.0.1에 추가적인 모듈을 제공하는 부가 소스코드이다. 반면 세 번째 `opencv_extra-4.0.1`은 OpenCV 설치 검증용 파일이 들어있다.

물론 OpenCV는 GitHub.com에 직접 들어가 소스코드를 받을 수 있으나, 아카이브에 들어가지 않는 이상 주어진 소스코드는 지속적으로 업데이트되어 현재는 4.1.0 이상의 버전을 제공한다. 인터넷 브라우저에 직접 들어가서 다운로드 받기를 희망하면 [*OpenCV Release*](https://opencv.org/releases/)에 들어가서 소스코드를 직접 다운로드 받을 수 있다.

OpenCV 주요 소스코드 `opencv-4.0.1` 폴더 안으로 들어가서  `build`라는 설치에 필요한 Makefile 및 프로젝트 파일을 담을 임시 폴더를 생성하고 이동한다.

```makefile
$ mkdir ~/OpenCV/opencv-4.0.1/build
$ cd ~/OpenCV/opencv-4.0.1/build
```

빌드의 첫 번째 단계로 `cmake`를 통해 빌드 파일들을 생성한다. `cmake`와 `make` 차이는 다음과 같다: 

> CUDA 10.0 설치 과정에서는 Makefile을 `make` 명령어를 통해 바로 빌드(build; 소스코드를 컴퓨터에서 실행할 수 있는 독립적 소프트웨어로 변환시키는 절차 혹은 그 결과물)를 하였으나, 이와 달리 OpenCV는 우선 CMakeList.txt를 `cmake` 명령어로 통해 빌드 환경을 구축하고 빌드에 필요한 Makefile을 형성한다.
>
> 이렇게 CMake 형식의 빌드는 두 단계를 거쳐서 빌드가 이루어지는데, 이에 대한 장점은 이름에서 힌트를 얻을 수 있듯이 크로스-플랫폼 특징이다(**C**ross-platform **Make**). 일반적인 빌드에 필요한 Make 파일은 시스템 아키텍처(MS 윈도우, 애플, 안드로이드 등)에 의존하므로 서로 다른 플랫폼에서는 마찬가지로 서로 다른 Make 파일이 필요하다. 그러나 CMake가 있으면 시스템 아키텍처와 설정한 시스템 환경을 기반으로 적합한 Make 파일을 생성한다.

`cmake` 명령어로 Makefile을 만드는데 설정할 시스템 환경은 다음과 같이 한다.

```makefile
$ cmake -DCMAKE_BUILD_TYPE=Release \
-D CMAKE_INSTALL_PREFIX=/user/local \
-D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib-4.0.1/modules/ \
-D OPENCV_GENERATE_PKGCONFIG=OFF \
-D BUILD_PERF_TESTS=OFF \
-D BUILD_TESTS=OFF \
-D BUILD_DOCS=OFF \
# GUI and NVIDIA CUDA cache
-D WITH_QT=OFF \
-D WITH_GTK=ON \
-D WITH_OPENGL=ON \
-D WITH_CUDA=ON \
-D WITH_CUFFT=ON \
-D WITH_CUBLAS=ON \
# Multimedia cache
-D WITH_V4L=ON \
-D WITH_FFMPEG=ON \
-D WITH_XINE=OFF \
# Hardware acceleration and data transfer cache
-D WITH_TBB=ON \
-D WITH_IPP=ON \
-D WITH_1394=OFF \
# Install verification cache
-D BUILD_EXAMPLES=OFF \
-D INSTALL_C_EXAMPLEs=ON \
-D INSTALL_PYTHON_EXAMPLES=ON \
# OpenCV-Python cache
-D PYTHON_DEFAULT_EXECUTABLE=usr/bin/python3.6 \
-D PYTHON2_EXECUTABLE=usr/bin/python2.7 \
-D PYTHON3_EXECUTABLE=usr/bin/python3 \
-D PYTHON2_INCLUDE_DIR=/usr/include/python2.7 \
-D PYTHON3_INCLUDE_DIR=/usr/include/python3.6m \
-D PYTHON2_PACKAGES_PATH=lib/python2.7/dist-packages \
-D PYTHON3_PACKAGES_PATH=lib/python3.6/dist-packages \
-D PYTHON2_LIBRARY=/usr/lib/x86_64-linux-gnu/libpython2.7.so \
-D PYTHON3_LIBRARY=/usr/lib/x86_64-linux-gnu/libpython3.6m.so \
-D PYTHON2_NUMPY_INCLUDE_DIRS=/usr/lib/python2.7/dist-packages/numpy/core/include/ \
-D PYTHON3_NUMPY_INCLUDE_DIRS=/usr/lib/python3/dist-packages/numpy/core/include/ \
..
```

`cmake` 명령어가 처음으로 빈 폴더에서 실행되면 우선적으로 `CMakeCache.txt`를 만든다. 이 안에 `-D` 옵션으로 입력한 설정 캐시(cache)들이 들어가며 CMake 프로젝트 생성에 기여하게 된다 (예. 환경변수 등). 빌드 옵션들은 `CMakeList.txt`에서 확인할 수 있다.

|            환경설정             | 설명                                                         |
| :-----------------------------: | ------------------------------------------------------------ |
|     **`CMAKE_BUILD_TYPE`**      | `Release` 타입: CMake로 시스템 아키텍처에 따라 최대한 최적화하여 정식 빌드 파일들을 생성한다.<br />`Debug` 타입: CMake로 정식 빌드를 만들지 않고, 최적화 없이 빌드를 디버깅한다. 프로그래밍에서의 디버깅과 동일한 개념으로 볼 수 있다. |
|   **`CMAKE_INSTALL_PREFIX`**    | 기본 CMake 설치 경로이다 (기본값: `/usr/local`).             |
| **`OPENCV_EXTRA_MODULES_PATH`** | `opencv_contrib` 폴더의 추가모듈 경로를 입력받고 참고하여 빌드를 진행한다. |
| **`OPENCV_GENERATE_PKGCONFIG`** | pkg-config 빌드 도구를 위한 .pc 파일을 생성한다 (기본값: OFF); 사용 비권장. |
|     **`BUILD_PERF_TESTS`**      | OpenCV의 성능시험을 진행할 수 있는 빌드 파일을 생성한다.     |
|        **`BUILD_TESTS`**        | OpenCV의 정확성 및 회귀성 시험을 진행할 수 있는 빌드 파일을 생성한다. |
|        **`BUILD_DOCS`**         | OpenCV 빌드 규정 문서 생성한다 (기본값: OFF).                |

아래는 영상과 관련된 빌드 옵션이다: V4L (Video4Linux)는 리눅스에서 실시간 영상을 위한 드라이버와 API를 종합적으로 제공한며, FFmpeg는 영상과 오디오, 그리고 그 외의 멀티미디어 파일을 다루는데 사용되는 다양한 소프트웨어 및 라이브러리를 제공한다. Xine은 유닉스-기반 OS (예. 리눅스, 맥OS)를 위한 멀티미디어 플레이어 프로그램이다.

|     환경설정      | 설명                                                      |
| :---------------: | --------------------------------------------------------- |
|  **`WITH_V4L`**   | 빌드 시 V4L (Video4Linux) 지원을 포함시킨다 (기본값: ON). |
| **`WITH_FFMPEG`** | 빌드 시 FFmpeg 지원을 포함시킨다 (기본값: ON).            |
|  **`WITH_XINE`**  | 빌드 시 Xine 지원을 포함시킨다 (기본값: OFF).             |

아래는 그래픽과 관련된 빌드 옵션이다: QT("cute"라고 읽음)란, GUI 및 다양한 플랫폼에서 동작시킬 수 있는 어플리케이션을 개발하는데 사용된다. GTK도 마찬가지로 GUI 개발에 사용되지만, QT는 완성된 프레임워크를 제공한다면 GTK는 GUI Toolkit를 제공한다. 둘 다 GUI를 지원하지만 QT를 설치하지 않았으므로 GTK 설정으로 유지한다. OpenGL(Open Graphic Library)는 2D 및 3D 벡터 그래픽을 렌더링하는데 사용되는 API를 지원하는 라이브러리이며, GPU와 상호작용하여 동작한다. CUDA 지원 빌드 여부도 존재하며, CUDA를 사용하는 본 프로젝트의 경우에는 CUDA와 관련된 모든 빌드 옵션은 켜두기를 권장한다.

|     환경설정      | 설명                                                         |
| :---------------: | ------------------------------------------------------------ |
|   **`WITH_QT`**   | 빌드 시 QT 백엔드 지원을 포함시킨다 (기본값: OFF).           |
|  **`WITH_GTK`**   | 빌드 시 GTK 지원을 포함시킨다 (기본값: ON).                  |
| **`WITH_OPENGL`** | 빌드 시 OpenGL(Open Graphic Library) 지원을 포함시킨다 (기본값: OFF). |
|  **`WITH_CUDA`**  | 빌드 시 NVIDIA CUDA Runtime 지원을 포함시킨다 (기본값: OFF). |
| **`WITH_CUFFT`**  | 빌드 시 NVIDIA CUDA Fast Fourier Transform (FFT) 라이브러리 지원을 포함시킨다. |
| **`WITH_CUBLAS`** | 빌드 시 NVIDIA CUDA Basic Linear Algebra Subprogram (BLAS) 라이브러리 지원을 포함시킨다. |

다음은 하드웨어 성능과 관련된 빌드 옵션이다: TBB(Threading Building Blocks)란, 멀티코어 프로세서에서 병렬 컴퓨팅을 위해 인텔에서 개발한 C++ 템플릿 라이브러리이다. 즉, 하나의 컴퓨팅을 작은 단위의 작업으로 나누어서 처리할 수 있도록 한다. 인텔에서 개발한 또다른 멀티스레딩 소프트웨어 라이브러리인 IPP(Integrated Performance Primitives)는 멀티미디어 및 데이터 처리 어플리케이션에 특화되었다. IEEE 1394는 고속통신 및 동기식 실시간 데이터 전송을 위한 직렬 통신 인터페이스 기준을 의미한다. 이는 USB 통신과 비교가 되며, 비록 2.0에 비해서는 전송속도가 빠르지만 3.0부터는 USB가 우위를 차지하였다.

|     환경설정      | 설명                                                         |
| :---------------: | ------------------------------------------------------------ |
| **`WITH_TBB`** | 빌드 시 인텔의 TBB 지원을 포함시킨다 (기본값: OFF). |
| **`WITH_IPP`** | 빌드 시 인텔의 IPP 지원을 포함시킨다 (기본값: OFF). |
|  **`WITH_1394`**  | 빌드 시 IEEE 1394 지원을 포함시킨다 (기본값: ON). |

다음은 OpenCV 설치 후 점검을 위한 빌드 옵션이다.

|     환경설정      | 설명                                                         |
| :---------------: | ------------------------------------------------------------ |
|      **`BUILD_EXAMPLES`**       | OpenCV 예시 전체를 설치한다; C, Python, Android (기본값: OFF). |
|    **`INSTALL_C_EXAMPLES`**     | C 언어 기반의 OpenCV 예시 파일들을 함께 설치한다 (기본값: OFF). |
|  **`INSTALL_PYTHON_EXAMPLES`**  | Python 기반의 OpenCV 예시 파일들을 함께 설치한다 (기본값: OFF). |

명령어의 맨 마지막에 `..`은 상위폴더를 의미한다: 현재 위치한 폴더는 `~/OpenCV/opencv-4.0.1/build`이며 CMakeList.txt 파일은 `~/OpenCV/opencv-4.0.1`에 있기 때문에 상위폴더로 이동한 것이다.

터미널에서 명령어를 입력하는 방법 이외에 우분투에서는 CMake를 GUI를 통해 손쉽게 캐시를 선택하고 해제할 수 있도록 우분투 소프트웨어에서 제공한다. 설치하면 `Where is the source code:`란에는 CMake 소스가 있는 `~/OpenCV/opencv-4.0.1`, 그리고 `Where to build the binaries:`란에는 Unix 형식의Make 파일을 생성할 `~/OpenCV/opencv-4.0.1/build`로 경로를 설정한다. 그리고 `Configure` 버튼으로 디버깅하여 필요한대로 캐시 설정을 바꿔준다. 만일 `PYTHON_DEFAULT_EXECUTABLE`과 같이 목록에 없는 캐시는 `Add Entry` 버튼을 눌러 직접 추가할 수 있다. Make 파일을 본격적으로 생성할 준비가 되었으면 `Generate` 버튼을 눌러 생성한다.


## YOLOv3