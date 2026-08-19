# 개발 현황 (STATUS)

> 기준일: 2026-08-19 — 이 문서는 append하지 않고 매번 "현재 기준"으로 덮어써서 갱신한다. 히스토리는 DEVLOG.md에 남긴다.

## ✅ 완료

- 설계서 검토 완료 (`spec/client_server_probably.md`, `spec/db_recommendation.md`)
- 서버(FastAPI + SQLite) 구현 — `POST/GET /api/readings`, `GET /api/devices`, `GET /dashboard` 4개 엔드포인트를 실제 uvicorn 프로세스로 띄워 curl 스모크 테스트 통과 (중복 전송 방지 `UNIQUE(device_id, ts)` 동작 확인 포함)
- 대시보드 구현 — Chart.js 기반, 디바이스 카드(온라인/오프라인 판정), 온도/습도 이중 y축, 24h/7d/30d 토글, 다크 테마
- ESP32 클라이언트(MicroPython) 코드 작성 — `boot.py`(Wi-Fi + NTP), `main.py`(측정 루프), `am2320.py`(I2C 드라이버), `storage.py`(로컬 큐)
- 클라이언트 핵심 로직 단위 테스트 통과 — AM2320 CRC16/파싱(정상·음수온도·CRC오류), 로컬 큐 append/trim/remove, 재전송 성공/실패/부분성공 시나리오 (하드웨어 없이 스텁 모듈로 검증)
- ESP32 ↔ AM2320 배선도(SVG) 작성 및 `client/README.md`에 삽입
- 로컬 문서 구조 정리(`docs/STATUS.md`, `docs/DEVLOG.md`, `docs/spec/`, `docs/guide/`) 및 공개 문서 사이트 발행
- 소스코드를 `peter-cho-70/clientserver`(비공개 저장소)에 최초 푸시

## 🚧 진행 중

- 실제 ESP32 + AM2320 하드웨어로 배선·플래시 후 현장 동작 확인 (현재까지는 로직 시뮬레이션 검증만 완료, 실기 미검증)
- Mac mini에 launchd 등록해 상시 구동 상태로 전환

## 🐞 알려진 이슈

- 대시보드는 Chart.js를 CDN(jsdelivr)에서 로드 — Mac mini가 오프라인이면 차트가 렌더링되지 않음
- API 키 인증(`TEMPSERVER_API_KEY`)은 기본 비활성 — 홈 네트워크 밖으로 노출할 경우 반드시 설정 필요
- ESP32 로컬 큐는 설계서 원안(SQLite)과 달리 JSON Lines 파일 기반 — MicroPython에 SQLite가 없어서 채택한 대체 구현(동작 원리는 동일, `client/README.md` 참고)

## 🗺️ 다음 우선순위

- 실제 하드웨어로 엔드투엔드 테스트 (배선 → 부팅 → 측정 → 서버 수신 → 대시보드 표시)
- 여러 대의 ESP32 클라이언트로 다중 디바이스 시나리오 검증
- (확장 아이디어) 습도 임계치 알림, MQTT 전환 검토 — 설계서 6장 참고
