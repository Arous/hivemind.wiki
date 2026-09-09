# 공식 reset과 공개 재게시로 Git 이력 삭제

상태: superseded by ADR-0006-Hindsight-Only · 2026-09-09 · Q17

ai-memory의 HTTP 페이지 삭제만으로 Git 이력을 제거할 수 없어, 전용 인스턴스의 공식 reset과 공개 API 재게시를 삭제 유지보수 경로로 채택했다. 모든 프로젝트의 Git 커밋 이력 초기화와 일시 검색 중단을 수용하며 남길 현재 기억과 명시적 결정 이력은 초기화 전 검증한 manifest로 보존한다. 임의 런타임 DB/파일 편집은 금지하며 지금 실행하는 승인이 아니다. Hindsight 파생물·history·백업은 별도 삭제 계약이 필요하다. [절차](https://github.com/Arous/hivemind/wiki/Engine-and-Deletion-Decisions).
