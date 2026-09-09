# ADR-0002: 현재 지식의 쓰기를 중앙에서 통제

상태: **accepted — 설계 결정, 미구현** · 결정일: 2026-09-09 · 근거: Q12 사용자 답변.

여러 에이전트가 현재 지식 페이지를 직접 수정하는 대신 중앙 companion만 공개 API로 반영한다. 에이전트는 범위가 고정된 조회와 후보 제출·사용자 정정 경로를 사용한다. ai-memory의 겹치는 내장 자동 쓰기는 비활성화하고 raw 쓰기 자격증명을 배포하지 않는다. 도구 기본 쓰기를 그대로 사용하는 편의성을 포기하는 대신 출처 검증·충돌·삭제·재시도의 책임을 한곳에 둔다. 검증되지 않은 CAS나 raw token의 페이지별 권한을 가정하지 않는다.

[최종 설계](https://github.com/Arous/hivemind/wiki/Final-Design) · [공식 인증 경계](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/users.md)

2026-09-09 단독 엔진 선택 반영: 중앙 통제 결정은 유지한다. ai-memory 쓰기·인증에 관한 위 설명은 당시 구현안이며 현재는 Hindsight 공개 API와 중앙 채택본 통제로 구체화한다. 에이전트의 원본 수집과 Hindsight 내부 파생 생성은 현재본 게시 권한과 구분한다.
