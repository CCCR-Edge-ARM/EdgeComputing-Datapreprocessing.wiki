# 프로젝트 환경

- 사용한 기기
    - Rasberry Pi 4
    - SparkFun Grid-EYE Infrared Array Breakout - AMG8833 
- 운영체제 버전 : Raspberry Pi OS (32-bit) with desktop

## 기기 사양
### 1. Raspberry Pi 4
- CPU : 4
- Memory : 4GB
- Disk : microSD 16GB

## 2. [SparkFun Grid-EYE Infrared Array Breakout - AMG8833](http://vctec.co.kr/product/grid-eye-%EC%A0%81%EC%99%B8%EC%84%A0-%EC%97%B4%EC%83%81-%EC%B9%B4%EB%A9%94%EB%9D%BC-%EB%AA%A8%EB%93%88-amg8833-sparkfun-grid-eye-infrared-array-breako/13246/)
   - Operating Voltage(Startup): 1.6V - 3.6V
   - Operating Voltage(Timekeeping): 1.5V - 3.6V
   - Current Consumption: 4.5 mA
   - 8x8 Thermopile Array
   - Temperature Range: 0°C to 80°C (32°F to 176°F)
   - Accuracy Rate: ±2.5°C (±4.5°F)
   - Human Detection Distance: 7m or less (22.966ft)
   - I2C Address: 0x69 (open jumper, default) or 0x68 (closed jumper)
   - 2x Qwiic Connection Ports
<br><br>
# 열화상 시스템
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
## 2. 열화상 카메라 연결

- 라즈베리파이의 GPIO<br>
![4](https://user-images.githubusercontent.com/66814895/94336079-34823e80-001b-11eb-8eb9-ee5e9163cbbd.png)

- 카메라와의 통신방식 : I2C<br>

- 라즈베리파이와 카메라 연결<br>
![4](https://user-images.githubusercontent.com/66814895/94336180-1a952b80-001c-11eb-9c51-ee8cac83fc97.png)

![제목 없음](https://user-images.githubusercontent.com/66814895/94336294-043b9f80-001d-11eb-8c99-a9f0102ccceb.png)

- raspi-config에서 I2C 활성화 

![10](https://user-images.githubusercontent.com/66814895/94337729-c4c68080-0027-11eb-8182-5f3da79a4901.png)

- 연결확인
```bash
# I2C-tools 설치
$ sudo apt-get install -y i2c-tools 

# I2C 활성화 확인
$ ls /dev/*i2c*
```
![11](https://user-images.githubusercontent.com/66814895/94337953-44a11a80-0029-11eb-8edd-75121ed32fb2.png)
```
# 열화상 센서와 연결 확인 - 열화상카메라 I2C address : 0x69
$ i2cdetect -y 1
```
![12](https://user-images.githubusercontent.com/66814895/94339285-cc8c2200-0033-11eb-9459-077060a9d9c3.png)

## 3. 열화상 카메라를 통해 열 측정
>[solved]
>사용된 열화상 카메라는 SparkFun Grid-EYE Infrared Array Breakout - AMG8833<br>
> 이 열화상 카메라가 지원하는것은 아두이노 코드 밖에 없음<br>
>(이 카메라는 i2c통신이지만 아두이노 코드를 보면 아두이노가 읽어들인 값을 시리얼 통신으로 받아오는 형식)<br>
>[Sparkfun 아두이노 코드](https://github.com/sparkfun/SparkFun_GridEYE_Arduino_Library)
>
>같은 AMG8833 열화상 센서를 사용한 카메라중 python코드를 지원하는것을 찾음<br>
>[Adafruit_AMG88xx](https://github.com/adafruit/Adafruit_AMG88xx_python)

- 필요 패키지 설치
```
# 필요 패키지중 python 3.5버전이상이 필요한 패키지가 있으므로 기본 설정을 python3로 변경
# python3을 이용하여 pip3를 설치, python3과 pip3을 python과 pip로 설정
$ sudo apt install python3-pip -y

$ sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.7 1

$ update-alternatives --config python
```
![13](https://user-images.githubusercontent.com/66814895/94337971-7d40f400-0029-11eb-8162-8d5faaeacfab.png)
```
$ sudo apt-get install -y build-essential python-pip python-smbus git 
$ git clone https://github.com/adafruit/Adafruit_Python_GPIO

$ cd Adafruit_Python_GPIO
$ sudo python setup.py install
$ sudo apt-get install -y python-scipy python-pygame
$ sudo pip3 install scipy
$ sudo pip install colour Adafruit_AMG88xx

$ cd ~

# 열화상 센서의 python 코드 예제
$ git clone https://github.com/adafruit/Adafruit_AMG88xx_python
```

- 열 측정
    - 사용된 코드 : [Adafruit AMG88xx](https://github.com/adafruit/Adafruit_AMG88xx_python/tree/master/examples)
    1. text로 출력
    ````bash
    $ python /home/pi/Adafruit_AMG88xx_python/examples/pixels_test.py
    ````
    ![15](https://user-images.githubusercontent.com/66814895/94338639-e0815500-002e-11eb-8258-e42e833ba3bb.png)


   2. 이미지로 출력
   ```
   $ python Adafruit_AMG88xx_python/examples/thermal_cam.py
   ```
   - 얼굴촬영<br>
   ![얼굴 촬영](https://user-images.githubusercontent.com/66814895/94339195-fbee5f00-0032-11eb-8b19-ccda75155e50.png)
   -손가락 촬영<br>
   ![손가락 촬영](https://user-images.githubusercontent.com/66814895/94339196-fd1f8c00-0032-11eb-85fc-685b12463e19.png)


# 문제점
1. 센서의 해상도 및 분해능이 좋지 않아 온도를 제대로 측정하는것이 힘듬
2.센서가 제대로 고정되지 않음 -  납땜필요