ubuntu 환경에서 dlib, opencv 작성한 코드를 컴파일하는 방법

dlib의 경우
아래 와 같은 옵션을 줘야함

```g++ -std=c++11 -O3 -I.. /home/e-on/dlib/dlib/dlib/all/source.cpp -lpthread -lX11 -o test2 test2.cpp```

opencv의 경우
아래와 같이 pkg-config 옵션을 줘야함

```g++ -o main main.cpp $(pkg-config opencv4 --libs --cflags) -std=c++11```

GPU 사용현황 
```
watch nvidia-smi
```
이문열
```
g++ -std=c++11 -O3 -I.. /home/e-on/dlib/dlib/dlib/all/source.cpp -lpthread -lX11 -o test2 test2.cpp $(pkg-config opencv4 --libs --cflags) -std=c++11
```
김범수
```
g++ -std=c++11 -O3 -I.. -I/home/nvidia/RPLidar/rplidar_sdk/sdk/sdk/include -I/home/nvidia/RPLidar/rplidar_sdk/sdk/sdk/src /home/nvidia/dlib/dlib/all/source.cpp -L/home/nvidia/RPLidar/rplidar_sdk/sdk/output/Linux/Release -lrplidar_sdk -lpthread -lX11 -ljpeg -DDLIB_JPEG_SUPPORT -o UGV_LIDAR UGV_LIDAR.cpp $(pkg-config opencv4 --libs --cflags)

```
###UGV_LIDAR_test.cpp
```
 g++ UGV_LIDAR_test.cpp -o UGV_LIDAR_test -std=c++11 -O3 -I.. -I/home/nvidia/RPLidar/rplidar_sdk/sdk/sdk/include -I/home/nvidia/RPLidar/rplidar_sdk/sdk/sdk/src /home/nvidia/dlib/dlib/all/source.cpp -L/home/nvidia/RPLidar/rplidar_sdk/sdk/output/Linux/Release -lrplidar_sdk -lpthread -lX11 -ljpeg

```