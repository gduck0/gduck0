# 길덕영 | 신입 백엔드 개발자

**Java · Spring Boot · MySQL / Python · FastAPI**

겹치는 예약 요청과 늦게 도착한 문서 처리 결과를 다루며, API 응답뿐 아니라 DB에 남는 데이터까지 확인합니다.

[포트폴리오](https://app.notion.com/p/90ee14d1855a4fccb0bc3c278c89fe20) · [이메일](mailto:deokyoung.dev@gmail.com)

## 주요 개발 경험

### [LabGear](https://github.com/gduck0/labgear-service) · 같은 기자재의 중복 예약 방지

개인 프로젝트 · Java, Spring Boot, JPA, MySQL

첫 예약에는 잠글 예약 행이 없어 두 요청이 공유하는 기자재 행을 잠갔습니다. 기간 중복 검사와 저장을 한 트랜잭션에서 처리했습니다.

**MySQL에서 예약 요청 2건을 동시에 보내는 시험을 30회 반복해 매회 HTTP 201·409 각 1건, DB 예약 1건을 확인했습니다.**

[동시성 설계](https://github.com/gduck0/labgear-service/blob/main/docs/concurrency-scenarios.md) · [실제 테스트 코드](https://github.com/gduck0/labgear-service/blob/main/src/test/java/com/gduck0/labgear/ReservationConcurrentApiIntegrationTest.java) · [변경 PR](https://github.com/gduck0/labgear-service/pull/8)

### 한국전력기술 현장실습 · OCR 문서 처리 개선

2026.09 – 2026.12

문서를 다시 처리했는데 예전 OCR 결과가 뒤늦게 새 결과를 덮는 문제를 재현했습니다. 현재 실행의 결과만 확정하도록 수정하고, 같은 항목의 다른 표기는 기존 DB 필드에 연결했습니다. 담당자가 같은 문서를 반복해서 선택하지 않도록 검토 화면도 개선했습니다.

[문서 처리 복구·필드 표준화·검토 화면](docs/internship-document-processing.md)

## 팀 프로젝트와 개인 후속 개선

- **[우산있나우?](https://github.com/gduck0/umbrellaisnow)** · 3인 팀에서 Kotlin 앱, FastAPI 서버와 보관함 연동 API 담당. 이후 [중복 QR·반납 신호 처리 테스트](https://github.com/gduck0/umbrellaisnow/blob/main/server/tests/test_concurrency.py)를 개인적으로 개선해 포인트가 한 번만 반환되는지 확인했습니다.
- **[오늘 뭐 먹지?](https://github.com/gduck0/oneul-menu)** · 4인 팀 RAG 시제품의 검색·서버를 담당했습니다. 이후 개인 재구현에서는 서비스 방향과 개선점을 결정하고 AI를 활용해 규칙 기반 추천을 구현·검증했습니다(코드와 테스트 대부분은 AI 작성). [추천 설계](https://github.com/gduck0/oneul-menu/blob/main/docs/planner.md) · [식단 변경 테스트](https://github.com/gduck0/oneul-menu/blob/main/backend/tests/test_planner_api.py).
- **[스마트홈](https://github.com/gduck0/smarthome)** · 4인 팀, Raspberry Pi의 메인 제어·재난 감시와 POSIX 메시지 큐 연동.
- **[디멘시아](https://github.com/gduck0/dementia)** · 3인 팀, Unity VR의 공간·시각 효과와 체험 연출. 서버 연동이 불안정한 상황에서 일부 효과를 로컬 실행으로 전환했습니다.
