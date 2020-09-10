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
- Sensor resolution : 3280 × 2464 pixels
- Pixel size : 1.12 µm x 1.12 µm

<br><br>
# 얼굴인식 시스템
### Raspbian 설치 및 연결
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

![3](https://user-images.githubusercontent.com/66814895/92721903-c47c8300-f3a1-11ea-9b11-39c57d88acae.png)

### 카메라 모듈 연결
- 사진의 빨간 원이 있는 부분을 들어올려 카메라의 연결부가 들어갈 수 있게 해줌
![KakaoTalk_20200910_184931024](https://user-images.githubusercontent.com/66814895/92713972-8e85d180-f396-11ea-8c9d-36c5c7a68fbf.jpg)

- 사진의 모습처럼 카메라 모듈 연결부의 파란색쪽이 라즈베리파이 연결부의 검은색쪽으로 한 후 연결하고 들어올렸던 부분을 눌러 고정
![KakaoTalk_20200910_184930567](https://user-images.githubusercontent.com/66814895/92714161-d278d680-f396-11ea-87bc-c99c314f1300.jpg)

- 터미널에 raspi-config 를 입력 후 카메라 활성화

![1](https://user-images.githubusercontent.com/66814895/92720624-d3623600-f39f-11ea-825c-7ecf2fe1af2e.png)

        터미널 창에서 raspi-config 입력 후 5.Interfacing Options 선택

