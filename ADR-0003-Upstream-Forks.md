# ADR-0003: upstream과 fork는 하나의 프로젝트

상태: **accepted — 설계 결정, 미구현** · 결정일: 2026-09-09 · 근거: Q11에 대한 사용자 수정.

upstream과 등록된 fork는 같은 project_id를 공유한다. fork를 별도 프로젝트로 나누자는 초기 추천은 폐기한다. 공통 결정과 경험이 분산되지 않는 이점 대신 repository·branch·commit/버전 적용 조건을 보존하고 검색과 본문 읽기에서 이를 확인해야 한다. 같은 branch 이름이나 remote 이름만으로 관계를 추정하지 않으며 등록 시 upstream 관계를 확인한다. fork 전용 결론은 프로젝트 공통 규칙을 자동 대체하지 않는다.

[최종 설계](https://github.com/Arous/hivemind/wiki/Final-Design) · [인터뷰 이력](https://github.com/Arous/hivemind/wiki/Design-Review-and-Interview)
