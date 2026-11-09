# 기반 도구와 최초 후보

> **현재 상태(2026-09-09): Hindsight 단독 채택.** 이 페이지의 이전 후보·융합 비교는 선택 근거와 이력이다. 현재 구현 기준은 [상세 설계](https://github.com/Arous/hivemind/wiki/Final-Design)와 [ADR-0006](https://github.com/Arous/hivemind/wiki/ADR-0006-Hindsight-Only)다.


기준일: **2026-09-09** · 문서·소스 검토 결과이며 실행 시험 결과가 아니다.

## 최초 다섯 후보의 역할

| 후보 | 주 역할 | 이번 판단 |
| --- | --- | --- |
| [ai-memory](https://github.com/akitaonrails/ai-memory) | 세션 캡처, 공통 기억, Markdown 위키 | 기반 채택 |
| [planning-with-files](https://github.com/othmanadi/planning-with-files) | 작업 계획과 복구 상태 | 임시 작업 관리 보조 |
| [funes](https://github.com/huggingface/funes) | 원문 대화 보존과 검색 | 기록 검색 대안 |
| [Context7](https://github.com/upstash/context7) | 외부 라이브러리 문서 검색 | 프로젝트 기억과 별도 역할 |
| [Growth Lab](https://github.com/tsingyuai/growth-lab) | 성장 업무 워크플로와 지식 분류 | 분류 원칙 참고 |

## gbrain: 2026-11-09 공개 자료 재조사

**문서 검토, 미설치·미실행.** [기준 commit `15e3ab8c`](https://github.com/garrytan/gbrain/tree/15e3ab8c563a99829ccb872fe3071a285a745ee5) (v0.60.619.0). 키 없는 키워드 검색에서 시작하고 선택적으로 벡터 검색·그래프·출처 포함 합성을 제공하는 별도 기억 제품이다. [README](https://github.com/garrytan/gbrain/blob/15e3ab8c563a99829ccb872fe3071a285a745ee5/README.md) · [검색 설계](https://github.com/garrytan/gbrain/blob/15e3ab8c563a99829ccb872fe3071a285a745ee5/docs/architecture/RETRIEVAL.md).

공식 문서는 파일에 보존된 지식의 인덱스는 재생성할 수 있으나 DB 전용 지식·이력·철회 원장과 운영 상태는 별도 백업이 필요하다고 구별한다. [정본 경계](https://github.com/garrytan/gbrain/blob/15e3ab8c563a99829ccb872fe3071a285a745ee5/docs/architecture/system-of-record.md). `forget`은 활성 검색에서 철회하며 원문·이력·백업 전체 삭제를 뜻하지 않는다. 로컬 쓰기와 원격 MCP 쓰기는 그래프 추출 시점도 다르다. [기억 경계](https://github.com/garrytan/gbrain/blob/15e3ab8c563a99829ccb872fe3071a285a745ee5/docs/guides/memory-boundaries.md). 인증된 원격 클라이언트의 source/operation grants와 가시성 필터를 로컬 파일·공유 DB 자격증명의 격리로 일반화할 수 없다. [공유 경계](https://github.com/garrytan/gbrain/blob/15e3ab8c563a99829ccb872fe3071a285a745ee5/docs/architecture/brains-and-sources.md#what-confines-remote-callers-and-what-does-not).

**프로젝트 적용 판단:** 외부 전송·프로젝트 격리·삭제·다중 기기·한국어 recall·비용은 이 프로젝트에서 검증하지 않았다. 비교 연구일 뿐 Hindsight 단독 채택을 바꾸거나 두 번째 엔진의 도입을 제안한 결정이 아니다. 그래프 반영 지연·철회와 물리 삭제·DB 백업의 구분은 현재 설계 검토에 참고할 질문이다.

## claude-mem: 2026-11-07 공개 자료 재조사

**문서·소스 검토, 미설치·미실행.** [v15.10.1](https://github.com/thedotmack/claude-mem/releases/tag/v15.10.1), commit [`016c4c34c01f77790b3d47f867319fadf300e49d`](https://github.com/thedotmack/claude-mem/tree/016c4c34c01f77790b3d47f867319fadf300e49d). 세션 관찰·요약을 SQLite에 보관하고 검색·후속 컨텍스트에 활용하는 별도 제품이다. [공식 구조](https://docs.claude-mem.ai/architecture/overview). OMP 어댑터는 도구 결과와 프롬프트를 수집하고 컨텍스트를 주입하며 기본적으로 현재 harness만 주입한다. [고정 버전 OMP 설명](https://github.com/thedotmack/claude-mem/blob/016c4c34c01f77790b3d47f867319fadf300e49d/omp/README.md).

로컬 DB가 곧 외부 전송 금지는 아니다. 공식 보안 정책은 모델 제공자 전송, 기본 활성화된 opt-out 텔레메트리와 선택적 클라우드 동기화를 구분한다. [보안 정책](https://github.com/thedotmack/claude-mem/blob/016c4c34c01f77790b3d47f867319fadf300e49d/.github/SECURITY.md). 자동 secret redaction 기본값은 꺼져 있다. [설정](https://docs.claude-mem.ai/configuration). 프로젝트 격리·정제 후 외부 전송·삭제 전파·중앙 단일 쓰기가 이 프로젝트의 요구를 만족하는지는 시험하지 않았다. 이 조사는 **Hindsight 단독 결정이나 배포 범위를 바꾸지 않는다**.

## ai-memory: 채택한 기반

평가 버전은 **v2.1.1**, 릴리스 날짜는 **2026-09-08**이다. Rust 로컬 서버이며 Git Markdown 위키가 데이터 원본이고 SQLite에는 파생 검색 인덱스와 DB 전용 운영 상태가 함께 있다. [릴리스](https://github.com/akitaonrails/ai-memory/releases/tag/v2.1.1) · [사용법](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/usage.md)

검색 인덱스 재생성과 전체 DB 복구는 다르다. sessions·observations·handoffs·users/tokens·audit 등 DB 전용 상태는 Git만으로 복원하지 못하므로 공식 backup/restore에 포함한다. [복구 범위](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/lifecycle-ops.md#L765)

### 에이전트별 캡처

- Claude Code: 네이티브 캡처가 있으며, 마지막 assistant 응답의 추가 캡처는 이중 명시 동의가 필요한 선택 기능이다.
- Codex: CLI 0.145.0부터 네이티브 SessionEnd를 사용하고, 이전 버전에는 finalize 대체 경로가 있다.
- OpenCode: 생성된 TypeScript 플러그인으로 캡처한다.
- 공통 MCP: 검색·쓰기 인터페이스이며, 일반 MCP 지원만으로 네이티브 자동 캡처가 생기는 것은 아니다.

에이전트별 지원 범위와 조건은 [지원 표](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/support-matrix.md)에 근거한다.

### 프로젝트와 실행 범위

`.ai-memory.toml`로 workspace/project 범위를 명시한다. 정적 클라이언트도 두 범위를 다룰 수 있으며, 마지막으로 활성화한 프로젝트에 의존해 범위를 추측하지 않아야 한다. [표식 파일](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/marker-file.md)

macOS 바이너리와 launchd 운영 경로가 있고 기본 loopback 포트는 49374다. 이는 배포 가능성에 대한 문서 정보이며 이 환경에서 서버를 실행했다는 뜻은 아니다. [macOS](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/macos.md)

세션 요약과 인계를 캡처하지만, 작업 도중의 MCP recall은 에이전트 라우팅에 달려 있다. 캡처 성공과 다음 작업의 적절한 기억 사용은 각각 검증해야 한다. [사용법](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/usage.md)

### 서로 다른 세 가지 개선 경로

| 기능 | 기본 상태·조건 | 해석 |
| --- | --- | --- |
| 세션 종료 LLM consolidation | opt-in, 기본 OFF | 종료 때 수행하는 LLM 통합 |
| 백그라운드 auto-improve | LLM을 쓰는 구성에서 활성 | 제안을 만들고 기본 자동 승인, 수동 검토 선택 가능 |
| 여러 세션의 experience 추출 | opt-in, 기본 OFF | 교차 세션 근거에서 재사용 경험 추출 |

세 기능의 기본값을 하나의 “자동 학습” 스위치로 설명하면 안 된다. [자동 개선 루프](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/auto-improvement-loop.md) · [경험 추출](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/experience.md)

auto-improve는 일회성·no-op·smoke 근거를 걸러 제안을 준비한다. 제안은 기본적으로 자동 승인되지만 수동 검토 모드도 있다. [자동 개선 루프](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/auto-improvement-loop.md)

경험 추출 설정은 `[auto_improve.scheduler]`의 `experience_every_sessions=5`, `experience_sessions=10`이며 최소 두 세션의 근거를 요구한다. 활성화 이후 주기를 시작하는 방식이지, 과거 전체 기록을 자동 순회하는 기능으로 설명하면 안 된다. [경험 추출](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/experience.md)

### 현재 지식 갱신의 한계

소스의 `load_patchable_pages`는 `_rules/`와 `procedures/`만 읽는다. 임의의 결정·개념 정본 페이지까지 전면 관리한다고 볼 수 없다. [v2.1.1 소스](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/crates/ai-memory-consolidate/src/auto_improve.rs#L939)

Curator는 보고서 전용이다. 보고서를 승인한다고 실제 페이지 병합까지 실행되지는 않는다. [Companion crates](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/companion-crates.md)

규칙 승격 설계는 명시적으로 아직 구현되지 않았다. 설계 문서가 있다는 사실을 현재 기능으로 옮겨 적지 않는다. [규칙 승격 설계](https://github.com/akitaonrails/ai-memory/blob/main/docs/design-rules-promotion.md)

### UI와 쓰기 경계

`--enable-web`은 프로젝트 트리·메타데이터·검색을 보는 읽기 전용 UI이며 admin SPA는 별도다. Obsidian으로 Markdown을 읽을 수 있어도 다중 작성자 안전성이 자동 제공되지는 않는다. [사용법](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/usage.md)

읽기는 `/api/v1`, 쓰기는 공개 MCP의 `memory_write_page`·`memory_delete_page` 또는 `/admin/write-page`를 이용한다. 서버 뒤에서 런타임 SQLite나 위키를 직접 수정하지 않는다. 기억에 있는 내용 자체를 실행 권한으로 취급하지 않는다. [사용법](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/usage.md)

이 제한은 ai-memory 런타임 데이터에 관한 것이다. 공개 hivemind 문서 위키의 일반 Git Markdown 편집을 금지하는 규칙이 아니다.

## planning-with-files

`task_plan.md`, `findings.md`, `progress.md`로 진행 상태와 복구 맥락을 유지한다. 프로젝트 전체의 의미적 지식을 합성하는 엔진은 아니다. 완료된 루트 계획은 덮어쓰일 수 있고, 비활성 작업 디렉터리가 자동 승격·보관되는 구조로 보지 않는다. [저장소](https://github.com/othmanadi/planning-with-files)

현재 upstream에는 Claude/Codex뿐 아니라 OpenCode 통합도 있다. 설치 경로에 따라 훅 동작이 달라진다. 조사 시 로컬 스킬은 3.12.1이었고 당시 upstream은 3.17 계열이어서, 로컬 버전으로 최신 지원 범위를 단정하면 안 된다. [저장소](https://github.com/othmanadi/planning-with-files)

## funes

원문 transcript를 append-only로 보관하고 파싱·청킹·임베딩한다. LLM 추출·통합 대신 읽을 때 해석하는 접근이며, 능동적인 문맥 주입으로 설명하면 안 된다. [설계 이유](https://github.com/huggingface/funes/blob/main/docs/RATIONALE.md) · [자동화](https://github.com/huggingface/funes/blob/main/docs/automation.md)

Claude/Codex/pi/Hermes 수집은 네이티브로 지원한다. OpenCode는 MCP 읽기는 가능하나 네이티브 캡처는 없다. [수집 소스](https://github.com/huggingface/funes/blob/main/src/traces/source.rs)

기본 저장소는 사용자 단위이며 엄격한 프로젝트별 recall 격리가 기본이라고 볼 수 없다. `sessions --repo`는 recall 필터가 아니다. UI는 TUI이며 웹 지식 UI가 아니다. [Recall](https://github.com/huggingface/funes/blob/main/docs/recall.md) · [설정](https://github.com/huggingface/funes/blob/main/docs/configuration.md)

기본 임베딩 `bge-small-en-v1.5`가 영어용이므로 한국어 의미 검색은 시험이 필요하다는 판단이다. 이는 실제 한국어 성능 측정 결과가 아니다. [설정](https://github.com/huggingface/funes/blob/main/docs/configuration.md)

## Context7

최신·버전별 외부 라이브러리 문서를 가져오는 역할이다. 프로젝트에서 쌓인 경험과 결정의 자동 축적을 대신하지 않는다. 기억 계층과 병행할 수 있는 외부 문서 도구로 분류한다. [저장소](https://github.com/upstash/context7)

## Growth Lab

성장·SEO·샤오홍슈 에이전트 워크플로다. `SOUL.md`는 안정적인 제품 지식, `memory/<model>/`은 날짜별 실행 근거, Skills는 절차를 담는다. [영문 README](https://github.com/tsingyuai/growth-lab/blob/main/README.en.md) · [메모리 안내](https://github.com/tsingyuai/growth-lab/blob/main/memory/README.md)

사실·사용자 진술·가설을 구분하고 충돌을 보존하는 분류 원칙이 유용하다. 범용 상시 다중 에이전트 기억 런타임이나 기억 UI로 분류하지 않는다. [에이전트 지침](https://github.com/tsingyuai/growth-lab/blob/main/AGENTS.md)

## ai-memory 과거 세션 가져오기 보충

네이티브 managed workstream reader, 별도 generic importer, consolidation, 장기 페이지 쓰기는 서로 다른 기능이다. 단일 무실행 일괄 backfill·자동 승격 명령은 확인하지 못했다. 범용 importer는 메시지·용량 제한과 assistant/system 2,000바이트 잘림이 있어 원문 보존용으로 그대로 쓰지 않는다. 프로젝트 근거를 검증한 뒤 공개 쓰기 API로 선별 승격하는 구성을 제안한다. [고정 SHA 근거와 상세 비교](https://github.com/Arous/hivemind/wiki/Historical-Session-Promotion)


## 최종 설계에서의 사용 경계

Q12에 따라 중앙 companion만 현재 지식을 쓴다. 위 내장 기능의 존재가 활성화를 의미하지 않는다. 겹치는 자동 개선·수동 consolidation·compaction 쓰기와 raw MCP 권한을 검증해 우회를 막는다. 원격 native spool의 제한과 ID 정규화, 상태/branch 검색 필터와 Git 이력 삭제 공백은 [최종 설계](https://github.com/Arous/hivemind/wiki/Final-Design#공개-기능과-새로-필요한-계약)에 고정 소스와 함께 기록했다. ai-memory의 기본 지원을 Ubuntu 다중 기기 운영 검증으로 확대하지 않는다.
