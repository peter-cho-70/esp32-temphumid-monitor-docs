# 개발 기록 (DEVLOG)

> 날짜별로 새 섹션을 계속 append한다(과거 항목은 지우거나 고치지 않음 — 현재 상태 요약은 STATUS.md 몫). 각 항목은 무엇을 했는지뿐 아니라 **수정/버그/이슈**를 구분해 적는다.

## 2026-08-19 — 클라이언트/서버 초기 구현

- **추가/변경**: 설계서(`client_server_probably.md`, `db_recommendation.md`) 검토 후 AM2320 센서 + MicroPython 클라이언트, FastAPI+SQLite 서버로 구현 방향 확정. 서버 API 4종(`POST/GET /api/readings`, `GET /api/devices`, `GET /dashboard`) 구현. ESP32 클라이언트(`boot.py`, `main.py`, `am2320.py`, `storage.py`) 작성 — 로컬 저장소는 원 설계서의 SQLite 대신 MicroPython 환경에 맞춰 JSON Lines 파일 큐로 구현.
- **버그 수정**: 최신 Starlette에서 `Jinja2Templates.TemplateResponse(name, {"request": request})`의 구식 호출 시그니처가 `TypeError: unhashable type: 'dict'`를 유발 → `TemplateResponse(request, name, context)` 신규 시그니처로 수정.
- **이슈/막힌 점**: 로컬 스모크 테스트 중 이전 테스트 세션에서 백그라운드로 띄운 uvicorn 프로세스가 포트를 점유한 채 남아 있어, 이후 요청이 수정 전 구버전 코드로 계속 라우팅되는 문제 발생 → `lsof`로 점유 프로세스를 찾아 종료 후 재확인해서 해결.

## 2026-08-19 — 문서화 및 공개 문서 사이트 발행

- **추가/변경**: 로컬 `docs/` 구조 정리(`STATUS.md`, `DEVLOG.md`, `spec/`, `guide/`) — 루트에 있던 설계서 2건을 `docs/spec/`으로 이동. ESP32 WROOM DevKit ↔ AM2320 배선 연결 관계를 보여주는 SVG 다이어그램 제작해 `client/README.md`와 공개 문서 사이트 가이드에 삽입. `esp32-temphumid-monitor-docs` 공개 저장소 생성, GitHub Pages 배포, 허브(`peter-cho-70.github.io`)에 카드 등록.
- **버그 수정**: 없음.
- **이슈/막힌 점**: 문서 뷰어(`doc/viewer.html`)가 마크다운 이미지 문법(`![alt](url)`)을 지원하지 않는 자체 제작 렌더러여서, 배선도 이미지를 넣기 위해 공용 템플릿(`~/.claude/templates/project-docs-site/doc/viewer.html`)에 이미지 블록/인라인 렌더링 지원을 추가 — 향후 다른 프로젝트 문서 사이트에서도 그대로 이미지 삽입 가능해짐.

## 2026-08-19 — 소스코드 저장소 푸시

- **추가/변경**: 로컬 프로젝트를 git 저장소로 초기화해 `peter-cho-70/clientserver`(비공개)에 최초 푸시. 공개 문서 사이트 README에 소스 저장소 위치를 텍스트로 명시(비공개 저장소라 하이퍼링크 대신 저장소명만 표기 — `stt-docs` 등 기존 프로젝트와 동일한 관행).
- **버그 수정**: 없음.
- **이슈/막힌 점**: 없음.
