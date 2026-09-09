# ADR-0002: 현재 지식의 쓰기를 중앙에서 통제

상태: **accepted — 설계 결정, 미구현** · 결정일: 2026-09-09 · 근거: Q12 사용자 답변.

여러 에이전트가 현재 지식 페이지를 직접 수정하는 대신 중앙 companion만 공개 API로 반영한다. 에이전트는 범위가 고정된 조회와 후보 제출·사용자 정정 경로를 사용한다. ai-memory의 겹치는 내장 자동 쓰기는 비활성화하고 raw 쓰기 자격증명을 배포하지 않는다. 도구 기본 쓰기를 그대로 사용하는 편의성을 포기하는 대신 출처 검증·충돌·삭제·재시도의 책임을 한곳에 둔다. 검증되지 않은 CAS나 raw token의 페이지별 권한을 가정하지 않는다.

[최종 설계](https://github.com/Arous/hivemind/wiki/Final-Design) · [공식 인증 경계](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/users.md)
