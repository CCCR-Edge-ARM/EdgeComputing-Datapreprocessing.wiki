# 영상 데이터 전송 및 전처리

## Sensor Node
Sensor Node - udp 소켓통신

**영상 데이터 송신**
 - image-sending-sensor.py
```python
import socket
import cv2
import os

# Edge Node IP Address & Port
UDP_IP = '192.168.0.4'
UDP_PORT = 9505

# UDP 프로토콜 소켓 통신
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

# 카메라 모듈의 영상테이터 
cap = cv2.VideoCapture(0)
cap.set(3, 640) # 영상의 크기(넓이)
cap.set(4, 480) # 영상의 크기(높이)

while True:

    # 영상데이터를 frame에 저장
    ret, frame = cap.read()

    # 상하 반전
    frame = cv2.flip(frame, -1)
    
    d = frame.flatten()
    s = d.tostring()

    # 영상 출력
    cv2.imshow('camera', frame)

    # 분할된 데이터 송신
    for i in range(20):
        sock.sendto(bytes([i]) + s[i*46080:(i+1)*46080], (UDP_IP, UDP_PORT))

        k = cv2.waitKey(100) & 0xff # 'ESC'를 누르면 종료
        if k == 27:
            break
```



## Edge Node
Edge - udp 소켓통신

**1. 영상데이터 송신 및 얼굴 샘플이미지 생성**
 - face_dataset_edge.py
```python
import socket
import numpy
import cv2
import os
import datetime

# Edge Node IP Address & Port
UDP_IP = "192.168.0.4"
UDP_PORT = 9505

# # UDP 프로토콜 소켓 통신
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((UDP_IP, UDP_PORT))

# 영상 분할을 저장하기 위한 리스트 생성
s = [b'\xff' * 46080 for x in range(20)]

# 얼굴인식 객체 참조
face_detector = cv2.CascadeClassifier('haarcascades/haarcascade_frontalface_default.xml')

# id 입력
face_id = input('\n enter user id end press <return> ==>  ')
print("\n [INFO] Initializing face capture. Look the camera and wait ...")

# 사용자의 얼굴 데이터를 수집 및 저장
count = 0
while True:
    picture = b''

    # 라즈베리파이에서 데이터 수신
    data, addr = sock.recvfrom(46081)
    s[data[0]] = data[1:46081]

    # 리스트로 들어온 분할된 데이터를 다시 합쳐서 이미지로 변환
    if data[0] == 19:
        for i in range(20):
            picture += s[i]
        frame = numpy.fromstring(picture, dtype=numpy.uint8)
        frame = frame.reshape(480, 640, 3)

        # 얼굴 인식 
        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
        faces = face_detector.detectMultiScale(gray, 1.3, 5)

        # 이미지에서 얼굴이 인식되면 얼굴부분 추출
        for (x,y,w,h) in faces:
            cv2.rectangle(frame, (x,y), (x+w,y+h), (255,0,0), 2)
            count += 1
            # 인식된 얼굴부분을 저장
            cv2.imwrite("dataset/User." + str(face_id) + '.' + str(datetime.datetime.now()) + ".jpg", gray[y:y+h,x:x+w])

        k = cv2.waitKey(100) & 0xff # 'ESC'를 누르면 종료
        if k == 27:
            break
        elif count >= 30: # count의 수만큼 샘플 이미지 생성 후 종료
            break
print("\n [INFO] Exiting Program")
```
>[solved]
>문제 : 얼굴 추출 이미지파일이 생성이 안됨
>원인 : 이미지 파일이 생성되는 디렉토리의 권한문제로 인해 파일 생성이 안되었음
>User vraptor의 디렉토리 및 파일들을 복사하여 User edge에 붙여넣기 하였기 때문에 발생한 문제
>해결 : 이미지 파일이 생생되는 디렉토리의 권한을 변경

<br><br><br>
**2. 샘플이미지를 통해 얼굴(사용자) 학습**
 - face_dataset_edge.py
```python
import cv2
import numpy as np
from PIL import Image
import os

# 샘플 이미지 저장 디렉토리 설정
path = 'dataset'
recognizer = cv2.face.LBPHFaceRecognizer_create()
detector = cv2.CascadeClassifier("haarcascades/haarcascade_frontalface_default.xml");

# 얼굴 샘플파일로 라벨링 작업
def getImagesAndLabels(path):
    imagePaths = [os.path.join(path,f) for f in os.listdir(path)]     
    faceSamples=[]
    ids = []
    for imagePath in imagePaths:
        PIL_img = Image.open(imagePath).convert('L') # convert it to grayscale
        img_numpy = np.array(PIL_img,'uint8')
        id = int(os.path.split(imagePath)[-1].split(".")[1])
        faces = detector.detectMultiScale(img_numpy)
        for (x,y,w,h) in faces:
            faceSamples.append(img_numpy[y:y+h,x:x+w])
            ids.append(id)
    return faceSamples,ids
print ("\n [INFO] Training faces. It will take a few seconds. Wait ...")
faces,ids = getImagesAndLabels(path)
recognizer.train(faces, np.array(ids))

# 생생된 모델을 저장
recognizer.write('trainer/trainer.yml') # recognizer.save() worked on Mac, but not on Pi
# print the numer of faces trained and end program
print("\n [INFO] {0} faces trained. Exiting Program".format(len(np.unique(ids))))
```

<br><br><br>
**3. Sensor노드에서 송신된 영상 데이터를 수신 후 얼굴 학습파일을 참조하여 사용자 확인 및 사용자, 날짜, 장소를 출력**
 - face_dataset_edge.py
```python
import socket
import numpy
import cv2
import os
import datetime

# Edge Node IP Address & Port
UDP_IP = "192.168.0.4"
UDP_PORT = 9505

# UDP 프로토콜 소켓 통신
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((UDP_IP, UDP_PORT))

# 영상 분할을 저장하기 위한 리스트 생성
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
names = ['HSH', 'HS', 'HWJ']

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
			minNeighbors = 5,
			#minSize = (int(minW), int(minH)),
			)
		for(x,y,w,h) in faces:
			cv2.rectangle(frame, (x,y), (x+w,y+h), (0,255,0), 2)

			# 사용자 인식
			id, confidence = recognizer.predict(gray[y:y+h,x:x+w])
			if (confidence < 100):
				user = names[id]
				confidence = "  {0}%".format(round(100 - confidence))
				
				#이름, 날짜, 장소 출력
				print(user, datetime.datetime.now(), "guro.seoul")
			else:

				# 저장되지 않은 사용자일 경우 unkwon으로 표시
				user = "unknown"
				confidence = "  {0}%".format(round(100 - confidence))
				
				#이름, 날짜, 장소 출력
				print(user, datetime.datetime.now(), "guro.seoul")

		k = cv2.waitKey(100) & 0xff # 'ESC'를 누르면 종료
        if k == 27:
            break
print("\n [INFO] Exiting Program")
```






