# 프로젝트 환경

- 사용한 기기
    - Rasberry Pi 4
    - Camera Module V2
- 운영체제 버전 : Raspberry Pi OS (32-bit) with desktop

## 기기 사양
### 1. Raspberry Pi 4
- CPU : 4
- Memory : 4GB
- Disk : microSD 16GB

### 2. Camera Module V2
-Image SensorSony : IMX 219 PQ CMOS image sensor in a fixed-focus module.
- Resolution : 8-megapixel
- Still picture resolution : 3280 x 2464
- Max image transfer rate : 1080p - 30fps (encode and decode)
                           720p - 60fps
- Connection to Raspberry Pi : 15-pin ribbon cable, to the dedicated 15-pin MIPI Camera Serial Interface (CSI-2)
- Temp range Operating : -20º to 60ºStable image:  -20º to 60º
- Lens size : 1/4”
- Dimensions : 23.86 x 25 x 9mm
- Weight : 3g

<br><br>
# 얼굴인식 시스템
## 1. Raspbian 설치 및 연결
- Raspbian : Raspberry Pi 4 운영체제 
    - [라즈베리파이 공식 홈페이지](https://www.raspberrypi.org/downloads/raspberry-pi-os/ "라즈베리파이 공식 홈페이지")에서 Raspberry Pi OS (32-bit) with desktop 다운로드 후 압축 해제
    - 준비된 microSD에 Raspbian을 설치([rufus 프로그램](https://rufus.ie/)을 이용하여 설치)
    - 설치가 완료되면 microSD를 라즈베리파이에 삽입

- ssh 연결
    - 콘솔 환경 원격접속
    - Raspbian이 설치된 microSD안에 ssh의 이름을 가진 파일(확장자가 없어야함)을 추가
    - microSD를 라즈베리파이에 연결
    - Raspbian의 IP로 ssh 접속 (같은 IP대역대여야 함)

- VNC 연결
    - GUI 환경 원격접속
    - 라즈베리파이에는 Real VNC가 설치 되어있어 VNC활성화만 하면 VNC연결 가능
    - VNC 활성화

![1](https://user-images.githubusercontent.com/66814895/92720624-d3623600-f39f-11ea-825c-7ecf2fe1af2e.png)

        터미널 창에서 raspi-config 입력 후 5.Interfacing Options 선택

![2](https://user-images.githubusercontent.com/66814895/92720918-453a7f80-f3a0-11ea-82df-1e94df728315.png)

        VNC를 선택하여 활성화
<br>

- 원격 접속을 할 기기에 [VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/"VNC Viewer")를 설치
- 라즈베리파이의 IP를 입력하여 원격접속

![3](https://user-images.githubusercontent.com/66814895/94336113-77441680-001b-11eb-8b62-954827a5f371.png)

## 2. 카메라 모듈 연결
- 사진의 빨간 원이 있는 부분을 들어올려 카메라의 연결부가 들어갈 수 있게 해줌
![KakaoTalk_20200910_184931024](https://user-images.githubusercontent.com/66814895/92713972-8e85d180-f396-11ea-8c9d-36c5c7a68fbf.jpg)

- 사진의 모습처럼 카메라 모듈 연결부의 파란색쪽이 라즈베리파이 연결부의 검은색쪽으로 한 후 연결하고 들어올렸던 부분을 눌러 고정
![KakaoTalk_20200910_184930567](https://user-images.githubusercontent.com/66814895/92714161-d278d680-f396-11ea-87bc-c99c314f1300.jpg)

- raspi-config에서 Camera 활성화 

![10](https://user-images.githubusercontent.com/66814895/94337729-c4c68080-0027-11eb-8182-5f3da79a4901.png)

## 3. OpenCV 설치 - [e4ds 참고](https://make.e4ds.com/make/learn_guide_view.asp?idx=116)
- OpenCV(Open Source Computer Vision)은 실시간 컴퓨터 비전을 목적으로 한 프로그래밍 라이브러리
- OpenCV는 TensorFlow , Torch / PyTorch 및 Caffe의 딥러닝 프레임워크를 지원
<br>

### 3.1 OpenCV 컴파일전 필요 패키지 설치
```
# build-essential 및 cmake 설치
sudo apt-get install build-essential cmake

# 특정 포멧의 이미지 파일을 Read, Write 하기 위한 필요 패키지 설치
$ sudo apt-get install libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev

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
$ sudo apt-get install libatlas-base-dev gfortran libeigen3-de

# python 패키지는 OpenCV-Python 바인딩을 위한 패키지, Numpy는 매트릭스 연산등을 빠르게 처리
$ sudo apt-get install python2.7-dev python3-dev python-numpy python3-numpy
```
### 3.2 OpenCV 컴파일 및 설치
```
# 소스 코드 저장 할 임시 디렉토리 생성 및 이동
$ mkdir opencv
$ cd opencv


# OpenCV 4.1.2 소스코드를 다운 받아 압축을 풀어준다
$ wget -O opencv.zip https://github.com/opencv/opencv/archive/4.1.2.zip
$ unzip opencv.zip

# opencv_contrib 다운 및 압축 풀어준다 ( SIFT, SURF 등을 사용하기 위해 필요 )
$ wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/4.1.2.zip
$ unzip opencv_contrib.zip

# 두개의 디렉토리 생성 확인
$ ls -d */

# opencv-4.1.2 디렉토리로 이동하여 build 디렉토리 생상 및 build 디렉토리로 이동 ( 컴파일은 build 디렉토리에서 이루어짐 )
$ cd opencv-4.1.2
$ mkdir build
$ cd build

# cmake를 사용하여 OpenCV 컴파일 설정
$ cmake -D CMAKE_BUILD_TYPE=RELEASE \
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
-D ENABLE_NEON=ON \
-D ENABLE_VFPV3=ON \
-D WITH_QT=OFF \
-D WITH_GTK=ON \
-D WITH_OPENGL=ON \
-D OPENCV_ENABLE_NONFREE=ON \
-D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib-4.1.2/modules \
-D WITH_V4L=ON \
-D WITH_FFMPEG=ON \
-D WITH_XINE=ON \
-D ENABLE_PRECOMPILED_HEADERS=OFF \
-D BUILD_NEW_PYTHON_SUPPORT=ON \
-D OPENCV_GENERATE_PKGCONFIG=ON ../

# 컴파일 시 메모리 부족으로 에러가 나지 않도록 swap 공간을 늘려야함
# CONF_SWAPSIZE 변수값을 2048로 수정
$ sudo vim /etc/dphys-swapfile
...
# set size to absolute value, leaving empty (default) then uses computed value
#   you most likely don't want this, unless you have an special disk situation
CONF_SWAPSIZE=2048

swap을 재시작하여 변경된 설정값을 반영
$ sudo /etc/init.d/dphys-swapfile restart

# make 명령을 사용하여 컴파일 시작 ( -j4 옵션을 주고 진행 )
# python 라이브러리 빌드부분에서 오랫동안 멈춰 있으면 Ctrl +C를 눌러 중지하고 make 명령으로 다시 진행
$ make -j4

컴파일 결과물을 설치
$ sudo make install

# opencv 라이브러리를 찾을 수 있도록 다음 명령을 실행
$ sudo ldconfig

# /etc/dphys-swapfile 파일을 열어서 CONF_SWAPSIZE 변수값을 다시 100으로 수정하고 재시작
$ sudo vim /etc/dphys-swapfile
...
# set size to absolute value, leaving empty (default) then uses computed value
#   you most likely don't want this, unless you have an special disk situation
CONF_SWAPSIZE=100

$ sudo /etc/init.d/dphys-swapfile restart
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
'4.1.2'

$ python3

Python 3.7.3 (default, Apr  3 2019, 05:39:12) 
[GCC 8.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import cv2
>>> cv2.__version__
'4.1.2'

# open 함수의 아규먼트를 -1로 해야 정상 작동, 0으로 하면 카메라를 열지 못하고 무한 대기 상태에 빠지게 됨
$ sudo nano video.py
# 다음부분을 수정
...
#cap.open(deviceID + apiID)
cap = cv.VideoCapture(-1)

# build 디렉토리를 생성하여 컴파일을 진행
$ mkdir build
$ cd build
$ cmake ..
$ make
```
