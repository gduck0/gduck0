# 길덕영

신입 백엔드 개발자입니다. 문제가 다시 생기는 조건을 찾고, 수정한 뒤에는 응답과 DB에 남는 결과를 함께 확인합니다.

한국전력기술 현장실습에서는 같은 문서를 다시 처리했을 때 예전 OCR 결과가 새 결과를 덮어쓰는 오류를 재현하고 고쳤습니다.

## 대표 프로젝트

### [LabGear](https://github.com/gduck0/labgear-service) · 기자재 예약·대여

Spring Boot로 예약 API를 구현하고 같은 기자재의 예약 요청을 순서대로 처리했습니다. MySQL에서 같은 기간의 예약 두 건을 동시에 보낸 **30회 모두 한 건만 저장**됐습니다.

### [우산있나우](https://github.com/gduck0/umbrellaisnow) · 무인 우산 대여

Android 앱과 FastAPI 서버를 만들어 QR과 보관함 센서를 연결했습니다. [후속 서버 테스트](https://github.com/gduck0/umbrellaisnow/blob/main/server/tests/test_concurrency.py#L86-L107)에서 같은 반납 신호가 두 번 들어와도 **포인트는 한 번만 반환**됐습니다.

### [오늘 뭐 먹지?](https://github.com/gduck0/oneul-menu) · 식단 추천과 기록

팀 RAG 시제품 이후 조건에 따라 메뉴를 추천하고 섭취량을 기록하는 서비스를 혼자 다시 만들었습니다. 식단 버전을 비교해 **이전 화면에서 보낸 수정이 최신 식단을 덮어쓰지 않도록** 했습니다.

**기타 프로젝트:** [스마트홈 통합 제어 시스템](https://github.com/gduck0/smarthome) / [디멘시아](https://github.com/gduck0/dementia)

**이메일:** [deokyoung.dev@gmail.com](mailto:deokyoung.dev@gmail.com)
