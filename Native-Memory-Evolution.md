# ai-memory 자체 기억 진화 기능 검토

검토일: 2026-09-09. 기준: ai-memory v2.1.1, commit `f616c764baef85eb3a9d8743ba33832726fb7260`. 아래는 문서와 실제 소스 검토이며 실행·품질 검증 결과가 아니다. Hindsight의 구현을 이번 범위에서 다시 검사하지 않았다.

## 결론

**ai-memory는 단순 저장·검색 도구가 아니다. LLM을 이용한 세션 요약, 여러 지식 페이지 작성, 완료 세션의 교훈 추출·자동 반영, 여러 세션을 보는 experience 추출이 이미 구현돼 있다.** 그러므로 `ai-memory만 사용 = 기억은 발전하지 않음`, `Hindsight 추가 = 처음으로 진화 가능`이라는 비교는 틀리다.

다만 v2.1.1의 native 자동 개선은 **새 교훈 생성 + 일부 namespace의 작은 수정**에 강하다. 모든 기존 결정·개념을 근거 변화에 맞춰 지속적으로 재평가·정정·폐기하는 완성된 현재 지식 엔진으로 설명하면 과장이다. 통합 여부는 이 부족한 범위를 어떻게 채울지의 선택이며, Hindsight 없이 필요한 큐레이션을 companion에서 구현하는 것도 가능하다.

## 실제 구현된 의미적 변화

| 기능 | 실제 입력·산출물 | 범위·조건 |
| --- | --- | --- |
| Single-page consolidation | 세션 observations와 기존 `sessions/<id>.md`를 LLM에 제공해 해당 요약을 다시 작성 | 세션 내 지식 압축·갱신. 프로젝트의 모든 현재 지식 정정은 아님 |
| Multi-page consolidation | 세션 observations와 slot snapshot을 보고 concept/decision/gotcha/rule/slot 등 페이지 업데이트를 생성·반영 | 공개 `memory_consolidate`의 `multi_page=true`. single-page가 기본. 기존 일반 concept/decision 본문 전체를 검색·대조하는 루프는 이 코드에 없음 |
| Per-session auto-improvement | 완료 세션·최근 페이지·제한된 patch 대상·과거 거절 맥락 → 구조화된 교훈/수정 후보 | LLM 설정 시 scheduler 활성. 근거/rationale/confidence/크기 검증, 선택적 실행 eval gate, pending audit 후 기본 자동 승인 |
| Cross-session experience | 최근 여러 완료 세션의 요약을 나란히 읽고 반복 절차·놓친 결정·변화를 후보화 | opt-in, 같은 auto-improve 검증/승인 경로. 요약의 손실을 되돌리는 원문 전수 분석 아님 |

1차 소스:

- [Single-page 구현](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-consolidate/src/consolidator.rs#L134)
- [Multi-page 구현](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-consolidate/src/consolidator.rs#L430), [업데이트 schema/prompt](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-consolidate/src/consolidator.rs#L850), [공개 MCP 모드](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-mcp/src/server.rs#L2535)
- [Reviewer](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-consolidate/src/auto_improve.rs#L433), [stage/auto-approve 구현](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-consolidate/src/auto_improve_schedule.rs#L389)
- [Experience 실제 입력과 공통 pipeline](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-consolidate/src/experience.rs#L60)

## 가장 중요한 제한: auto-improvement의 수정 범위

문서 첫머리는 stale concept page patch도 예시로 들지만, 고정 코드의 계약은 더 좁다.

- `full_page` 후보는 `_slots/current-focus.md` 예외를 제외하고 existing index에 있는 같은 path 또는 title을 거부한다. 이름이 `create_or_update`라고 해서 모든 기존 페이지를 자유롭게 갱신하는 것은 아니다.
- patch context는 최근 페이지 중 `_rules/`·`procedures/`만 로드한다. validator도 이 두 namespace 밖의 patch를 거부한다.
- patch는 heading/section과 hash를 이용한 제한된 수정이며 `delete_section`은 지원하지 않는다. 자동 semantic delete 엔진과 다르다.
- 경험 추출도 같은 `load_patchable_pages`와 validator를 사용하므로 cross-session 기능을 켜도 이 범위가 저절로 넓어지지 않는다.
- 기존 path/title 검사는 reviewer에 제공된 index 기준이다. 이것을 전 지식에 대한 완전한 semantic 중복/모순 판정이라고 부르면 안 된다.

[로드 범위](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-consolidate/src/auto_improve.rs#L939), [full-page/patch validator](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-consolidate/src/auto_improve.rs#L1548), [patch 제한 테스트](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-consolidate/src/auto_improve.rs#L3200).

## 모순·피드백·유지보수: 무엇을 실제로 바꾸는가

| 기능 | 실제 효과 | 아닌 것 |
| --- | --- | --- |
| Typed relations | `causes`/`fixes`/`contradicts` 관계를 생성 지식에 기록 | 어느 주장이 현재 참인지 자동 확정하는 판정기 |
| `memory_lint` | 선언된 contradicts·구조적 이상·피드백 플래그와 선택적 LLM 모순/stale 검토를 report로 기록 | 보고된 모든 모순의 자동 정정·병합·폐기 |
| `memory_feedback` | helpful/not_helpful은 salience·보존 점수에 영향. stale/wrong은 salience 하향과 다음 lint의 review flag | 내용 자체 자동 수정 또는 즉시 삭제. rewrite 시 해당 version의 feedback은 해소됨 |
| Curator | cold episodic·stale slot·duplicate title·dangling link 유지보수 보고 | 보고서 승인만으로 실제 병합/정리 수행. 코드가 report-only를 명시 |
| Forget sweep | episodic decay, 명시 TTL 삭제, tombstone cleanup, 선택적 raw-observation 보존 정리 | semantic/procedural 지식이 낡았는지 이해하고 새 사실로 대체하는 LLM 학습 |

1차 소스: [relations](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-consolidate/src/consolidator.rs#L890), [lint](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-consolidate/src/lint.rs#L168), [feedback 정확한 의미](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-mcp/src/server.rs#L2205), [curator report-only](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-consolidate/src/curator.rs#L52), [sweep 정책](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-consolidate/src/sweep.rs#L1).

## 검색 개선과 지식 진화의 구분

FTS·vector/entity/graph retrieval, reranking, source-authority 신호는 **이미 저장된 내용을 찾고 우선순위를 정하는 기능**이다. auto-improvement/consolidation/experience는 **새 기억 내용을 합성하거나 수정하는 기능**이다. feedback은 주로 보존·검토 routing이다. 세 가지를 한 자동 학습 지표로 합치면 무엇이 개선됐는지 검증할 수 없다. [공개 usage의 routing/feedback/권한 경계](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/usage.md#L67).

`design-rules-promotion.md`는 상태를 **Not implemented yet**로 명시한다. `_rules/` 페이지 작성, lint의 규칙 제안, 설치된 정적 routing skill은 이미 있지만, 축적한 지식을 자동으로 검증·선별해 AGENTS.md 실행 정책으로 승격하는 governance는 구현됐다고 하면 안 된다. [설계 상태](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/design-rules-promotion.md#L1).

## 사용자 목표에 대한 설계 판단

1. **ai-memory 중심만으로도 지속적으로 교훈을 쌓고 반복 절차를 개선하는 초기 기억 루프를 만들 수 있다.** Hindsight 필수론은 성립하지 않는다. 단독 평가에서는 native LLM reviewer/experience를 실제 활성화한 구성과 비교해야 공정하다. native 기능을 전부 꺼 놓고 외부 합성만 가능한 것처럼 비교하면 안 된다.
2. **모든 현재 결정·개념의 근거 통합·정정·원본 삭제 후 재평가를 원하면 빈 부분이 남는다.** 이를 companion 큐레이터로 채울지, Hindsight의 관찰 통합·현재 페이지 기능을 재사용할지가 실제 선택이다. Hindsight가 품질을 자동 보증하거나 bridge·범위·삭제·비용 통제를 제거하지는 않는다.
3. **자동 개발/리뷰는 별도 실행 루프다.** 에이전트가 근거를 recall하고 작업·시험·리뷰 결과를 새 근거로 제출하게 연결해야 한다. 기억 페이지를 실행 권한으로 사용하거나 규칙/스킬을 자동 설치하는 것은 해당 기능의 자연스러운 부수 효과가 아니다. 현재 사용자 요구의 중앙 단일 writer와 양립하려면 native 자동승인을 그대로 두지 말고 중앙 승인/적용 경로로 연결하는 방식을 선택해야 한다.
4. 모델 confidence·schema·해시 충돌 방지는 의미적 진실 검증이 아니다. 실제 개발 오류 재발률, 정정 반영, fork/branch 적용 조건, 삭제 전파, 다음 작업의 유용한 recall을 별도로 측정해야 한다.

이 판단은 기능 범위에 대한 설계 추론이다. ai-memory와 Hindsight의 우열을 동일 데이터에서 측정한 결과가 아니다.
