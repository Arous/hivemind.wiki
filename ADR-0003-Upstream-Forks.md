# ADR-0003: upstream과 fork는 하나의 프로젝트

상태: **accepted — 설계 결정, 미구현** · 결정일: 2026-09-09 · 근거: Q11에 대한 사용자 수정.

upstream과 등록된 fork는 같은 project_id를 공유한다. fork를 별도 프로젝트로 나누자는 초기 추천은 폐기한다. 공통 결정과 경험이 분산되지 않는 이점 대신 repository·branch·commit/버전 적용 조건을 보존하고 검색과 본문 읽기에서 이를 확인해야 한다. 같은 branch 이름이나 remote 이름만으로 관계를 추정하지 않으며 등록 시 upstream 관계를 확인한다. fork 전용 결론은 프로젝트 공통 규칙을 자동 대체하지 않는다.

[최종 설계](https://github.com/Arous/hivemind/wiki/Final-Design) · [인터뷰 이력](https://github.com/Arous/hivemind/wiki/Design-Review-and-Interview)


## 2026-09-09 — Q21 보완 결정

사용자는 fork·branch 기억도 함께 적용하도록 확정했다. 같은 프로젝트 내 조회·합성·활용에서 분기 불일치로 기억을 제외하지 않는다. 앞선 적용 조건은 접근 차단 조건이 아니라 출처·검증 맥락으로 해석한다. 다른 분기의 경험을 활용하되 실제 코드의 차이와 상충하는 결론은 확인한다. 기존의 분기 한정 적용 추천은 대체하며 프로젝트 간 격리는 유지한다.
