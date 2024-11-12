<details>
<summary><h2>양식</h2><span style="color:gray;">(정보를 확인하려면 클릭하세요!)</span></summary>

</details>

***

<details>
<summary><h2>ESP32 GPIO</h2><span style="color:gray;">(정보를 확인하려면 클릭하세요!)</span></summary>

<img src="https://github.com/user-attachments/assets/6b048cf3-d35c-4c03-be6d-e9cccf5e6756" width="400px">

ESP32의 GPIO(일반 용도 입출력) 핀은 다양한 실용적인 응용 프로그램에서 입력이나 출력으로 사용할 수 있습니다. GPIO는 스위치의 상태나 센서 데이터를 읽기 위해 입력으로 구성할 수 있으며, LED 제어나 모터 구동을 위해 출력으로 구성할 수 있습니다.

디지털 출력: 핀은 LED, LCD 등의 장치를 구동할 수 있습니다. 이를 위해 pinMode(pin, OUTPUT) 함수를 사용하여 핀을 출력으로 설정하고, digitalWrite(pin, value) 함수를 사용하여 핀에 HIGH (3.3V) 또는 LOW (0V) 값을 설정합니다.

디지털 입력: 데이터를 읽기 위해 핀을 입력으로 구성할 수 있으며, 이때 pinMode(pin, INPUT) 함수를 사용하고, digitalRead(pin) 함수로 데이터를 읽습니다.

내장 풀업 저항: 입력 핀의 상태를 안정적으로 유지하기 위해 풀업 저항을 사용할 수 있습니다. pinMode(pin, INPUT_PULLUP) 함수로 설정 가능합니다.

주의사항으로는 GPIO 핀에 직접적으로 고전류 장치를 연결하면 핀이 손상될 수 있으므로, 항상 저항을 사용하고, GPIO34-39는 입력 전용 핀이며 소프트웨어로 풀업/풀다운 설정이 불가능하다는 점을 명심해야 합니다.
</details>

<details>
<summary><h2>ESPHome</h2><span style="color:gray;">(정보를 확인하려면 클릭하세요!)</span></summary>

# ESPHome 통합 구성 가이드

## 개요
ESPHome 통합기능을 사용하면 ESPHome 기기를 네이티브 ESPHome API를 통해 Home Assistant에 직접 연결할 수 있습니다. 이 문서는 ESPHome 기기를 Home Assistant에 설정하고 사용하는 방법을 안내합니다.

## 설정 방법

### 자동 검색 방식
1. Home Assistant가 자동으로 ESPHome 기기를 검색할 수 있습니다.
2. 기기가 발견되면 "Discovered"로 표시됩니다.
3. 즉시 설정을 진행할 수 있습니다.

### 수동 설정 방식
자동으로 검색되지 않을 경우, 다음 단계를 따라 수동으로 설정할 수 있습니다:

1. Home Assistant 인스턴스에 접속합니다.
2. Settings(설정) > Devices & Services(기기 및 서비스)로 이동합니다.
3. 우측 하단의 "Add Integration"(통합 추가) 버튼을 선택합니다.
4. 목록에서 "ESPHome"을 선택합니다.
5. 화면의 지시사항에 따라 설정을 완료합니다.

## Home Assistant 작업
- ESPHome 기기는 모든 Home Assistant 작업을 수행할 수 있습니다.
- 이 기능은 새로 구성된 기기에서 기본적으로 비활성화되어 있습니다.
- 각 기기별로 옵션 설정을 통해 활성화할 수 있습니다.

## 옵션 설정 방법
1. Home Assistant 인스턴스에 접속합니다.
2. Settings > Devices & Services로 이동합니다.
3. 여러 ESPHome 인스턴스가 구성된 경우 설정하려는 인스턴스를 선택합니다.
4. 통합을 선택한 후 "Configure"를 선택합니다.

## 엔티티 이름 지정 및 ID

### 권장 이름 지정 방식
- ESPHome configuration.yaml에서 friendly_name을 설정하는 것을 권장합니다.
- 엔티티 이름은 친숙한 이름과 구성요소 이름의 조합입니다.
- 엔티티 ID는 기기 이름이 앞에 추가된 엔티티 이름에서 파생됩니다.

예시 구성:
```yaml
esphome:
   name: "livingroomdesk"
   friendly_name: "Living room desk"

sensor:
   name: "Temperature"
```
결과:
- 엔티티 이름: "Living room desk Temperature"
- 엔티티 ID: "sensor.livingroomdesk_temperature"

### 레거시 이름 지정 방식
friendly_name이 설정되지 않은 경우 적용되는 방식입니다:
- 엔티티 이름은 구성요소 이름입니다.
- 기기 이름은 엔티티 이름에 추가되지 않습니다.
- 엔티티 ID는 엔티티 이름에서만 파생됩니다.

예시 구성:
```yaml
esphome:
   name: "livingroomdesk"

sensor:
   name: "Temperature"
```
결과:
- 엔티티 이름: "Temperature"
- 엔티티 ID: "sensor.temperature"

## 기술 정보
- Home Assistant 0.85 버전부터 도입되었습니다.
- 활성 설치의 24.5%에서 사용되고 있습니다.
- IoT 클래스: Local Push
- 품질 등급: Platinum
- 로컬 네트워크를 통해 Home Assistant와 작동합니다.

## 참고 사항
- 문제가 발생할 경우 GitHub에서 이슈를 확인하거나 보고할 수 있습니다.
- 자세한 기술 문서는 ESPHome 공식 문서를 참조하십시오.

</details>

***

<details>
<summary><h2>MQTT</h2><span style="color:gray;">(정보를 확인하려면 클릭하세요!)</span></summary>

# MQTT 통합 구성 가이드

## 개요
MQTT(Message Queuing Telemetry Transport)는 TCP/IP 기반의 경량 메시징 프로토콜로, IoT 기기들 간의 통신에 널리 사용됩니다. Home Assistant와의 통합을 통해 다양한 IoT 기기들을 효과적으로 제어할 수 있습니다.

## 기본 설정

### 브로커 설정 방법
1. **자동 설정 (권장)**
   - Mosquitto Broker 애드온 설치
   - MQTT 통합 구성 시 자동으로 안전한 사용자명과 비밀번호 생성
   - 추가 로그인은 Mosquitto 애드온 설정에서 구성 가능

2. **수동 설정**
   - Settings > Devices & Services 이동
   - Add Integration 버튼 클릭
   - MQTT 선택
   - 화면의 지시에 따라 설정 완료

### 브로커 고급 설정
고급 설정에 접근하려면:
1. Settings > Devices & Services로 이동
2. MQTT 통합 선택
3. Configure 선택 후 Re-configure MQTT 선택
4. Advanced options 활성화

주요 고급 설정 옵션:
- 커스텀 클라이언트 ID 설정
- 클라이언트 인증서 설정
- 브로커 인증서 검증
- MQTT 프로토콜 버전 선택 (3.1.1 또는 5)
- WebSocket 전송 설정

## MQTT Discovery (자동 검색)

### 개요
- 기본적으로 활성화되어 있음
- 최소한의 설정으로 MQTT 기기 사용 가능
- 검색 토픽 형식: `<discovery_prefix>/<component>/[<node_id>/]<object_id>/config`

### Discovery 메시지 구성
```json
{
  "dev": {
    "ids": "고유ID",
    "name": "기기이름",
    "mf": "제조사",
    "mdl": "모델명",
    "sw": "소프트웨어버전"
  },
  "o": {
    "name": "애플리케이션이름",
    "sw": "소프트웨어버전",
    "url": "지원URL"
  },
  "state_topic": "상태토픽",
  "command_topic": "명령토픽",
  "unique_id": "엔티티고유ID"
}
```

## 수동 YAML 구성
YAML에서 두 가지 스타일로 구성 가능:

1. **항목별 나열 방식**
```yaml
mqtt:
  - binary_sensor:
      name: "센서1"
      state_topic: "home/sensor1"
  - switch:
      name: "스위치1"
      command_topic: "home/switch1"
```

2. **도메인별 그룹화 방식**
```yaml
mqtt:
  binary_sensor:
    - name: "센서1"
      state_topic: "home/sensor1"
    - name: "센서2"
      state_topic: "home/sensor2"
```

## 자주 사용되는 예제

### 1. 모션 센서 설정
```json
{
   "name": null,
   "device_class": "motion",
   "state_topic": "homeassistant/binary_sensor/garden/state",
   "unique_id": "motion01ad",
   "device": {
      "identifiers": ["01ad"],
      "name": "정원"
   }
}
```

### 2. 온습도 센서 설정
```json
{
   "device_class": "temperature",
   "state_topic": "homeassistant/sensor/bedroom/state",
   "unit_of_measurement": "°C",
   "value_template": "{{ value_json.temperature}}",
   "unique_id": "temp01ae",
   "device": {
      "identifiers": ["bedroom01ae"],
      "name": "침실"
   }
}
```

## 자동화 예제
```yaml
automation:
  alias: "도착 시 메시지 전송"
  triggers:
    - trigger: state
      entity_id: device_tracker.me
      to: "home"
  actions:
    - action: mqtt.publish
      data:
        topic: "home/notification"
        payload: "집에 도착했습니다"
        retain: true
```

## 문제 해결

### 로깅 설정
```yaml
logger:
  default: warning
  logs:
    homeassistant.components.mqtt: debug
```

### 주의사항
1. 브로커 재설치 시 반드시 추가 로그인 정보 백업
2. 자동 검색 사용 시 고유 ID 설정 권장
3. 상태 토픽에는 가능한 retain 플래그 사용
4. 보안을 위해 항상 사용자 인증 설정

## 지원되는 서드파티 도구
- ESPHome
- Zigbee2MQTT
- Tasmota
- OpenMQTTGateway
- 기타 다수의 통합 도구 지원

</details>

***

<details>
<summary><h2>Home Assistant Configuration.yaml</h2><span style="color:gray;">(정보를 확인하려면 클릭하세요!)</span></summary>

# Home Assistant Configuration.yaml 설정 가이드

## 개요
Configuration.yaml은 Home Assistant의 핵심 설정 파일입니다. 대부분의 설정은 UI를 통해 가능하지만, 일부 통합 기능은 이 파일을 직접 편집해야 합니다.

## 파일 접근 및 편집 방법

### 설치 방식별 파일 접근 방법

1. **Home Assistant Operating System 사용자**
   - File editor 애드온 설치 (초보자 추천)
   - Studio Code Server 애드온 설치 (고급 기능 필요 시)
   - Samba 애드온 설치 (로컬 편집기 사용 시)

2. **Home Assistant Supervised 사용자**
   - File editor 애드온
   - Studio Code Server 애드온
   - Samba 애드온

3. **Home Assistant Container/Core 사용자**
   - 직접 파일시스템 접근

### 설정 디렉토리 위치

설치 방식별 기본 위치:
- Operating System: `/config` 폴더
- Container: 마운트된 config 폴더
- Core: `~/.homeassistant` (기본값)

설정 디렉토리 확인 방법:
1. Settings > System > Repairs 이동
2. 우측 상단 메뉴(점 3개) > System information 선택
3. Configuration directory 항목 확인

## 설정 파일 검증

### 설정 유효성 검사 방법
- 설정 변경 후 자동으로 검사됨
- Home Assistant 재시작 시 자동 검사
- 수동 검사 가능 (설치 유형별 방법 상이)

### 설치 유형별 검사 방법
1. Operating System: 시스템 패널에서 검사
2. Supervised: 관리자 패널에서 검사
3. Container: Docker 명령어로 검사
4. Core: 커맨드라인에서 검사

## 설정 적용하기

### 설정 리로드
1. Settings 메뉴로 이동
2. 우측 상단 메뉴(점 3개) 선택
3. Restart Home Assistant > Quick reload 선택

### 전체 재시작
설정이 적용되지 않을 경우:
1. Settings 메뉴로 이동
2. Restart Home Assistant 선택
   - 주의: 자동화와 스크립트가 중단됨

## 문제 해결 팁

### 일반적인 문제 해결 방법
1. 구문 오류 확인
2. 들여쓰기 확인 (YAML은 들여쓰기에 민감)
3. 로그 확인
4. 백업 유지

### YAML 작성 시 주의사항
```yaml
# 올바른 예시
light:
  - platform: mqtt
    name: "거실등"
    state_topic: "home/light/status"

# 잘못된 예시
light:
- platform: mqtt
  name: "거실등"
    state_topic: "home/light/status"  # 들여쓰기 불일치
```

## 고급 설정 옵션

### 설정 파일 분할
큰 설정 파일을 관리하기 쉽게 분할할 수 있습니다:
```yaml
# configuration.yaml
homeassistant:
  packages: !include_dir_named packages

# 분할된 설정 파일들은 packages/ 디렉토리에 저장
```

### 비밀 정보 관리
민감한 정보는 별도의 secrets.yaml 파일에 저장:
```yaml
# secrets.yaml
mqtt_password: "your_secret_password"

# configuration.yaml
mqtt:
  password: !secret mqtt_password
```

## 유용한 팁
1. 변경 전 항상 백업
2. 작은 단위로 변경 후 테스트
3. 주석 활용하여 설정 문서화
4. 정기적으로 설정 검증
5. 중요 변경 시 전체 재시작 권장

## 관련 주제
- YAML 문법
- 백업 생성 및 복원
- 개발자 도구를 통한 YAML 설정 리로드
- 파일 접근 설정
- 보안 설정

</details>