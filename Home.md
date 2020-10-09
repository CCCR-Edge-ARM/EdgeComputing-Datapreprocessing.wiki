# 프로젝트 환경

# Sensor Node
- 사용한 기기
    - Rasberry Pi 4
    - Camera Module V2
    - SparkFun Grid-EYE Infrared Array Breakout - AMG8833 

### 1. Raspberry Pi 4
- CPU : 4
- Memory : 4GB
- Disk : microSD 16GB
- OS : Raspberry Pi OS (32-bit) with desktop

### 2. [Camera Module V2](https://www.eleparts.co.kr/goods/view?no=3824792)
- Image SensorSony : IMX 219 PQ CMOS image sensor in a fixed-focus module.
- Resolution : 8-megapixel
- Still picture resolution : 3280 x 2464
- Max image transfer rate : 1080p - 30fps (encode and decode)
                           720p - 60fps
- Connection to Raspberry Pi : 15-pin ribbon cable, to the dedicated 15-pin MIPI Camera Serial Interface (CSI-2)
- Temp range Operating : -20º to 60ºStable image:  -20º to 60º
- Lens size : 1/4”
- Dimensions : 23.86 x 25 x 9mm
- Weight : 3g

### 3. [SparkFun Grid-EYE Infrared Array Breakout - AMG8833](http://vctec.co.kr/product/grid-eye-%EC%A0%81%EC%99%B8%EC%84%A0-%EC%97%B4%EC%83%81-%EC%B9%B4%EB%A9%94%EB%9D%BC-%EB%AA%A8%EB%93%88-amg8833-sparkfun-grid-eye-infrared-array-breako/13246/)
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
# Edge Node : V-raptor 
- CPU : 64bit ARM Cortex-A53 24cores
- Memory : DDR4 16GB
- Disk : M.2 SATA SSD 256GB
- Network : 1Gbps Ethernet
- OS : Ubuntu Server 18.04.5 arm64