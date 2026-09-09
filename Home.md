# 프로젝트 기억을 축적하고 갱신하는 위키

기준일: **2026-09-09** · 상태: **상세 설계 초안 게시·핵심 결정 미완료, 런타임 미설치·미시험**

이 위키는 Claude Code, Codex, OpenCode를 오가면서 프로젝트의 중요한 맥락을 유지하고, 새 근거에 맞추어 현재 지식을 갱신하기 위한 조사와 결정을 기록한다.
사용자가 **ai-memory를 기반으로 채택**했다. 이는 도구 선택이며 설치 완료를 뜻하지 않는다.
Q16에서 Hindsight 융합과 세계 사실·경험·관찰·정신모델 활용을 채택했다. Q17에서 공식 reset·공개 API 재게시와 전체 Git 이력 초기화·일시 중단을 수용했다. 역할·검색 계약은 상세 설계 중이며 설치·실행하지 않았다. [결정과 융합안](https://github.com/Arous/hivemind/wiki/Engine-and-Deletion-Decisions).

## 현재 결정

| 항목 | 상태 | 의미 |
| --- | --- | --- |
| ai-memory | 기반 채택 | 세 에이전트의 캡처와 공통 검색 진입점으로 사용하려는 결정 |
| Hindsight | 융합 방향 채택(Q16) | 세계 사실·경험·관찰·정신모델 활용. 역할 계약 설계 중·미구현 |
| ai-memory–Hindsight 연결 | 별도 구현 필요 | 공식 연결을 확인하지 못했으며 구현하지 않음 |
| ECC Continuous Learning v2 | 선택적 후보 | 반복되는 작업 절차 학습이 필요할 때 검토 |
| 과거 세션 승격 | 프로젝트 한정 요구 확정 | 출처 검증 후 장기기억으로 선별 승격. 구현 전 |
| DeerFlow | 조건부 후보, 미검증 | 예약 검토·실행 이력 UI. 기억 기반 교체는 추천하지 않음 |
| Obsidian | 선택적 읽기 미러 | 첫 버전의 사람 검토는 에이전트 대화, 미러는 필수 아님 |
| 운영 요구 | Q1–Q15 합의 | 1인·여러 Ubuntu·중앙 쓰기, SSH, upstream/fork 같은 프로젝트, 보존·품질 목표 |

ai-memory는 Git Markdown 위키를 원본으로 두고 SQLite에 검색 인덱스와 DB 전용 운영 상태를 보존하며, Claude/Codex/OpenCode의 네이티브 캡처와 MCP를 제공한다. 평가 기준은 2026-09-08에 릴리스된 v2.1.1이다. [릴리스](https://github.com/akitaonrails/ai-memory/releases/tag/v2.1.1) · [지원 표](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/support-matrix.md)

Hindsight의 Knowledge Pages는 관련 관찰이 바뀌면 현재 설명을 증분 갱신하는 기능이다. 이 기능이 ai-memory와 자동으로 연결되는 것은 아니며, 두 시스템 사이의 연결은 제안 단계다. [Knowledge Pages](https://hindsight.vectorize.io/developer/knowledge-pages)

검색 인덱스는 재색인할 수 있지만 전체 SQLite가 Git에서 복원되는 것은 아니다. sessions·observations·handoffs 등은 공식 DB 백업에 포함한다. [복구 범위](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/lifecycle-ops.md#L765)

## 해결하려는 문제

대화가 저장되어도 현재 결정이 무엇인지, 왜 그렇게 결정했는지, 과거 결정을 무엇이 대체했는지 찾기 어려울 수 있다.
세션마다 같은 설명을 반복하지 않으려면 기록량보다 유효한 지식의 선택과 갱신이 중요하다.
작업 중의 임시 계획은 남기되, 프로젝트 전체에 적용할 제약과 혼동하지 않아야 한다.
사람이 읽을 수 있어야 잘못된 자동 요약과 오래된 결론도 발견할 수 있다.

이 문서에서 말하는 개선은 **에이전트가 사용하는 외부 기억의 개선**이다.
모델 가중치를 학습하거나 모델 자체의 능력이 자동 향상된다고 주장하지 않는다.

## 목표 흐름

1. 작업과 대화에서 근거를 수집한다.
2. 일회성 정보와 오래 유지할 정보를 구분한다.
3. 새 근거로 현재 지식을 합성하고 이전 결론의 대체 관계를 남긴다.
4. 다음 작업에서 프로젝트 범위에 맞는 기억을 검색해 사용한다.
5. 사람이 현재 설명과 원문 근거를 검토한다.

이 흐름 전체가 이미 동작한다고 검증한 것은 아니다.
문서·소스 조사로 확인한 개별 기능과, 별도로 만들어야 할 연결을 각 페이지에서 구분한다.

## 상세 설계 진행

[상세 설계 초안](https://github.com/Arous/hivemind/wiki/Final-Design)에 Q1–Q15 답변과 데이터·쓰기·검색·삭제·복구 계약을 통합했다. Q16·Q17을 반영했으며 융합의 역할·검색·삭제 계약을 상세 설계한다. 구현하지 않았다. [전체 검토·인터뷰](https://github.com/Arous/hivemind/wiki/Design-Review-and-Interview) · [용어집](https://github.com/Arous/hivemind/wiki/CONTEXT).

공개 HTTP를 감싸는 권한·검색 경로는 구체화했다. Git 이력 삭제는 Q17에서 공식 reset·공개 재게시와 그 유지보수 중단을 수용했다. 융합 방향은 선택했으며 실제 모델 품질·비용은 구현 후 검증한다.

## 페이지 안내

| 페이지 | 읽을 내용 |
| --- | --- |
| [요구사항과 결정](https://github.com/Arous/hivemind/wiki/Requirements-and-Decisions) | 기억 계층, 채택 이유, 미결정 조건 |
| [기반 도구](https://github.com/Arous/hivemind/wiki/Baseline-Tools) | 최초 다섯 후보와 ai-memory의 정확한 범위 |
| [지식 진화 후보](https://github.com/Arous/hivemind/wiki/Evolution-Tools) | Hindsight, ECC, 대안과 얕게 조사한 후보 |
| [구성과 Obsidian](https://github.com/Arous/hivemind/wiki/Architecture-and-Obsidian) | 제안 연결, 데이터 경계, 읽기 미러 |
| [DeerFlow 통합 검토](https://github.com/Arous/hivemind/wiki/DeerFlow-Integration) | 소스 분석, 내장 메모리 한계, 최소 MCP 통합안 |
| [과거 세션 승격](https://github.com/Arous/hivemind/wiki/Historical-Session-Promotion) | 프로젝트 격리, 기술 비교, 추출·검증·반영 설계 |
| [검증 계획](https://github.com/Arous/hivemind/wiki/Validation) | 정정·삭제·격리·한국어 검색 검증 조건 |
| [조사 기록](https://github.com/Arous/hivemind/wiki/Research-Log) | 조사 범위, 별 수, 정정 사항, 유지 규칙 |

## 읽을 때의 기준

- “지원”은 문서나 소스에 구현이 있다는 뜻이며, 이 환경의 실행 성공을 뜻하지 않는다.
- “추천”은 요구사항에 대한 판단이며, 사용자 채택을 대신하지 않는다.
- 별 수는 조사 시점의 인기도 지표이며, 품질 점수나 검증 결과가 아니다.
- 공개 문서 위키와 ai-memory가 운영할 런타임 기억 위키는 별개의 저장소다.
- 이번 작업으로 조사 문서와 도식을 게시했다. 메모리 엔진 설치·연동은 수행하지 않았다.

## 지속적 기억과 개발 자동화 관점의 비교

사용자가 지속적으로 갱신·영속화되는 기억을 기반으로 새 요구사항의 개발·검토 자동화를 구축하려는 최종 목적을 명시했다. ai-memory 자체의 자동 개선도 실제 지식 본문을 갱신하므로 저장 전용 도구로 제한해 비교하지 않는다. [단독·통합 장단점 분석](https://github.com/Arous/hivemind/wiki/Standalone-vs-Hindsight)을 추가했다. Q16 이력은 유지하고 Q18 역할 계약은 결정 전이다. 자동화 구현·merge·배포는 이번 작업 범위가 아니다.

## Hindsight 단독까지 확장한 비교

사용자가 Hindsight를 유일한 기억 엔진으로 사용하는 구성도 비교하도록 요청했다. [세 구성 비교](https://github.com/Arous/hivemind/wiki/Three-Way-Memory-Comparison)는 ai-memory 유지 전제를 풀고 영속화·기억 진화·현재본 승인·운영·자동화 적합성을 비교한다. Hindsight 단독도 유효한 후보이며 기존 두 구성만의 권고는 이 확장 비교와 함께 읽는다. 현재는 분석이며 ai-memory 채택·Q16을 임의 변경하지 않는다.

## 여러 코딩 에이전트의 Hindsight 공유 검토

[다중 에이전트 지원 검토](https://github.com/Arous/hivemind/wiki/Hindsight-Multi-Agent-Support)에서 Claude Code·Codex CLI·OpenCode의 실제 자동 주입·수집 adapter와 같은 project bank 공유를 확인했다. 전체 tool result 수집, OpenCode 과거 로컬 이력 import, 기본 repo 이름 충돌 등의 한계를 구분한다. 기억 공유와 ai-memory managed workstream의 작업/세션 연속성은 다른 기능이다. 설치·실행 시험은 하지 않았다.
