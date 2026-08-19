# ESP32 온습도 모니터

> ESP32(MicroPython) + AM2320 센서로 10분마다 온습도를 측정해 **로컬에 먼저 저장**하고 Mac mini 서버로 전송,
> 서버가 꺼져 있던 구간도 자동으로 재동기화하는 홈 IoT 클라이언트-서버 시스템. 서버는 FastAPI + SQLite로
> 데이터를 쌓고, Chart.js 대시보드로 시각화한다.

소스 코드는 별도의 비공개 저장소(`peter-cho-70/clientserver`)에 있습니다 — 이 문서 사이트는 개발 과정과 현재 상태를 공유하기 위한 용도입니다. 실제 구현은 아래 문서를 참고.

---

## 📚 문서

전체 인덱스는 **[doc/index.html](doc/index.html)** 참고. 주요 문서:

- [개발 현황 (STATUS)](doc/STATUS.md) — 완료 / 진행 중 / 알려진 이슈
- [개발 기록 (DEVLOG)](doc/DEVLOG.md) — 날짜별 개발 타임라인
- [시스템 설계서](doc/spec/client_server_probably.md) — 전체 아키텍처, 로컬 큐/재동기화 로직, DB 스키마, API 설계
- [서버 DB 선택 가이드](doc/spec/db_recommendation.md) — SQLite를 택한 근거
- [클라이언트 구축 가이드](doc/guide/client-setup.md) — ESP32 배선도, MicroPython 플래시, 파일 업로드
- [서버 구축 가이드](doc/guide/server-setup.md) — FastAPI 서버 실행, launchd 자동 실행, API 명세

---

## 🧩 시스템 구성

```
[AM2320 센서] → [ESP32(MicroPython): 측정/로컬큐/전송] --(HTTP)--> [Mac mini: FastAPI + SQLite]
                                                                          ↓
                                                                   [대시보드(Chart.js)]
```

### 클라이언트 (ESP32 WROOM + AM2320, MicroPython)
- 10분마다 측정 → JSON Lines 로컬 큐에 **무조건 먼저 저장** → 서버 전송 시도
- 성공한 만큼만 큐에서 제거, 실패하면 다음 주기에 오래된 순서로 이어서 재시도
- 부팅 시 Wi-Fi 연결 + NTP로 UTC 시각 동기화, 이후 약 6시간마다 재동기화
- 설계서 원안은 로컬 저장소로 SQLite를 가정했지만, MicroPython에는 SQLite가 없어 JSON Lines 파일
  큐(FIFO, 용량 캡 포함)로 대체 — 동작 원리(선저장·재부팅 무손실·synced 성공분만 제거)는 동일

### 서버 (Mac mini, FastAPI + SQLite)
- `POST /api/readings` — 업로드, `UNIQUE(device_id, ts)`로 재전송 시 중복 저장 방지
- `GET /api/readings`, `GET /api/devices` — 대시보드용 조회, 최근 20분 미수신 시 오프라인 판정
- `GET /dashboard` — 디바이스 카드 + 온도/습도 이중 y축 라인 차트(24h/7d/30d 토글)

---

## 🚀 빠른 시작 (요약)

1. **서버 먼저 실행** (Mac mini): `cd server && ./run_server.sh` → `http://<mac-mini-ip>:8000/dashboard`
2. **클라이언트 설정**: `client/secrets.py.example`을 복사해 Wi-Fi/서버 정보 입력 후 ESP32에 플래시
3. ESP32 부팅 → 10분마다 측정·전송 → 대시보드 반영. 서버를 껐다 켜도 밀린 데이터가 자동으로 순차 업로드된다.

자세한 절차는 [클라이언트 구축 가이드](doc/guide/client-setup.md), [서버 구축 가이드](doc/guide/server-setup.md) 참고.

---

## ⚠️ 현재 한계

- 실제 ESP32 + AM2320 하드웨어 검증 전 — 지금까지는 로직을 스텁 모듈로 시뮬레이션 검증한 단계 ([STATUS](doc/STATUS.md) 참고)
- 대시보드는 Chart.js를 CDN에서 로드하므로 서버가 오프라인이면 차트가 렌더링되지 않음
- API 키 인증은 기본 비활성 (홈 네트워크 내부 사용 가정)
