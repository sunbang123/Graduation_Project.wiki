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

# 🌱 ESP32 및 라즈베리 파이 5를 이용한 토양 수분 센서 실습 가이드

ESP32와 라즈베리 파이 5를 활용하여 스마트 화분 시스템을 만들어봅시다!

## 📋 준비물

| 항목 | 수량 |
|------|------|
| 라즈베리 파이 5 | 1 |
| ESP32 개발 보드 | 1 |
| 아날로그 토양 수분 센서 | 1 |
| 점퍼 와이어 | 다수 |
| 브레드보드 | 1 |
| 마이크로 SD 카드 (64GB) | 1 |
| USB 케이블 (ESP32용) | 1 |

## 🔧 하드웨어 설정

1. 토양 수분 센서를 ESP32의 아날로그 핀(예: GPIO 36)에 연결
2. ESP32를 USB 케이블을 통해 라즈베리 파이 5에 연결
3. (선택) 워터 펌프를 ESP32의 디지털 출력 핀에 연결

## 구조도

<img width="554" alt="image" src="https://github.com/user-attachments/assets/c6f5e4a9-c346-43ac-af66-3a49fee922f9">

- 라즈베리 파이 5와 ESP32: USB 케이블을 통해 연결됩니다. 이는 전원 공급과 데이터 통신을 위한 것입니다.
- ESP32와 토양 수분 센서:
  - GPIO 36 (ADC): ESP32의 아날로그 입력 핀에 센서의 아날로그 출력을 연결합니다.
  - 3.3V: ESP32의 3.3V 출력을 센서의 VCC에 연결합니다.
  - GND: ESP32의 GND를 센서의 GND에 연결합니다.

- 구체적인 연결 방법:
  - 라즈베리 파이 5: USB 포트를 통해 ESP32와 연결됩니다.
  - ESP32: GPIO 36 (ADC): 토양 수분 센서의 아날로그 출력 핀에 연결
  - 3.3V: 토양 수분 센서의 VCC에 연결
  - GND: 토양 수분 센서의 GND에 연결
  - 토양 수분 센서:
    - VCC: ESP32의 3.3V에 연결
    - GND: ESP32의 GND에 연결
    - 아날로그 출력: ESP32의 GPIO 36 (ADC)에 연결

## 💻 소프트웨어 설정

### 라즈베리 파이 5 설정
1. 라즈베리 파이 OS (64비트) 설치
2. 필요한 라이브러리 설치: 
   ```
   pip install paho-mqtt
   ```

### ESP32 설정
1. Arduino IDE 설치 및 ESP32 보드 매니저 추가
2. ESP32 보드용 Arduino 코드 작성 및 업로드

## 🔍 ESP32에서 센서 데이터 읽기

ESP32는 내장 ADC를 사용하여 아날로그 센서 데이터를 직접 읽을 수 있습니다:

```cpp
const int soilMoisturePin = 36;  // GPIO 36 (ADC0)

void setup() {
  Serial.begin(115200);
}

void loop() {
  int moistureValue = analogRead(soilMoisturePin);
  int moisturePercent = map(moistureValue, 4095, 0, 0, 100);
  
  Serial.printf("Moisture: %d%%\n", moisturePercent);
  delay(1000);
}
```

## 🧮 주요 기능

1. **수분 함량 계산**: ADC 값을 퍼센트로 변환 (ESP32에서 수행)
   
2. **임계값 설정 및 알림** (라즈베리 파이에서 처리):
   ```python
   if moisture_percent < THRESHOLD:
       print("물 주세요!")
   ```

3. **워터 펌프 제어** (ESP32에서 수행, 선택적):
   ```cpp
   const int pumpPin = 13;  // GPIO 13 for pump control
   
   void controlPump(bool status) {
     digitalWrite(pumpPin, status ? HIGH : LOW);
   }
   ```

4. **데이터 전송**: ESP32에서 라즈베리 파이로 MQTT를 통해 데이터 전송
   ```cpp
   // ESP32 코드
   #include <PubSubClient.h>
   // MQTT 설정 코드 생략
   
   client.publish("garden/moisture", String(moisturePercent).c_str());
   ```

## 🐍 라즈베리 파이 Python 코드

```python
import paho.mqtt.client as mqtt
import json

MQTT_BROKER = "localhost"
MQTT_TOPIC = "garden/moisture"
THRESHOLD = 30

def on_message(client, userdata, message):
    payload = json.loads(message.payload.decode())
    moisture_percent = payload["moisture"]
    print(f"Moisture: {moisture_percent}%")
    
    if moisture_percent < THRESHOLD:
        print("Soil is dry. Consider watering.")

client = mqtt.Client()
client.on_message = on_message

client.connect(MQTT_BROKER, 1883)
client.subscribe(MQTT_TOPIC)

try:
    print("Listening for moisture data...")
    client.loop_forever()
except KeyboardInterrupt:
    print("Program stopped")
finally:
    client.disconnect()
```

## 📊 데이터 분석 및 시각화

- InfluxDB를 사용한 시계열 데이터 저장
- Grafana로 실시간 대시보드 구현

## 🚀 심화 학습

1. 머신러닝 모델로 수분 예측 (라즈베리 파이에서 TensorFlow Lite 사용)
2. 다중 ESP32 및 센서 통합
3. 자동 급수 시스템 구현 (ESP32에서 펌프 제어)

## ⚠️ 주의사항

- 전기 연결 시 안전에 유의
- 물과 전자기기 접촉 주의
- ESP32 및 라즈베리 파이 5 발열 관리

## 🔗 시스템 구조

```mermaid
graph TD
    A[토양 수분 센서] -->|아날로그 신호| B[ESP32]
    B -->|MQTT| C[라즈베리 파이 5]
    C -->|데이터 처리| D[InfluxDB]
    D -->|시각화| E[Grafana 대시보드]
    C -->|조건부 작동| F[워터 펌프]
```

이 구조는 센서 데이터 수집부터 시각화까지의 전체 흐름을 보여줍니다.