
# 하드웨어 및 소프트웨어

* NVIDIA Jetson Nano
  * Sandisk microSDXC Extreme 64 GB U3 Class-10 A2 V30

# 라이브러리: CUDA 10.0

본 내용은 CUDA 10.0을 설치, 검증, 그리고 제거하는 정석 절차를 설명한다.

## CUDA 10.0 설치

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

## CUDA 10.0 검증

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

## CUDA 10.0 제거

CUDA를 정상적인 절차를 거쳐 제거하기 위해서는 Toolkit 및 드라이버를 모두 삭제해야 한다. 아래는 .deb 확장자 파일로 설치한 경우 각각 CUDA 10.0 Toolkit 및 드라이버를 삭제하는 명령어이다.

```makefile
$ sudo apt-get --purge remove "*cublas*" "cuda*"
$ sudo apt-get --purge remove "*nvidia*"
```

.run 확장자로 설치하였을 경우는 삭제 방법이 다르므로 문서를 확인하도록 한다.

# **라이브러리: OpenCV 4.0.1**

본 내용은 OpenCV 4.0.1을 설치, 검증, 그리고 제거하는 정석 절차를 설명한다.

## OpenCV 4.0.1 설치


OpenCV 4.0.1에 대한 설치 방법은 [*OpenCV 웹사이트*](http://docs.opencv.org/4.0.1/d7/d9f/tutorial_linux_install.html)에서도 명시되어 있으나, 본 문서에서는 각 절차에 대한 설명과 해석을 담아 이해를 도울 것이다. 설치는 Ubuntu 10.04을 통해서만 검증되었으므로, Ubuntu 18.04 LTS에도 작동할 수 있으나 일부 설치 과정에서는 문제가 생길 수가 있다. 그러므로 본 문서는 설치 중 발생할 수 있는 오류에 대한 대안과 주의사항을 알려주기 위해 작성되었다.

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

위의 설치 패키지 목록에는 OpenCV 웹사이트에서 언급하지 않은 `python3-dev` 및 `python3-numpy`가 추가되었으며, 이 패키지들이 있어야 OpenCV 설치를 Python3과 연동시켜 사용할 수 있다. 이 중에서 JasPer 관련 패키지 중 하나인 `libjasper-dev`는 비록 선택적 설치 요소로 되어 있으나, Ubuntu 17.0 이상부터 `sudo apt-get install libjasper`로 설치가 불가해졌다.

```
E: Unable to locate package libjasper-dev
```
해당 JasPer 패키지를 설치하기 위해서는 이전 Ubuntu 버전의 패키지를 통해 설치하는 우회 방법을 적용할 수 있다.
```makefile
$ sudo add-apt-repository "deb http://security.ubuntu.com/ubuntu xenial-security main"
$ sudo apt update
$ sudo apt install libjasper1 libjasper-dev
```

본격적으로 설치를 진행하기 전에 OpenCV 소스코드를 처리할 개별의 작업폴더를 만들기를 권장한다. 본 예시에서는 작업폴더를 `OpenCV`라고 지정하였다. 그 안에 `wget` 명령어를 통해 OpenCV 설치에 필요한 소스파일들을 한꺼번에 다운로드할 수 있다.

```makefile
$ mkdir ~/OpenCV
$ cd ~/OpenCV
$ wget -O opencv-4.0.1 https://github.com/opencv/opencv/archive/4.0.1.zip
$ wget -O opencv_contrib-4.0.1.https://github.com/opencv/opencv_contrib/archive/4.0.1.zip
$ wget -O opencv_extra-4.0.1 https://github.com/opencv/opencv_extra/archive/4.0.1.zip
```

다운로드한 파일들은 다음과 같다.

* `opencv-4.0.1`: OpenCV 4.0.1를 설치하는 주요 소스코드
* `opencv_contrib-4.0.1`: OpenCV 4.0.1에 추가적인 모듈을 제공하는 부가 소스코드
* `opencv_extra-4.0.1`: OpenCV 4.0.1 설치 검증용 파일

OpenCV는 github.com에 직접 들어가 소스코드를 받을 수 있으나, 아카이브에 들어가지 않는 이상 주어진 소스코드는 지속적으로 업데이트되어 현재는 4.1.0 이상의 버전을 제공한다. 인터넷 브라우저에 직접 들어가서 다운로드 받기를 희망하면 [*OpenCV Release*](https://opencv.org/releases/)에 들어가서 소스코드를 직접 다운로드 받을 수 있다.

OpenCV 주요 소스코드 `opencv-4.0.1` 폴더 안에 설치에 필요한 Makefile 및 프로젝트 파일을 담을 임시 폴더 `build`를 생성하고 이동한다.

```makefile
$ mkdir ~/OpenCV/opencv-4.0.1/build
$ cd ~/OpenCV/opencv-4.0.1/build
```

빌드의 첫 번째 단계로 `cmake`를 통해 Makefile 생성한다.

> CUDA 10.0 샘플 설치 과정에서는 Makefile이 있어 `make` 명령어를 통해 컴파일하여 바로 빌드(build; 소스코드를 컴퓨터에서 실행할 수 있는 독립적 소프트웨어로 변환시키는 절차 혹은 그 결과물)를 생성하였으나, 이와 달리 OpenCV는 우선 `cmake` 명령어를 통해 빌드 환경을 구축하고 빌드를 생성한다.
>
> 이렇게 CMake이 사용되는 빌드에는 두 단계를 거쳐서 빌드가 이루어지는데, 이에 대한 장점은 이름에서 힌트를 얻을 수 있듯이 크로스-플랫폼 특징이다(**C**ross-platform **Make**). 일반적인 빌드에 필요한 Makefile은 시스템 아키텍처(MS 윈도우, 애플, 안드로이드 등)에 의존하므로 서로 다른 플랫폼에서는 마찬가지로 서로 다른 Makefile이 필요하다. 그러나 CMake가 있으면 시스템 아키텍처와 설정한 시스템 환경을 기반으로 적합한 Makefile을 생성한다.

`cmake` 명령어로 Makefile을 만드는데 설정할 시스템 환경은 다음과 같이 한다.

```makefile
$ cmake -DCMAKE_BUILD_TYPE=Release \
-D CMAKE_INSTALL_PREFIX=/user/local \
-D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib-4.0.1/modules/ \
# GUI and NVIDIA CUDA cache
-D WITH_OPENGL=ON \
-D WITH_CUDA=ON \
-D WITH_CUFFT=ON \
-D WITH_CUBLAS=ON \
# Hardware acceleration and data transfer cache
-D WITH_TBB=ON \
# Install verification cache
-D BUILD_EXAMPLES=OFF \
-D INSTALL_C_EXAMPLEs=ON \
-D INSTALL_PYTHON_EXAMPLES=ON \
# OpenCV-Python cache
-D PYTHON_DEFAULT_EXECUTABLE=usr/bin/python3.6 \
..
```

CMake가 빈 폴더에 빌드를 시작하면 우선적으로 `CMakeCache.txt`를 생성한다. 이 파일 안에 `-D` 옵션으로 입력한 설정 캐시(cache)들이 들어가며 CMake 프로젝트 생성에 기여하게 된다 (예. 환경변수 등). 빌드 옵션들은 `CMakeList.txt`에서 확인할 수 있다.

터미널에서 명령어를 입력하는 방법 이외에 Ubuntu에서는 CMake를 GUI를 통해 손쉽게 캐시를 선택하고 해제할 수 있도록 Ubuntu Software에서 제공한다. CMake GUI로 빌드를 할 시에는 다음과 같이 설정한다.

* `Where is the source code:` -> `/home/<username>/OpenCV/opencv-4.0.1`
* `Where to build the binarries:` -> `/home/<username>/OpenCV/opencv-4.0.1/build`

`Configure` 버튼을 누르면 Makefile 형식을 지정할 수 있으며, 일반적인 Unix Makefiles로 선택하여 진행한다. 프로그램은 빌드 디버깅으로 필요한대로 캐시 설정을 바꿔준다. 만일 `PYTHON_DEFAULT_EXECUTABLE`과 같이 목록에 없는 캐시는 `Add Entry` 버튼을 눌러 직접 추가한다. Makefile을 본격적으로 생성할 준비가 되었으면 `Generate` 버튼을 눌러 생성한다.

CMake를 통해 적합한 Makefile을 생성하였으면 컴파일을 시작한다. Makefile로 빌드를 생성하는 방법은 CUDA Toolkit 10.0 샘플 설치와 동일한 방법으로 `make` 명령어를 사용하면 되지만, OpenCV는 빌드를 여러 개의 스레드로 나누어 작업하는 것을 권장한다. 분할 작업으로 빠른 컴파일 처리를 위해 본 컴퓨터의 CPU 코어 개수는 아래의 명령어로 확인할 수 있다.

```makefile
$ nproc --all
```

본 컴퓨터는 코어 개수가 8개 이상으로 나왔으므로 작업을 7개로 분할시켜 컴파일을 진행한다.

```makefile
$ cd ~/OpenCV/opencv-4.0.1/build
$ make -j7
```

컴파일은 OpenCV에 사용되는 수많은 라이브러리들이 `~/OpenCV/opencv-4.0.1/build`에 생성되었으나 아직 리눅스에 적용 가능하도록 설치되지 않았다. 아마 `cmake_install.cmake`가 라이브러리 설치를 담당하는 파일로 추정되며, 캐시에서 설정하였던 `/usr/local` 경로로 라이브러리들이 설치된다.

```makefile
$ sudo make install
```

라이브러리 설치 경로가 현재 작업 중이 폴더와 전혀 별개인 것을 보면 알 수 있듯이, `build` 파일 전체적으로는 아무런 수정사항이 없다. 

## OpenCV 4.0.1 검증

OpenCV 웹사이트에서는 OpenCV가 제대로 설치되었는지 확인하는 절차를 설명한다. 설치 절차에서 받은 세 개의 파일 중에서 `opencv_extra-4.0.1` 파일이 여기에서 사용된다. 설치 점검을 위해서는 CMake 단계에서 반드시 `BUILD_TEST=ON`으로 옵션을 설정해야 한다. 설정하지 않을 시, `opencv_test_core`이라는 파일이 생성되지 않아 설치 점검이 불가능하다.

설치 점검 전에 사용될 시험데이터들을 환경변수로 불러와야 한다.

```makefile
$ export OPENCV_TEST_DATA_PATH=/home/<username>/OpenCV/opencv_extra-4.0.1/testdata
```

환경변수 추가는 `export` 없이도 할 수 있으나 프로세스에 바로 적용되지 않아 시험이 실패한다고 한다.

점검 시험에 필요한 파일 위치는 `opencv-4.0.1/build/bin/opencv_test_core`에 있다.

```makefile
$ ./bin/opencv_test_core
```

이 중에서 시험 실패 내용이 `Core_globbing.accuracy`와 연관되었다면 이는 환경변수 설정가 제대로 되지 않은 것이므로 환경변수를 다시 한 번 확인할 필요가 있다.

## OpenCV 4.0.1 실행

설치 검증도 중요하지만, OpenCV는 실질적이면서도 시각적으로 실행되는 것을 확인할 수 있는 유틸리티 프로그램이다. OpenCV를 개발 용도에 맞게 사용할 수 있어야 하며, 본 내용은 기본적인 OpenCV 실행법에 대하여 설명한다. 두 가지의 부문으로 나눌 것이며 전자는 C++, 그리고 후자는 Python3에서의 실행법을 다룬다.

### 실행법: C++

C++ 언어로 작성된 OpenCV 예제코드는 `OpenCV/opencv-4.0.1/samples/cpp` 내에 들어있으며, 그 중에서 본 문서는 얼굴인식인 `facedetect` 파일을 실행을 목표한다. 그러나 아직 프로그래밍 언어로 작성된 .cpp 파일로 존재하며, 실행 가능한 오브젝트 파일로 컴파일 해야 한다.

컴파일을 하는 대표적인 방법으로는 `gcc` 혹은 `g++`이 있다. 이들은 `build-essential` 설치에 이미 포함되어 있어 별도로 설치할 필요가 없다. GNU Compiler Collection으로, 이들은 여러 프로그래밍 언어를 지원해주는 컴파일러 프로그램으로, 전자는 C 및 C++ 언어 컴파일러라면 후자는 C++ 전용 컴파일러인 차이점이 있다.

컴파일을 하기 위해서는 필요한 라이브러리을 가져와야 한다. 이를 충족할 수 있는 게 `pkg-config`라는 프로그램이며, 이전에 설치한 여러 패키지 중 하나에 포함되어 있었다. 그러나 최근 버전의 OpenCV는 빌드 옵션에서 기본적으로 `OPENCV_GENERATE_PKGCONFIG=OFF`로 설정되어 있어 `pkg-config` 지원이 처음부터 꺼져있다. `pkg-config`의 기능이 매우 제한적인 이유로 심지어 해당 옵션 자체가 차후에는 없어질 것으로 보인다(deprecated). 이전 버전의 OpenCV에 익숙한 유저들은 `OPENCV_GENERATE_PKGCONFIG=ON`으로 설정을 변경하여 사용하기를 추천하지만 권장되지 않은 방법이다.

OpenCV에서 대신 CMake를 사용하여 예제코드를 빌드(컴파일 절차 포함)하기를 권장한다. 심지어 CMake를 사용할 수 있도록 `opencv-4.0.1/samples` 경로 안에는 `CMakeList.txt` 파일이 존재한다. 그러므로 우선 해야할 작업은 예제코드를 컴파일 할 수 있는 Makefile을 CMake로 생성해야 한다. 절차적 이해를 돕기위해 `OpenCV/opencv_samples-4.0.1`이란 새로운 폴더에 예제코드를 저장한다.

```makefile
$ mkdir ~/OpenCV/opencv_samples-4.0.1
$ cd ~/OpenCV/opencv_samples-4.0.1
$ cmake ../opencv-4.0.1/samples
```

혹은 OpenCV GUI를 사용한다면 다음과 같이 경로를 설정한다.

* `Where is the source code:` -> `/home/<username>/OpenCV/opencv-4.0.1/samples`
* `Where to build the binarries:` -> `/home/<username>/OpenCV/opencv_samples-4.0.1`

이를 통해 `OpenCV/opencv_samples-4.0.1`에는 Makefile 및 컴파일에 필요한 파일들이 함께 생성된다. C++ 예제코드는 `OpenCV/opencv_samples-4.0.1/cpp` 안에 종합적으로 들어있으며, 그 안에는 얼굴인식을 담당하는 `CMakeFiles/example_cpp_facedetect.dir` 파일도 들어있다. Makefile이 있는 `./cpp` 경로로 이동하여 컴파일을 진행한다.

```makefile
$ cd cpp
$ make
```

그러면 `OpenCV/opencv_samples-4.0.1/cpp`에 C++ 예제코드 전체가 실행가능한 코드로 빌드된 것을 확인할 수 있다. 바로 이 파일들을 실행하여 사용하면 되지만, 파일 실행 위치는 주요 소스코드가 있는 `OpenCV/opencv-4.0.1`이어야 한다.

```makefile
$ cd ../../opencv-4.0.1
$ cp ../opencv_samples-4.0.1/cpp/example_cpp_facedetect
$ ./example_cpp_facedetect
```

웹캠이 장착되어 있은 컴퓨터라면 카메라 화면이 나타나 (인식률은 매우 낮지만) 얼굴을 인식한다. 만일 오브젝트 파일을 다른 경로에 저장하면서도 정상적인 작동을 원하면 추가 명령어를 넣어주어야 한다. 예를 들어 `opencv_samples-4.0.1/cpp/example_cpp_facedetect`에서 바로 작동시켜보려고 하자.

```makefile
$ cd ~
$ ./OpenCV/opencv_samples-4.0.1/cpp/example_cpp_facedetect --cascade="/home/<username>/OpenCV/opencv-4.0.1/data/haarcascades/haarcascade_frontalface_alt.xml" --nested-cascade="/home/<username>/OpenCV/opencv-4.0.1/data/haarcascades/haarcascade_eye_tree_eyeglasses.xml"
```

명령어 중에서 `--cascade` 및 `--nested-cascade`는 원래 소스코드에서 입력 데이터를 받을 수 있는 변수 `cascade`와 `nested_cascade`로, `cv::CommandLineParser`에서 확인할 수 있다(그러면 `scale`이란 변수도 존재함을 알 수 있다).


## YOLOv3