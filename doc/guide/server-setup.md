# 서버 구축 가이드 (Mac mini)

FastAPI + SQLite로 만든 온습도 수신 API + 대시보드. 소스는 `server/` 폴더.

## 실행

```
cd server
./run_server.sh
```

첫 실행 시 `venv/`를 만들고 `requirements.txt`를 설치한 뒤 `http://0.0.0.0:8000`에서 uvicorn을 띄운다.
DB 파일(`server.db`)은 서버 시작 시점에 자동 생성된다(`schema.sql` 적용).

같은 네트워크의 다른 기기(ESP32 포함)에서 접속하려면 Mac mini의 로컬 IP를 사용한다:

```
ipconfig getifaddr en0   # 유선은 en1 등일 수 있음
```

- 대시보드: `http://<mac-mini-ip>:8000/dashboard`
- API 문서: `http://<mac-mini-ip>:8000/docs`

## 부팅 시 자동 실행 (launchd)

`com.local.tempserver.plist.example`을 참고해서 `~/Library/LaunchAgents/`에 등록하면
Mac mini가 재시작해도 서버가 자동으로 떠 있다.

## API

| Method | Path | 설명 |
|---|---|---|
| POST | `/api/readings` | 측정값 업로드. `device_id`, `ts`(ISO8601), `temperature`, `humidity` |
| GET | `/api/readings?device_id=&from=&to=` | 기간 조회 (대시보드용) |
| GET | `/api/devices` | 디바이스별 최신값 + 온라인/오프라인 상태 |
| GET | `/dashboard` | 대시보드 HTML |

`device_id` + `ts` 조합은 UNIQUE 제약이라, 클라이언트가 같은 레코드를 재전송해도 중복 저장되지 않는다
(`INSERT OR IGNORE`, 이미 있으면 `{"inserted": false}` 응답).

## API 키 인증 (선택)

기본은 인증 없음(홈 네트워크 내부 사용 가정). 외부에 노출하거나 인증을 켜고 싶으면:

```
export TEMPSERVER_API_KEY="원하는-랜덤-문자열"
./run_server.sh
```

이 값을 설정하면 `POST /api/readings` 요청에 `X-API-Key` 헤더가 일치해야 한다.
클라이언트(`client/secrets.py`)의 `API_KEY`도 같은 값으로 맞춰야 한다.

## 환경변수

| 변수 | 기본값 | 설명 |
|---|---|---|
| `TEMPSERVER_DB_PATH` | `server/server.db` | SQLite 파일 경로 |
| `TEMPSERVER_API_KEY` | (없음) | 설정하면 업로드 API에 인증 요구 |
| `TEMPSERVER_OFFLINE_MINUTES` | `20` | 이 시간 이상 수신 없으면 오프라인 표시 |

## 참고

- 대시보드는 Chart.js를 CDN(jsdelivr)에서 불러온다 — Mac mini가 인터넷에 연결돼 있어야 차트가 렌더링된다.
- 백업: `sqlite3 server.db ".backup backup.db"` (서비스 중단 없이 가능)
