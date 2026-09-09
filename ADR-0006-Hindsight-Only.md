# Hindsight를 유일한 기억 엔진으로 채택

상태: accepted · 결정일: 2026-09-09 · 사용자: “hindsight 단독 사용으로 설계 진행”.

사용자는 ai-memory 단독·Hindsight 단독·통합과 다중 에이전트 지원을 비교한 뒤 Hindsight 단독을 선택했다. ai-memory 기반 채택과 ADR-0004 융합 구성을 대체한다. 경험·관찰·정신모델을 유지하면서 두 기억 엔진의 동기화·운영을 제거한다. 중앙 수집·프로젝트 범위·검증·삭제·비용 통제는 유지한다.

ADR-0005의 ai-memory reset 정책은 현재 구성에 적용 대상이 없다. Hindsight의 삭제·복구 절차는 별도로 정하며 과거 승인을 Hindsight bank 초기화 실행 승인으로 해석하지 않는다. 채택한 현재본의 보존 방식과 삭제 재구축의 운영 절충은 후속 질문이다. ai-memory managed workstreams는 이번 구성에서 사용하지 않으며 자동 개발·검토 실행기는 별도 설계한다. 설치·구현·세션 추출은 하지 않았다.

[현재 설계](https://github.com/Arous/hivemind/wiki/Final-Design) · [선택 근거](https://github.com/Arous/hivemind/wiki/Three-Way-Memory-Comparison)
