# Prototype Practice

> 🔧 프로토타입 구현
> - Raspberry Pi 실습 구현
> - Node-RED 플로우 구현
> - Home Assistant 연동
* * *

# 모션 센서 실습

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
# 🌱 ESP32 및 라즈베리 파이 5를 이용한 토양 수분 센서 실습 가이드 (AWS IoT & Node-RED)

ESP32와 라즈베리 파이 5를 활용하여 AWS IoT Core와 Node-RED를 사용하는 스마트 화분 시스템을 만들어봅시다!

## 📋 준비물

| 항목 | 수량 |
|------|------|
| 라즈베리 파이 5 | 1 |
| ESP32 개발 보드 | 1 |
| 아날로그 토양 수분 센서 | 1 |
| 점퍼 와이어 | 다수 |
| 브레드보드 | 1 |
| 마이크로 SD 카드 (16GB 이상) | 1 |
| USB 케이블 (ESP32용) | 1 |
| 저항 (10kΩ) | 1 |

## 🔧 하드웨어 설정

1. 토양 수분 센서를 ESP32의 아날로그 핀(예: GPIO 36)에 연결
   - 센서의 VCC를 ESP32의 3.3V에 연결
   - 센서의 GND를 ESP32의 GND에 연결
   - 센서의 아날로그 출력을 10kΩ 저항을 통해 ESP32의 GPIO 36 (ADC)에 연결
   - 10kΩ 저항의 다른 쪽 끝을 GND에 연결 (풀다운 저항으로 사용)
2. ESP32를 USB 케이블을 통해 라즈베리 파이 5에 연결

## 회로도

```
     3.3V
      |
      |
    센서(VCC)
      |
      |
    센서(아날로그 출력)
      |
      |-----> GPIO 36 (ADC)
      |
     10kΩ
      |
     GND
```

이 회로 구성에서 10kΩ 저항은 풀다운 저항으로 작용합니다. 이는 다음과 같은 이유로 중요합니다:

1. 노이즈 감소: 센서가 연결되지 않았거나 오작동할 때 플로팅 상태를 방지합니다.
2. 전류 제한: 센서와 마이크로컨트롤러를 보호하는 데 도움이 됩니다.
3. 신호 안정화: 더 안정적이고 일관된 읽기를 제공합니다.

- ESP32와 토양 수분 센서:
  - GPIO 36 (ADC): ESP32의 아날로그 입력 핀에 센서의 아날로그 출력을 연결합니다.
  - 3.3V: ESP32의 3.3V 출력을 센서의 VCC에 연결합니다.
  - GND: ESP32의 GND를 센서의 GND에 연결합니다.

## 💻 소프트웨어 설정

### 라즈베리 파이 5 설정

1. 라즈베리 파이 OS (64비트) 설치
2. Node-RED 설치:
   ```
   bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
   ```
3. Node-RED 자동 시작 설정:
   ```
   sudo systemctl enable nodered.service
   ```

### ESP32 설정

1. Arduino IDE 설치 및 ESP32 보드 매니저 추가
2. 필요한 라이브러리 설치:
   - `MQTT` by Joel Gaehwiler
   - `ArduinoJson` by Benoit Blanchon
3. ESP32 보드용 Arduino 코드 작성 및 업로드

### AWS IoT Core 설정

1. AWS 계정 생성 (아직 없는 경우)
2. AWS IoT Core에서 새 "사물" 생성
3. 인증서 및 키 다운로드
4. 정책 생성 및 연결

## 🔍 ESP32에서 센서 데이터 읽기 및 AWS IoT로 전송

```cpp
#include <WiFiClientSecure.h>
#include <MQTTClient.h>
#include <ArduinoJson.h>
#include "WiFi.h"
#include "secrets.h"

const int soilMoisturePin = 36;  // GPIO 36 (ADC0)

WiFiClientSecure net = WiFiClientSecure();
MQTTClient client = MQTTClient(256);

void connectAWS()
{
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  Serial.println("Connecting to Wi-Fi");

  while (WiFi.status() != WL_CONNECTED){
    delay(500);
    Serial.print(".");
  }

  // Configure WiFiClientSecure to use the AWS IoT device credentials
  net.setCACert(AWS_CERT_CA);
  net.setCertificate(AWS_CERT_CRT);
  net.setPrivateKey(AWS_CERT_PRIVATE);

  // Connect to the MQTT broker on the AWS endpoint we defined earlier
  client.begin(AWS_IOT_ENDPOINT, 8883, net);

  // Create a message handler
  client.onMessage(messageHandler);

  Serial.print("Connecting to AWS IOT");

  while (!client.connect(THINGNAME)) {
    Serial.print(".");
    delay(100);
  }

  if(!client.connected()){
    Serial.println("AWS IoT Timeout!");
    return;
  }

  Serial.println("AWS IoT Connected!");
}

void publishMessage()
{
  int moistureValue = analogRead(soilMoisturePin);
  int moisturePercent = map(moistureValue, 4095, 0, 0, 100);
  
  StaticJsonDocument<200> doc;
  doc["moisture"] = moisturePercent;
  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer);

  client.publish("garden/moisture", jsonBuffer);
}

void setup() {
  Serial.begin(115200);
  connectAWS();
}

void loop() {
  publishMessage();
  client.loop();
  delay(1000);
}

void messageHandler(String &topic, String &payload) {
  Serial.println("incoming: " + topic + " - " + payload);
}
```

## 🐍 Node-RED 플로우

1. Node-RED 대시보드에 접속 (기본 주소: `http://라즈베리파이IP:1880`)
2. 다음과 같은 플로우를 생성:

```
[mqtt in] --> [json] --> [function] --> [dashboard]
```

- `mqtt in` 노드: AWS IoT Core의 MQTT 브로커에 연결
- `json` 노드: 수신된 JSON 메시지를 파싱
- `function` 노드: 데이터 처리 및 알림 로직 구현
- `dashboard` 노드: 데이터 시각화

function 노드 코드 예시:
```javascript
const moisture = msg.payload.moisture;
msg.payload = moisture;

if (moisture < 30) {
    node.warn("토양이 건조합니다. 물을 주세요!");
}

return msg;
```

## 🧮 주요 기능

1. **수분 함량 측정**: ESP32에서 센서 데이터 읽기
2. **데이터 전송**: ESP32에서 AWS IoT Core로 MQTT를 통해 데이터 전송
3. **데이터 처리 및 시각화**: Node-RED에서 데이터 수신, 처리, 대시보드 표시
4. **알림**: 임계값 기반 알림 (Node-RED에서 처리)

## 🚀 심화 학습

1. AWS Lambda를 사용한 서버리스 데이터 처리
2. Amazon DynamoDB를 활용한 장기 데이터 저장
3. AWS SNS를 이용한 모바일 푸시 알림 구현

## ⚠️ 주의사항

- 전기 연결 시 안전에 유의
- AWS 프리 티어 사용량 제한 확인
- ESP32 및 라즈베리 파이 5 발열 관리

## 🔗 시스템 구조

```mermaid
graph TD
    A[토양 수분 센서] -->|아날로그 신호| B[ESP32]
    B -->|MQTT| C[AWS IoT Core]
    C -->|MQTT| D[Node-RED]
    D -->|데이터 처리| E[Node-RED 대시보드]
    D -->|조건부 알림| F[사용자 알림]
```

이 구조는 센서 데이터 수집부터 시각화 및 알림까지의 전체 흐름을 보여줍니다.

* * *
# 공기청정기

```
3.3V
      |
      |---> 센서들(VCC)
      |
    센서들(데이터 핀)
      |
      |-----> 해당 GPIO 핀
      |
     10kΩ (각 센서당)
      |
     GND -----> 센서들(GND)
      |
      |-----> MOSFETs(Source)
      
    GPIO 25 -----> MOSFET1(Gate) --> 흡입 팬
    GPIO 26 -----> MOSFET2(Gate) --> 배출 팬
    GPIO 27 -----> MOSFET3(Gate) --> LED 조명
                     
    외부 전원(+) ------------------> 팬들(+), LED(+)
    외부 전원(-) ------------------> MOSFETs(Drain)

또는

릴레이 모듈로("제어 신호 어댑터" 또는 "전력 제어 어댑터") 차량용 공기청정기 제어하기