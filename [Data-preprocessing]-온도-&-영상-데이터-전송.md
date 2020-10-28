# 온도&영상 데이터 전송 , 전처리 후<br> 추출 데이터를 데이터 베이스에 입력

## Sensor Node
Sensor Node - udp 소켓통신

- 온도 데이터 송신
 - thermal_sending_sensor.py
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

- 영상 데이터 송신
- image_sending_sensor.py
```python
import socket
import os
import cv2

# Edge Node IP Address & Port
UDP_IP = '192.168.0.4'
UDP_PORT = 9505

# UDP 프로토콜 소켓 통신
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

# 얼굴인식 객체 및 학습파일 참조
recognizer = cv2.face.LBPHFaceRecognizer_create()
recognizer.read('trainer/trainer.yml')
cascadePath = "haarcascades/haarcascade_frontalface_default.xml"
faceCascade = cv2.CascadeClassifier(cascadePath);
font = cv2.FONT_HERSHEY_SIMPLEX

#id 카운트 시작
id = 0

# id에 저장할 사용자 설정
names = ['0', 'HS', 'HWJ', 'HSH', 'FUNFUN']

# 카메라 모듈의 영상테이터 
cap = cv2.VideoCapture(0)
cap.set(3, 640) # 영상의 크기(넓이)
cap.set(4, 480) # 영상의 크기(높이)

while True:

    # 영상데이터를 frame에 저장
    ret, frame = cap.read()
    d = frame.flatten()
    s = d.tostring()
    
    # 얼굴 인식
    gray = cv2.cvtColor(frame,cv2.COLOR_BGR2GRAY)
    
    faces = faceCascade.detectMultiScale(
        gray,
        scaleFactor = 1.2,
        minNeighbors = 5,
       )
    for(x,y,w,h) in faces:
        cv2.rectangle(frame, (x,y), (x+w,y+h), (0,255,0), 2)
        id, confidence = recognizer.predict(gray[y:y+h,x:x+w])
        # Check if confidence is less them 100 ==> "0" is perfect match
        if (confidence < 100):
            id = names[id]
            confidence = "  {0}%".format(round(100 - confidence))
        else:
            id = "unknown"
            confidence = "  {0}%".format(round(100 - confidence))
        
        # 출력 영상에 사용자 출력
        cv2.putText(frame, str(id), (x+5,y-5), font, 1, (255,255,255), 2)
        cv2.putText(frame, str(confidence), (x+5,y+h-5), font, 1, (255,255,0), 1)

    # 영상 출력
    cv2.imshow('camera', frame)

    # UDP는 한번에 데이터를 65,535 Byte 까지 전송가능 - 영상데이터 분할 전송이 필요함
    # 분할된 데이터 송신 (데이터의 크기 = 640(영상 너비)*480(영상 높이)*3(RGB)/20(분할 수) = 46080)
    for i in range(20):
        sock.sendto(bytes([i]) + s[i*46080:(i+1)*46080], (UDP_IP, UDP_PORT))

        k = cv2.waitKey(100) & 0xff # 'ESC'를 누르면 종료
        if k == 27:
            break
```
<br><br><br>
## Edge Node
Edge - udp 소켓통신

- Sensor Node에서 송신된 데이터를 수신 후 얼굴인식 학습파일을 이용하여 사용자 인식 후<br> 사용자의 id, 이름, 측정온도, 측정날짜, 측정장소를 DB instance에 설치되어있는 DB에 전송 
- edge-cloud.py
```python
import socket
import numpy
import cv2
import os
import datetime
from time import sleep
import pymysql

# Edge Node IP Address & Port
UDP_IP = "192.168.0.4"
UDP_PORT = 9505
UDP_PORT2 = 9506

# UDP 프로토콜 소켓 통신
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock2 = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((UDP_IP, UDP_PORT))
sock2.bind((UDP_IP, UDP_PORT2))

# 분할 영상 데이터를 저장하기 위한 리스트 생성
s = [b'\xff' * 46080 for x in range(20)]

# 얼굴인식 객체 및 학습파일 참조
recognizer = cv2.face.LBPHFaceRecognizer_create()
recognizer.read('trainer/trainer.yml')
cascadePath = "haarcascades/haarcascade_frontalface_default.xml"
faceCascade = cv2.CascadeClassifier(cascadePath);
font = cv2.FONT_HERSHEY_SIMPLEX

#id 카운트 시작
id = 0

# id에 저장할 사용자 설정: example ==> loze: id=1,  etc
names = ['0', 'HS', 'HWJ', 'HSH', 'FUNFUN']

while True:        
	picture = b''
	
	# 분할된 데이터 수신
       	data, addr = sock.recvfrom(46081)
        	s[data[0]] = data[1:46081]

	# 분할된 데이터를 다시 합쳐서 이미지로 변환
	if data[0] == 19:
		for i in range(20):
			picture += s[i]
		frame = numpy.fromstring(picture, dtype=numpy.uint8)
		frame = frame.reshape(480, 640, 3)

		# 얼굴 인식
		gray = cv2.cvtColor(frame,cv2.COLOR_BGR2GRAY)                   
		faces = faceCascade.detectMultiScale( 
			gray,
			scaleFactor = 1.2,
			)
		for(x,y,w,h) in faces:
			cv2.rectangle(frame, (x,y), (x+w,y+h), (0,255,0), 2)

			# 사용자 인식
			id, confidence = recognizer.predict(gray[y:y+h,x:x+w])
			if (confidence < 100):
				user = names[id]
				confidence = "  {0}%".format(round(100 - confidence))

				# 얼굴 인식 될 시 온도 데이터 수신
				data2, addr = sock2.recvfrom(1024)
				# 수신한 온도데이터 디코딩
				thermal = data2.decode()
				# 온도데이터를 문자열에서 리스트로 변환
				thermal = thermal.split()
				# 문자로 변환되었던 픽셀의 온도 값들을 실수형으로 변환
				thermal = list(map(float, thermal))
				# 픽셀의 온도데이터 평균 (소수점 1자리까지 표현)
				thermal = sum(thermal, 0.0)/len(thermal)
				thermal = round(thermal,1)

				# 현재시간
                                now=datetime.datetime.now()
				# 날짜 저장
                               	date=now.strftime('%Y-%m-%d')
				# 시간 저장
                               	time=now.strftime('%H:%M:%S')

				# DB instance의 armtong db에 접속
				db = pymysql.connect(host='192.168.0.150', port=3306, user='stack', 
passwd='stack', db='armtong_proj', charset='utf8')
                               	cursor = db.cursor()

				# SQL 실행 (TEMPERATURE 테이블 사용)
				cursor = db.cursor()
				sql = "select * from TEMPERATURE"
				cursor.execute(sql)
				# SQL 실행 (id, 측정온도, 측정시간, 측정장소를 입력)
				sql2 = "INSERT INTO TEMPERATURE (member_idx,temperature_tem,temperature_date,
temperature_time,temperature_location) VALUES (%s, %s, %s, %s, 'guro.seoul');"
                                cursor.execute(sql2, (id, thermal, date, time))
				# Connection 객체의 commit() 메서드를 사용
				db.commit()
				# Connection 객체의 close() 메서드를 사용하여 DB 연결 종료
				db.close()

			else:

				# 저장되지 않은 사용자일 경우 unkwon으로 표시
				id = 999
				user = "unknown"
				confidence = "  {0}%".format(round(100 - confidence))

				# 얼굴 인식 될 시 온도 데이터 송신
				data2, addr = sock2.recvfrom(1024)
				# 수신한 온도데이터 디코딩
				thermal = data2.decode()
				# 온도데이터를 문자열에서 리스트로 변환
				thermal = thermal.split()
				# 문자로 변환되었던 픽셀의 온도 값들을 실수형으로 변환
				thermal = list(map(float, thermal))
				# 픽셀의 온도데이터 평균 (소수점 1자리까지 표현)
				thermal = sum(thermal, 0.0)/len(thermal)
				thermal = round(thermal,1)

				# 현재시간
                                now=datetime.datetime.now()
				# 날짜 저장
                               	date=now.strftime('%Y-%m-%d')
				# 시간 저장
                               	time=now.strftime('%H:%M:%S')

				# DB instance의 armtong db에 접속
				db = pymysql.connect(host='192.168.0.150', port=3306, user='stack', passwd='stack', db='armtong_proj', charset='utf8')
                               	cursor = db.cursor()

				# SQL 실행 (TEMPERATURE 테이블 사용)
				cursor = db.cursor()
				sql = "select * from TEMPERATURE"
				cursor.execute(sql)
				# SQL 실행 (id, 측정온도, 측정시간, 측정장소를 입력)
				sql2 = "INSERT INTO TEMPERATURE (member_idx,temperature_tem,temperature_date,temperature_time,temperature_location) VALUES (%s, %s, %s, %s, 'guro.seoul');"
                                cursor.execute(sql2, (id, thermal, date, time))
				# Connection 객체의 commit() 메서드를 사용
				db.commit()
				# Connection 객체의 close() 메서드를 사용하여 DB 연결 종료
				db.close()

		k = cv2.waitKey(100) & 0xff # 'ESC'를 누르면 종료
		if k == 27:
			break
print("\n [INFO] Exiting Program")

```
