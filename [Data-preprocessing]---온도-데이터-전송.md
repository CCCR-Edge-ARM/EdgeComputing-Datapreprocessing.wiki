# 측정된 온도 데이터 전송 및 전처리

## Sensor Node
Sensor Node - udp 소켓통신

 - thermal-sending-sensor.py
```python
import socket
from Adafruit_AMG88xx import Adafruit_AMG88xx

# Edge Node IP Address & Port
UDP_IP = '192.168.0.4'
UDP_PORT = 9506

# UDP 프로토콜 소켓 통신
sock2 = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

# 열화상 카메라의 온도 데이터
sensor = Adafruit_AMG88xx()

while(1):

	# 온도 데이터 저장(픽셀의 온도값들이 리스트로 저장)
    list_thermal = sensor.readPixels()

    # 픽셀의 온도값을 실수형에서 문자로 변환
    for i in range(len(list_thermal)):
        list_thermal[i]=str(list_thermal[i])

    # 온도 데이터를 리스트에서 문자열로 변환
    thermal = (' '.join(list_thermal))

    # 온도 테이터 송신(문자열을 인코딩해야 송신가능)
    sock2.sendto(thermal.encode(),(UDP_IP,UDP_PORT))
```
>[solved]
>온도 데이터 전송의 첫번째 코드
>```python
>import socket
>from Adafruit_AMG88xx import Adafruit_AMG88xx
>
># Edge Node IP Address & Port
>UDP_IP = '192.168.0.4'
>UDP_PORT = 9506
>
># UDP 프로토콜 소켓 통신
>sock2 = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
>
># 열화상 카메라의 온도 데이터
>sensor = Adafruit_AMG88xx()
>
>while(1):
>
>    # 온도 데이터 저장(픽셀의 온도값들이 리스트로 저장)
>    list_thermal = sensor.readPixels()
>
>    # 온도 테이터 송신
>    sock2.sendto(thermal,(UDP_IP,UDP_PORT))
>```
>컴파일 에러 발생
>```bash
>Traceback (most recent call last):
>  File "thermal-sending-sensor.py", line 20, in <module>
>    sock2.sendto(list_theraml,(UDP_IP,UDP_PORT))
>TypeError: a bytes-like object is required, not 'list'
>```
>원인 : 리스트 형태의 데이터는 전송 불가능 → 다음 코드 추가
>>```python
>>    # 온도 데이터를 리스트에서 문자열로 변환
>>    thermal = (' '.join(list_thermal))
>>```
>
>추가한 후 실행 → 컴파일 에러 발생
>```
>Traceback (most recent call last):
>  File "thermal-sending-sensor.py", line 20, in <module>
>    thermal = (' '.join(list_thermal))
>TypeError: sequence item 0: expected str instance, int found
>```
>원인 : ''.join(list_name)을 쓸 때, list의 모든 값들은 문자여야함. 정수이거나 실수이면 이와 같은 에러가 발생 → 다음 코드 추가
>>```python
>>    # 픽셀의 온도값을 실수형에서 문자로 변환
>>    for i in range(len(list_thermal)):
>>      list_thermal[i]=str(list_thermal[i])
>>```
>추가한 후 실행 → 컴파일 에러 발생
>```
>Traceback (most recent call last):
>  File "thermal-sending-sensor.py", line 27, in <module>
>    sock2.sendto(thermal,(UDP_IP,UDP_PORT))
>TypeError: a bytes-like object is required, not 'str'
>```
>원인 : 소켓 통신시 byte만 전송 가능함. 문자열은 전송 불가능
> 파이썬 문자열의 encode() 메소드는 문자열을 byte로 변환해주는 메소드 → 다음 코드 변경
>>```python
>>    # 온도 테이터 송신(문자열을 인코딩해야 송신가능)
>>    sock2.sendto(thermal.encode(),(UDP_IP,UDP_PORT))
>>```


## Edge Node
Edge - udp 소켓통신

 - thermal-receiving-edge.py
```python
import socket

# Edge Node IP Address & Port
UDP_IP = "192.168.0.4"
UDP_PORT2 = 9506

# UDP 프로토콜 소켓 통신
sock2 = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock2.bind((UDP_IP, UDP_PORT2))


while(1):

	# 온도 데이터 수신
    data2, addr = sock2.recvfrom(1024)

    # 수신한 온도데이터 디코딩
    thermal=data2.decode()

    # 온도데이터를 문자열에서 리스트로 변환
    thermal=thermal.split()

    # 문자로 변환되었던 픽셀의 온도 값들을 실수형으로 변환
    thermal=list(map(float, thermal))

    # 픽셀의 온도데이터 평균 (소수점 1자리까지 표현)
    thermal=sum(thermal, 0.0)/len(thermal)
    thermal=round(thermal,1)

    # 온도값 출력
    print(thermal)
```