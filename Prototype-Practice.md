# Prototype Practice

> 🔧 프로토타입 구현
> - Raspberry Pi 실습 구현
> - Node-RED 플로우 구현
> - Home Assistant 연동

## 모션 센서 실습

### 기능 작동 방식
<img width=500px src="https://github.com/user-attachments/assets/624211c7-3530-4763-a53c-475af669c678">

- PIR(Passice Infrared) 인체 감지 적외선 센서.
- 적외선을 감지하여 움직임을 감지함. 에너지 절약 조명 (ex) 일반 건물의 복도 조명

### 구조도
<img width=500px src="https://github.com/user-attachments/assets/55443c5d-24cc-4c7f-9860-78f94e881997">

### 예제 코드

```
from gpiozero import MotionSensor, LED

pir=MotionSensor(18) # PIR 연결 핀 INPUT으로 지정: GPIO 18
led=LED(15) # LED 연결 핀 OUTPUT으로 지정 : GPIO 15

# 무한반복
while True:
 if pir.value == 1: # 센서에 인식되었을 때 LED ON
  led.on()
  print("motion detect")
 else: # 센서에 인식되지 않았을 때 LED OFF
  led.off()
  print("no motion")
```
- 움직임이 감지되면 LED가 동작하고 설정한 일정 시간 뒤에 꺼짐. 동작 시간은 코드 또는 모듈 저항기를 통해 설정

### 실습 장치

<img width=300px src="https://github.com/user-attachments/assets/6ef29528-4b23-4832-8f5b-a79d241a3110">

- 구조도 그림과 똑같은 모션센서를 사용함.
