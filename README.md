# 길덕영 | 신입 백엔드 개발자

**Java · Spring Boot · MySQL**  
요청이 겹치거나 작업 순서가 바뀌어도, 응답과 DB에 남는 결과가 맞는지 확인합니다.

[Notion 포트폴리오](https://app.notion.com/p/90ee14d1855a4fccb0bc3c278c89fe20) · [이메일](mailto:deokyoung.dev@gmail.com)

## 주요 개발 경험

### [LabGear](https://github.com/gduck0/labgear-service) · 같은 기자재의 겹치는 예약 방지

기자재 행을 잠근 뒤 기간 중복 검사와 저장을 한 트랜잭션에서 처리했습니다. **예약 요청 2건을 동시에 보낸 MySQL 테스트를 30회 반복**했고, 매회 성공 1건·충돌 1건, DB에는 예약 1건만 남았습니다.

[동시성 설계와 테스트](https://github.com/gduck0/labgear-service/blob/main/docs/concurrency-scenarios.md) · [변경 PR](https://github.com/gduck0/labgear-service/pull/8)

### 한국전력기술 현장실습 · 재처리 뒤 예전 OCR 결과가 보이는 문제

문서를 다시 처리했는데도 예전 결과가 보이는 상황을 재현했습니다. 먼저 시작한 OCR 작업이 늦게 끝나 새 결과를 덮는 문제였습니다. 이전 작업에서 뒤늦게 들어온 결과는 반영하지 않도록 수정했습니다.

[현장실습 상세: 문서 처리 복구·필드 표준화·성적서 검토](https://github.com/gduck0/gduck0/blob/main/docs/internship-document-processing.md)

## 다른 프로젝트

- **[우산있나우?](https://github.com/gduck0/umbrellaisnow)** · Kotlin 앱과 FastAPI 서버를 개발하고 QR과 보관함 센서를 연동했습니다. [후속 서버 테스트](https://github.com/gduck0/umbrellaisnow/blob/main/server/tests/test_concurrency.py#L86-L107)에서 반납 신호를 두 번 처리해도 포인트 반환은 한 번이었습니다.
- **[오늘 뭐 먹지?](https://github.com/gduck0/oneul-menu)** · 2025년 팀 RAG 시제품과 별개로, 2026년에는 조건 기반 추천과 섭취 기록을 개인 프로젝트로 다시 만들었습니다. 식단 버전을 비교해 이전 화면의 수정이 최신 식단을 덮지 않게 했습니다. [재전송·버전 충돌 테스트](https://github.com/gduck0/oneul-menu/blob/main/backend/tests/test_planner_api.py#L215-L223)
- **[스마트홈](https://github.com/gduck0/smarthome)** · 라즈베리파이에서 화재·지진 감지와 장치 제어를 메시지 큐로 연결했습니다.
- **[디멘시아](https://github.com/gduck0/dementia)** · Unity VR의 체험 연출을 구현했습니다. 서버 연결이 불안정해 최종 시제품의 일부 효과는 로컬 실행으로 전환했습니다.
