# Hivemind — 발전하는 프로젝트 기억

2026-09-09 · **Hindsight 단독 채택·상세 설계 중·미구현**.

여러 Ubuntu에서 Claude Code·Codex CLI·OpenCode의 프로젝트 경험을 모아 세계 사실·경험·관찰·정신모델로 유지한다. 새 근거와 사용자 정정으로 기억을 갱신하고, 장기적으로 새 요구사항의 개발·검토 결과가 다시 기억 개선으로 돌아오는 자동화를 구축한다.

사용자가 **Hindsight를 유일한 기억 엔진으로 선택**했다. ai-memory 기반·융합 설계는 대체됐으며 ai-memory 런타임·연결·reset·managed workstreams는 현재 구성에 없다. [ADR-0006](https://github.com/Arous/hivemind/wiki/ADR-0006-Hindsight-Only). 설치·실제 세션 추출·모델 호출은 하지 않았다.

## 현재 상태

| 항목 | 상태 |
| --- | --- |
| 기억 엔진 | Hindsight 단독 확정 |
| 사용자·범위 | 1인·여러 Ubuntu, 프로젝트 한정, upstream/fork 같은 프로젝트, fork·branch 기억 함께 적용(Q21) |
| 중앙 프로그램 | 정제 근거·검증·정정·삭제·비용 통제 유지 |
| 채택한 현재 지식 | 본문·revision·근거 snapshot 보존 확정(Q19) |
| 명시적 삭제 | 영향 프로젝트 bank 세대 재구축 확정(Q20) |
| 여러 에이전트 | 공식 hooks/plugins 확인, tool 결과 수집·호환 시험 필요 |
| Obsidian | 선택적 읽기 미러 |
| 개발·검토 자동화 | 최종 목적. 현재 설계 단계이며 실행기·자율 범위 미정 |

[현재 상세 설계](https://github.com/Arous/hivemind/wiki/Final-Design)가 기준이다. 엔진은 선택했으나 전체 계약이 닫힌 최종 설계는 아니다.

![Hindsight 단독 구조](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/memory-architecture.png)

## 현재 설계 문서

- [요구사항과 결정](https://github.com/Arous/hivemind/wiki/Requirements-and-Decisions)
- [상세 설계](https://github.com/Arous/hivemind/wiki/Final-Design)
- [구성과 읽기 미러](https://github.com/Arous/hivemind/wiki/Architecture-and-Obsidian)
- [과거 세션 승격](https://github.com/Arous/hivemind/wiki/Historical-Session-Promotion)
- [Hindsight 삭제·재구축](https://github.com/Arous/hivemind/wiki/Hindsight-Deletion-and-Rebuild)
- [다중 에이전트 지원과 제한](https://github.com/Arous/hivemind/wiki/Hindsight-Multi-Agent-Support)
- [검증 계획](https://github.com/Arous/hivemind/wiki/Validation)
- [용어집](https://github.com/Arous/hivemind/wiki/CONTEXT)
- [조사·변경 기록](https://github.com/Arous/hivemind/wiki/Research-Log)

## 선택 근거와 과거 조사

[세 구성 비교](https://github.com/Arous/hivemind/wiki/Three-Way-Memory-Comparison) · [ai-memory 자체 진화 검토](https://github.com/Arous/hivemind/wiki/Native-Memory-Evolution) · [기반 후보](https://github.com/Arous/hivemind/wiki/Baseline-Tools) · [지식 진화 후보](https://github.com/Arous/hivemind/wiki/Evolution-Tools) · [DeerFlow 조사](https://github.com/Arous/hivemind/wiki/DeerFlow-Integration) · [이전 설계](https://github.com/Arous/hivemind/wiki/Final-Design-Pre-Hindsight-Only).

문서·소스에서 확인한 기능과 실행 검증을 구별한다. 공개 문서 Wiki는 런타임 기억 저장소와 별개다. Stars는 조회일의 스냅샷이며 품질 판단을 대신하지 않는다.
