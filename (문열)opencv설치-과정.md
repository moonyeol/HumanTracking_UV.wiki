참고 사이트 : https://ahnbk.com/?p=745
https://nautiluslee.blogspot.com/2018/12/1804-opencv-40.html
https://webnautes.tistory.com/1030
https://deepdeepit.tistory.com/19
https://j-remind.tistory.com/57?category=693866
https://docs.opencv.org/4.0.1/d7/d9f/tutorial_linux_install.html
https://answers.opencv.org/question/23356/opencv-300-dev-core_globbing-failure/

1. 기존 opencv 제거
2. 라이브러리 dependency 설치
3. python 설치(생략)
4. opencv 설치
저장할 임시 디렉토리를 생성 후 그 폴더에 OpenCV 3.4.0을 다운받는다.
```
mkdir opencv
cd opencv
wget -O opencv.zip https://github.com/opencv/opencv/archive/3.4.0.zip
wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/3.4.0.zip
```
압축을 푼다.
```
unzip opencv.zip
unzip opencv_contrib.zip
```
5. 설치
working directory를 생성한다.
```
cd opencv-4.0.1
mkdir build
cd build
```
빌드
```
cmake -D CMAKE_BUILD_TYPE=RELEASE ../
```
5. 컴파일
make 명령을 사용하여 컴파일 시작한다.
-j 뒤에는 cpu 코어 수를 입력한다.
(cpu 코어 수를 확인하는 방법은 cat/proc/cpuinfo | grep processor | wc-;)
`make -j4`
인스톨
```
sudo make install
sudo sh -c echo '/usr/local/lib/' > sudo /etc/ld.so.conf.d/opencv.conf
sudo ldconfig
```
6. 테스트
테스트를 위해 테스트데이터 가져옴
`git clone https://github.com/opencv/opencv_extra.git`
위에서 가져온것 환경변수 등록!<-꼭
*테스트 중 에러 발생 [FAILED  ] Core_globbing.accuracy

아래 경로 두 파일을 ./build/bin 에 복사  => 해결 
samples/java/clojure/simple-sample/resources/images/lena.png,
samples/data/lena.jpg