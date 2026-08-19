# 클라이언트 구축 가이드 (ESP32 WROOM, MicroPython)

AM2320 온습도 센서를 10분마다 읽어 로컬 큐(JSON Lines 파일)에 먼저 저장하고,
Mac mini 서버로 전송한다. 서버가 꺼져 있던 구간은 다음 주기에 자동으로 재전송된다.

소스는 `client/` 폴더 (`boot.py`, `main.py`, `am2320.py`, `storage.py`, `secrets.py.example`).

## 배선 (I2C)

| AM2320 핀 | ESP32 |
|---|---|
| VDD | 3.3V |
| GND | GND |
| SDA | GPIO21 (기본값, `secrets.py`에서 변경 가능) |
| SCL | GPIO22 (기본값, `secrets.py`에서 변경 가능) |

AM2320은 보드에 풀업 저항이 없는 모듈이 많다 — SDA/SCL에 4.7kΩ 풀업이 없다면 통신이 불안정할 수 있다.

![ESP32 WROOM DevKit ↔ AM2320 배선도](guide/img/esp32-am2320-wiring.svg)

## 1. MicroPython 펌웨어 플래시

1. https://micropython.org/download/ESP32_GENERIC/ 에서 최신 `.bin` 다운로드
2. ```
   pip install esptool
   esptool.py --chip esp32 --port /dev/tty.usbserial-XXXX erase_flash
   esptool.py --chip esp32 --port /dev/tty.usbserial-XXXX write_flash -z 0x1000 ESP32_GENERIC-*.bin
   ```
   포트 이름은 `ls /dev/tty.*`로 확인.

## 2. 파일 업로드

`mpremote`(권장) 또는 Thonny로 `client/` 폴더의 파일들을 ESP32 루트에 업로드한다.

```
pip install mpremote

# secrets.py.example을 복사해서 실제 값 채우기
cp secrets.py.example secrets.py
# WIFI_SSID / WIFI_PASSWORD / SERVER_URL / DEVICE_ID 를 편집

# urequests 모듈 설치 (표준 이미지에 없는 경우)
mpremote connect /dev/tty.usbserial-XXXX mip install urequests

# 코드 업로드
mpremote connect /dev/tty.usbserial-XXXX cp boot.py :boot.py
mpremote connect /dev/tty.usbserial-XXXX cp main.py :main.py
mpremote connect /dev/tty.usbserial-XXXX cp am2320.py :am2320.py
mpremote connect /dev/tty.usbserial-XXXX cp storage.py :storage.py
mpremote connect /dev/tty.usbserial-XXXX cp secrets.py :secrets.py

# 리셋 후 동작 로그 확인
mpremote connect /dev/tty.usbserial-XXXX reset
mpremote connect /dev/tty.usbserial-XXXX
```

`secrets.py`는 Wi-Fi 비밀번호를 담고 있으므로 git에 커밋하지 않는다.

## 동작 방식

- `boot.py`: Wi-Fi 연결 + NTP로 UTC 시각 동기화 (부팅 시 1회)
- `main.py`: 10분마다
  1. AM2320에서 온습도 측정 → `queue.jsonl`에 **무조건 먼저 추가**
  2. 큐에 쌓인 항목을 오래된 순서로 서버에 전송 시도
  3. 성공한 만큼 큐에서 제거 (실패하면 그 지점에서 멈추고 다음 주기에 이어서 재시도)
  4. 약 6시간마다 NTP 재동기화로 RTC 드리프트 보정

설계서(`spec/client_server_probably.md`)의 "SQLite + synced 플래그" 개념을, SQLite가 없는
MicroPython 환경에 맞게 **JSON Lines 파일 큐(FIFO)** 로 구현했다. 서버가 오래 꺼져 있어도
최근 1000건(10분 주기 기준 약 6.9일치)까지는 보존되고, 그 이상 쌓이면 가장 오래된 것부터 버려서
플래시 용량을 보호한다 (`storage.py`의 `MAX_QUEUE_LINES`로 조정 가능).

## 장애 대응

| 상황 | 동작 |
|---|---|
| 서버 다운 중 측정 | `queue.jsonl`에만 저장 |
| 서버 복구 | 다음 주기에 밀린 데이터가 오래된 순서로 순차 업로드 |
| ESP32 재부팅/정전 | 플래시에 남은 `queue.jsonl` 그대로 유지, 데이터 유실 없음 |
| Wi-Fi 일시 단절 | 해당 주기는 큐에만 쌓고, 다음 주기에 재연결 후 재전송 |
| 센서 읽기 실패(CRC 오류 등) | 해당 주기는 건너뛰고 다음 주기에 재시도 (예외로 루프가 죽지 않음) |

## 참고

- 항상 켜져 있는(always-on) 방식으로 구현했다 (`time.sleep(600)` 루프). 배터리 구동으로 바꾸려면
  `machine.deepsleep()` + RTC 타이머 방식으로 변경이 필요하며, 이 경우 깊은 절전마다 재부팅되므로
  큐 파일 기반 상태 유지는 그대로 유효하지만 Wi-Fi/NTP 재연결 비용이 매 주기 발생한다.
- 서버가 `TEMPSERVER_API_KEY`를 요구하도록 설정했다면 `secrets.py`의 `API_KEY`를 동일한 값으로 채운다.
