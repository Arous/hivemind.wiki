# 과거 세션의 프로젝트 기억 승격 — Hindsight 단독

2026-09-09 · 설계 중·실제 원문 열람/추출 없음.

대상은 Claude Code·Codex CLI·OpenCode의 보존된 프로젝트 세션이다. 개인·전역 기억을 만들지 않으며 불명확한 프로젝트 구간은 보류한다. ai-memory replay/공개 쓰기 경로는 현재 구성에서 제외한다. 정책은 [상세 설계](https://github.com/Arous/hivemind/wiki/Final-Design#수집과-과거-세션-승격)를 따른다.

| 단계 | 계약 |
| --- | --- |
| Inventory | 기기·agent·버전별 전체 목록·페이지네이션. 발견·미지원·누락·제외 수 기록 |
| Scope | 당시 작업 경로와 등록 alias/유효 시점 확인. upstream/fork는 동일 프로젝트. fork·branch 기억도 함께 활용하며 출처·검증 조건 보존(Q21) |
| Read | read-only adapter. resume·과거 명령 실행·원본 schema migration 금지 |
| Evidence | 정제 발췌·실제 actor·command/result/exit code·commit·시각·손실 보존 |
| Pending | 로컬 내구성 기록 후 전송. 삭제 원장 먼저 동기화. ACK 유실 재시도 |
| Retain | 중앙 고정 project/bank를 사용. evidence ID와 source revision으로 중복 관리 |
| Evolution | Hindsight가 관찰·정신모델 생성, 중앙이 근거·조건·정정과 대조 |
| Acceptance | Q19의 현재본 snapshot에 반영하거나 보류. 생성 요약을 새 독립 근거로 재입력하지 않음 |

Hindsight의 Claude/Codex local import는 경로 검증을 제공하지만 정제·도구 결과 완전성을 그대로 보장하지 않는다. OpenCode local history 자동 import는 건너뛰므로 별도 reader/export가 필요하다. 세 parser는 전체 tool output을 버리고 Claude/Codex JSONL tail 한도도 있어 검증 근거의 손실을 별도로 처리한다. [지원과 고정 소스](https://github.com/Arous/hivemind/wiki/Hindsight-Multi-Agent-Support).

backfill과 신규 캡처는 같은 Evidence 계약으로 합류한다. 원문 가용 시점·정제 정책 버전·cursor를 보존하고 기존 정정을 과거 기록으로 덮어쓰지 않는다. 원본 복제·fork·인계 요약은 별개의 성공 경험으로 세지 않는다. 원문 자연 만료는 표시하고, 명시적 삭제는 pending·근거·파생물·백업에 전파한다.

기존 cass/cm/Agent Sessions·reader 기술 조사는 [이전 조사 원문](https://github.com/Arous/hivemind/wiki/Historical-Session-Promotion-Pre-Hindsight-Only)에 보존했다. 그 문서의 ai-memory 쓰기·reset 부분은 현재 지시가 아니다. 현재 reader별 입출력 schema와 fixture 목록은 후속 상세 설계에서 닫는다.
