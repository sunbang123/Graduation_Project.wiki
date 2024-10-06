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

* * *

## 🌱 라즈베리 파이 5 토양 수분 센서 실습 가이드

라즈베리 파이 5와 토양 수분 센서로 스마트 화분 시스템을 만들어봅시다!

## 📋 준비물

| 항목 | 수량 |
|------|------|
| 라즈베리 파이 5 | 1 |
| 토양 수분 센서 (YL-69) | 1 |
| ADC (MCP3008) | 1 |
| 점퍼 와이어 | 다수 |
| 브레드보드 | 1 |
| 마이크로 SD 카드 (64GB) | 1 |

## 🔧 하드웨어 설정

1. 토양 수분 센서를 MCP3008의 채널 0에 연결
2. MCP3008을 라즈베리 파이 5의 SPI 핀에 연결
3. (선택) 워터 펌프를 GPIO 핀에 연결

## 💻 소프트웨어 설정

1. 라즈베리 파이 OS (64비트) 설치
2. SPI 활성화: `sudo raspi-config` → Interface Options → SPI → Yes
3. 라이브러리 설치: `pip install spidev RPi.GPIO`

## 🔍 ADC에서 센서 데이터 읽기

ADC(Analog-to-Digital Converter)는 아날로그 신호를 디지털로 변환합니다:

1. SPI 통신 초기화
2. ADC에 데이터 요청 명령 전송
3. ADC로부터 데이터 수신
4. 수신 데이터를 10비트 값(0-1023)으로 변환

```python
def read_adc(channel):
    adc = spi.xfer2([1, (8 + channel) << 4, 0])
    return ((adc[1] & 3) << 8) + adc[2]
```

## 🧮 주요 기능

1. **수분 함량 계산**: ADC 값을 퍼센트로 변환
   ```python
   def convert_to_percent(value):
       return 100 - int(value / 1023 * 100)
   ```

2. **임계값 설정 및 알림**:
   ```python
   if moisture_percent < THRESHOLD:
       print("물 주세요!")
   ```

3. **워터 펌프 제어** (선택):
   ```python
   def control_pump(status):
       GPIO.output(PUMP_PIN, status)
   ```

4. **실시간 데이터 처리 및 저장**:
   ```python
   # AWS IoT Core로 데이터 전송 예시
   aws_iot.publish("topic/moisture", json.dumps({"moisture": moisture_percent}))
   ```

## 🐍 전체 Python 코드

```python
import spidev
import time
import RPi.GPIO as GPIO

spi = spidev.SpiDev()
spi.open(0, 0)
spi.max_speed_hz = 1000000

MOISTURE_CHANNEL = 0
THRESHOLD = 30
PUMP_PIN = 18

GPIO.setmode(GPIO.BCM)
GPIO.setup(PUMP_PIN, GPIO.OUT)

def read_adc(channel):
    adc = spi.xfer2([1, (8 + channel) << 4, 0])
    return ((adc[1] & 3) << 8) + adc[2]

def convert_to_percent(value):
    return 100 - int(value / 1023 * 100)

def control_pump(status):
    GPIO.output(PUMP_PIN, status)

try:
    while True:
        moisture = read_adc(MOISTURE_CHANNEL)
        moisture_percent = convert_to_percent(moisture)
        print(f"Moisture: {moisture_percent}%")
        
        if moisture_percent < THRESHOLD:
            print("Soil is dry. Turning on pump.")
            control_pump(GPIO.HIGH)
        else:
            control_pump(GPIO.LOW)
        
        time.sleep(1)

except KeyboardInterrupt:
    print("Program stopped")
finally:
    spi.close()
    GPIO.cleanup()
```

## 📊 데이터 분석 및 시각화

- AWS를 활용한 클라우드 데이터 저장
- Node-RED로 실시간 대시보드 구현

## 🚀 심화 학습

1. 머신러닝 모델로 수분 예측
2. 다중 센서 통합
3. 자동 급수 시스템 구현

## ⚠️ 주의사항

- 전기 연결 시 안전에 유의
- 물과 전자기기 접촉 주의
- 라즈베리 파이 5 발열 관리