# 온습도 모니터링 시스템 설계서 (Client-Server)

## 1. 개요

10분 주기로 온도/습도를 측정해 클라이언트에 로컬 저장 + 서버 전송을 동시에 수행하고,
서버가 꺼져 있던 구간의 데이터도 나중에 자동으로 재동기화하는 시스템.
서버는 수신 데이터를 DB에 쌓고, 웹 대시보드로 시각화한다.

```
[센서] → [클라이언트: 측정/로컬DB/전송큐] --(HTTP)--> [서버: 수신API/DB]
                                                            ↓
                                                     [대시보드(웹)]
```

## 2. 클라이언트 (측정 노드)

### 2.1 하드웨어
- Raspberry Pi (또는 ESP32) + DHT22 / SHT31 온습도 센서
- ESP32의 경우 MicroPython, Raspberry Pi의 경우 Python 3 권장

### 2.2 동작 흐름
1. 10분마다 타이머 트리거 (cron 또는 `schedule` 라이브러리 / ESP32는 `deepsleep` + RTC 타이머)
2. 센서에서 온도/습도 측정
3. **로컬 SQLite DB에 무조건 먼저 저장** (서버 상태와 무관하게 기록 보존)
4. 서버로 전송 시도 (HTTP POST)
   - 성공 → 로컬 레코드에 `synced = 1` 표시
   - 실패(타임아웃/연결거부) → `synced = 0`으로 두고 다음 주기로 넘어감
5. 매 주기 시작 시, 또는 별도 백그라운드 루프에서 **미동기화(`synced = 0`) 레코드를 재전송**
   - 서버가 다시 살아나면 밀린 데이터가 시간순으로 순차 업로드됨
   - 재시도는 지수 백오프(예: 1분→2분→4분... 최대 10분) 권장

### 2.3 로컬 DB 스키마 (SQLite, 파일: `client_local.db`)
```sql
CREATE TABLE readings (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    device_id TEXT NOT NULL,
    ts DATETIME NOT NULL,        -- 측정 시각 (UTC)
    temperature REAL NOT NULL,
    humidity REAL NOT NULL,
    synced INTEGER DEFAULT 0     -- 0: 미전송, 1: 전송완료
);
CREATE INDEX idx_synced ON readings(synced);
```

### 2.4 핵심 로직 의사코드
```python
def measure_and_store():
    t, h = read_sensor()
    ts = utcnow()
    row_id = local_db.insert(device_id, ts, t, h, synced=0)
    try:
        resp = requests.post(SERVER_URL, json={
            "device_id": device_id, "ts": ts, "temperature": t, "humidity": h
        }, timeout=5)
        if resp.status_code == 200:
            local_db.mark_synced(row_id)
    except requests.exceptions.RequestException:
        pass  # 다음 재시도 루프에서 처리

def resync_pending():
    pending = local_db.get_unsynced(limit=100)  # 오래된 순
    for row in pending:
        try:
            resp = requests.post(SERVER_URL, json=row.to_dict(), timeout=5)
            if resp.status_code == 200:
                local_db.mark_synced(row.id)
            else:
                break
        except requests.exceptions.RequestException:
            break  # 서버 아직 안 살아있음, 다음 주기에 재시도

# 스케줄러
schedule.every(10).minutes.do(measure_and_store)
schedule.every(5).minutes.do(resync_pending)
```

### 2.5 장애 대응 요약
| 상황 | 동작 |
|---|---|
| 서버 다운 중 측정 | 로컬 DB에만 저장, `synced=0` |
| 서버 복구 | `resync_pending()`이 밀린 데이터 순차 업로드 |
| 클라이언트 재부팅 | SQLite 파일 그대로 유지되므로 데이터 유실 없음 |
| 네트워크 일시 단절 | timeout 후 다음 주기에 자동 재시도 |

## 3. 서버

### 3.1 스택 제안
- FastAPI (Python) — 경량, 비동기, 자동 API 문서(`/docs`) 제공
- DB: SQLite(소규모) 또는 PostgreSQL(장기/다중 클라이언트)
- 대시보드: 서버가 렌더링하는 웹 페이지 + Chart.js (or 별도 프론트 없이 FastAPI 템플릿)

### 3.2 서버 DB 스키마
```sql
CREATE TABLE readings (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    device_id TEXT NOT NULL,
    ts DATETIME NOT NULL,
    temperature REAL NOT NULL,
    humidity REAL NOT NULL,
    received_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(device_id, ts)   -- 재전송 시 중복 삽입 방지
);
```
> `UNIQUE(device_id, ts)`로 클라이언트가 같은 데이터를 재전송해도 중복 저장되지 않음 (upsert 처리).

### 3.3 API 설계
| Method | Path | 설명 |
|---|---|---|
| POST | `/api/readings` | 클라이언트가 측정값 업로드 (device_id, ts, temperature, humidity) |
| GET | `/api/readings?device_id=&from=&to=` | 조건별 데이터 조회 (대시보드용) |
| GET | `/api/devices` | 등록된 클라이언트 목록 및 최신 상태 |
| GET | `/dashboard` | 대시보드 HTML 페이지 |

업로드 예시:
```json
POST /api/readings
{
  "device_id": "room1-esp32",
  "ts": "2026-08-19T05:10:00Z",
  "temperature": 24.3,
  "humidity": 51.2
}
```

### 3.4 서버 핵심 로직 의사코드
```python
@app.post("/api/readings")
def receive_reading(r: ReadingIn):
    db.upsert_reading(r.device_id, r.ts, r.temperature, r.humidity)
    return {"status": "ok"}

@app.get("/api/readings")
def get_readings(device_id: str, from_: datetime, to: datetime):
    return db.query_range(device_id, from_, to)
```

## 4. 대시보드

- 라인 차트: 시간대별 온도/습도 추이 (Chart.js, 최근 24시간 / 7일 / 30일 토글)
- 현재값 카드: 디바이스별 최신 온습도, 마지막 수신 시각
- 디바이스 상태: 최근 20분 이상 수신 없으면 "오프라인" 표시
- 데이터 갭 표시: 서버 다운 구간에 데이터가 몰려서 들어오면 그래프 상에서 자연스럽게 이어짐 (측정 시각 `ts` 기준으로 정렬하기 때문)

## 5. 배포/운영 참고

- 클라이언트: systemd 서비스 등록(Raspberry Pi) 또는 ESP32 자체 펌웨어로 상시 구동
- 서버: 클라우드 VM 또는 홈서버(로컬 네트워크)에 FastAPI + uvicorn, 필요시 nginx 리버스 프록시
- 클라이언트-서버 간 통신은 사내망/홈네트워크 내부라면 HTTP로 충분, 외부 노출 시 HTTPS + 간단한 API 키 인증 권장

## 6. 확장 아이디어
- 임계치 초과 시 알림 (예: 습도 70% 이상 → Slack/이메일 알림)
- 다중 클라이언트 지원 시 `device_id` 기준 대시보드 필터링
- MQTT로 전환 시 실시간성 개선 가능 (현재 설계는 HTTP polling 기반의 단순 구조)
