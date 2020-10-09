# OpenCV Install
### OpenCV 
- 크로스플랫폼과 실시간 이미지 프로세싱에 중점을 둔 라이브러리<br>
- Sensor Node에서 송신한 영상 데이터를 수신 후 처리 및 학습에 사용하기 위하여 설치

## OpenCV 4.2.0 설치
### OpenCV 컴파일전 필요 패키지 설치
```
# build-essential 및 cmake 설치
$ sudo apt-get install build-essential cmake

# pkg-config는 프로그램 컴파일 및 링크시 필요한 라이브러리에 대한 정보를 메타파일(확장자가 .pc 인 파일)로부터 가져오는데 사용
$ sudo apt-get install pkg-config

# 특정 포멧의 이미지 파일을 Read, Write 하기 위한 필요 패키지 설치
$ sudo apt-get install libjpeg-dev libtiff5-dev libpng-dev

# 특정 코덱의 비디오 파일을 Read, Write 하기 위한 필요 패키지 설치
$ sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libxvidcore-dev libx264-dev libxine2-dev

# Video4Linux  리눅스에서 실시간 비디오 캡처 및 비디오 디바이스 제어를 위한 API 패키지 설치
$ sudo apt-get install libv4l-dev v4l-utils

# GStreamer는 리눅스 기반에서 영상 스트리밍을 쉽게 처리할 수 있더록 만든 오픈 소스 프레임워크.
$ sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev 

# OpenCV에서 윈도우 생성 등의 GUI를 위해 gtk 또는 qt를 선택해서 사용가능하며 여기서는 gtk2를 지정
$ sudo apt-get install libgtk2.0-dev

# OpenGL 지원하기 위해 필요한 라이브러리 설치
$ sudo apt-get install mesa-utils libgl1-mesa-dri libgtkgl2.0-dev libgtkglext1-dev  

# OpenCV 최적화를 위해 사용되는 라이브러리 설치
$ sudo apt-get install libatlas-base-dev gfortran libeigen3-dev

# python 패키지는 OpenCV-Python 바인딩을 위한 패키지, Numpy는 매트릭스 연산등을 빠르게 처리
$ sudo apt-get install python2.7-dev python3-dev python-numpy python3-numpy
```
### 3.2 OpenCV 컴파일 및 설치
```
# 소스 코드 저장 할 임시 디렉토리 생성 및 이동
$ mkdir opencv
$ cd opencv

# OpenCV 4.1.2 소스코드를 다운 받아 압축을 풀어준다
$ wget -O opencv.zip https://github.com/opencv/opencv/archive/4.2.0.zip
$ unzip opencv.zip

# opencv_contrib 다운 및 압축 풀어준다 ( SIFT, SURF 등을 사용하기 위해 필요 )
$ wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/4.2.0.zip
$ unzip opencv_contrib.zip

# 두개의 디렉토리 생성 확인
$ ls -d */

# opencv-4.2.0 디렉토리로 이동하여 build 디렉토리 생상 및 build 디렉토리로 이동 ( 컴파일은 build 디렉토리에서 이루어짐 )
$ cd opencv-4.2.0
$ mkdir build
$ cd build

# cmake를 사용하여 OpenCV 컴파일 설정
cmake -D CMAKE_BUILD_TYPE=RELEASE \
-D CMAKE_INSTALL_PREFIX=/usr/local \
-D WITH_TBB=OFF \
-D WITH_IPP=OFF \
-D WITH_1394=OFF \
-D BUILD_WITH_DEBUG_INFO=OFF \
-D BUILD_DOCS=OFF \
-D INSTALL_C_EXAMPLES=ON \
-D INSTALL_PYTHON_EXAMPLES=ON \
-D BUILD_EXAMPLES=OFF \
-D BUILD_TESTS=OFF \
-D BUILD_PERF_TESTS=OFF \
-D WITH_QT=OFF \
-D WITH_GTK=ON \
-D WITH_OPENGL=ON \
-D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib-4.2.0/modules \
-D WITH_V4L=ON  \
-D WITH_FFMPEG=ON \
-D WITH_XINE=ON \
-D BUILD_NEW_PYTHON_SUPPORT=ON \
-D OPENCV_GENERATE_PKGCONFIG=ON ../

# make 명령을 사용하여 컴파일 시작 ( -j4 옵션을 주고 진행 )
# python 라이브러리 빌드부분에서 오랫동안 멈춰 있으면 Ctrl +C를 눌러 중지하고 make 명령으로 다시 진행
$ time make -j4

컴파일 결과물을 설치
$ sudo make install

# /etc/ld.so.conf.d/ 디렉토리에 /usr/local/lib를 포함하는 설정파일이 있는지 확인
$ cat /etc/ld.so.conf.d/*

```
### Python
```
# python 2 와 python 3에서 OpenCV 버전이 출력되는지 확인
$ python

Python 2.7.16 (default, Oct 10 2019, 22:02:15) 
[GCC 8.3.0] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import cv2
>>> cv2.__version__
'4.2.0'

$ python3

Python 3.7.3 (default, Apr  3 2019, 05:39:12) 
[GCC 8.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import cv2
>>> cv2.__version__
'4.2.0
```