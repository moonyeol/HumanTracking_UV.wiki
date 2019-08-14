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
g++ -std=c++11 -O3 -I.. /home/eon/dlib/dlib/all/source.cpp -lpthread -lX11 -o test2 test2.cpp $(pkg-config opencv4 --libs --cflags) -std=c++11
```