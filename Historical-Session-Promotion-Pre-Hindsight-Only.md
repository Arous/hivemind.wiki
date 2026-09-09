> 보존된 이전 설계. 현재 기준은 [Hindsight 단독 설계](https://github.com/Arous/hivemind/wiki/Final-Design)다. 아래 내용은 현재 구현 지시가 아니다.

# 과거 세션의 프로젝트 장기기억 승격

기준일: **2026-09-09** · 상태: **요구사항 확정, 기술 조사·설계 완료, 구현·실제 추출 미실행**

**과거 Claude Code·Codex·OpenCode 세션을 읽기 전용으로 수집하고, 프로젝트에 속하는 중요한 근거만 선별하여 ai-memory의 장기기억으로 승격한다.** 원문 보관, 검색 가능한 세션 이력, 현재 유효한 지식은 서로 다른 산출물이다. 전체 대화를 장기기억 페이지로 옮기는 방식은 채택하지 않는다.

사용자가 범위를 **프로젝트 단위 기억으로 한정**했다. 이 경로에서는 개인 프로필, 여러 프로젝트에 적용할 범용 취향, 전역 규칙을 생성하지 않는다. 프로젝트 코드·결정·제약·운영 방법에 적용되는 정보만 남긴다. 기존 ai-memory 기반 선택을 유지한다.

## 최종 설계에서 구체화된 경계

[상세 설계 초안](https://github.com/Arous/hivemind/wiki/Final-Design)이 현재 계약이다. 본인 소유 여러 Ubuntu에서 정제 근거를 중앙에 보내며 SSH·중앙 단일 쓰기를 사용한다. **upstream과 등록된 fork는 같은 project_id**다. repository·branch 적용 조건으로 차이를 구분한다. Obsidian은 선택적 미러이고 기본 검토는 대화다. 아래 기술 비교와 초기 도식은 조사 이력이며 실제 추출은 수행하지 않았다.

## 추천 기술 조합

| 기술 | Stars¹ | 역할과 확인 수준 | 판단 |
| --- | ---: | --- | --- |
| ai-memory v2.1.1 | 6,159 | 네이티브 읽기 어댑터, 범용 importer, 장기 페이지 쓰기, 세션 consolidation 소스 확인 | 기존 기반 우선 재사용 |
| cass | 1,119 | 여러 에이전트 세션 검색·JSON 출력·workspace 필터·내보내기 CLI 소스 확인 | 과거 이력 탐색이 필요할 때 선택적 추가 |
| Agent Sessions | 850 | Mac 세션 탐색 UI. Claude 파서와 OpenCode 읽기 전용 SQLite 어댑터 확인 | 사람이 원문을 확인할 선택적 UI |
| cass-memory (`cm`) | 435 | 과거 세션 onboarding·reflect·규칙 추출·저장 라우팅 소스 확인 | 추출 패턴 참고. 기본 쓰기 경로는 프로젝트 한정 요구에 부적합 |
| Hindsight | 기존 추천 유지 | 프로젝트별 근거 통합·Knowledge Pages 후보 | 이력 승격 이후의 지속 갱신과 같은 경로 사용 |
| DeerFlow | 기존 조건부 후보 | 예약 실행·검토 결과 UI | 이력 분석 job을 실행할 수 있으나 필수 아님 |

¹ 위 네 신규 측정값은 2026-09-09 GitHub REST `stargazers_count` 스냅샷이다. 인기보다 프로젝트 격리와 출처 보존을 우선했다. ai-memory는 태그 SHA `f616c764…`, cass `c74277eb…`, cm `d339dbed…`, Agent Sessions `da13918e…` 기준이며 아래 출처는 전체 SHA에 고정했다. 저장소·소스를 확인했으며 설치나 해당 도구의 런타임 테스트는 하지 않았다.

## 기존 기능을 어디까지 재사용할 수 있는가

### ai-memory: 읽기·가져오기·승격을 구분

네이티브 managed workstream 어댑터는 Claude JSONL, Codex rollout JSONL, OpenCode SQLite를 읽고 증분 cursor와 이벤트 ID를 사용한다. 이 파싱·손실 기록 방식을 우선 참고한다. 그러나 `ai-memory run ... resume`는 실제 에이전트를 재개하는 명령이며 종료 뒤 ledger를 수집한다. **과거 기억을 추출하려고 세션을 실행·재개하지 않는다.** 독립적인 일괄 backfill·승격 명령은 확인하지 못했다. 기존 코드를 활용할 때도 공개된 안정적 importer API와 내부 어댑터 구현을 구분한다. [Managed workstreams](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/managed-workstreams.md) · [읽기 어댑터](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-workstream/src/transcript.rs)

별도 `ai-memory-importer external-conversation`은 공통 JSON 한 개를 `/hook/batch`에 재생한다. 기본 dry-run, 적용 시 `--apply`와 manifest가 필요하다. workspace는 CLI, project는 JSON에 명시한다. 대상별 native export→공통 JSON 변환은 별도다. [Importer](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/companions/ai-memory-importer/README.md)

| 범용 importer의 경계 | 설계 영향 |
| --- | --- |
| 최대 파일 2 MiB, 128 메시지, 내용 합계 1 MiB | 큰 세션을 통째로 넣을 수 없음 |
| user 16 KiB, assistant/system 2,000바이트 제한 | 긴 답변 중간 근거를 잃을 수 있음 |
| `system/user/assistant`와 `content`만 허용 | 도구 결과·원래 사건 시각·분기 관계를 보존하는 전용 필드 없음 |
| 안정적 session ID와 이벤트 위치·종류·본문 기반 ingest key | 동일 입력 재시도에는 도움. native capture와 자동 중복 통합되지는 않음 |
| 변경한 본문/순서에는 새 이벤트 키 | 과거 관찰을 정정·교체하는 의미로 해석하면 안 됨 |
| SessionEnd 부수 효과 발생 | 과거 대화를 현재 세션처럼 재생해 최신성·handoff를 오염시키지 않도록 별도 평가 필요 |

[스키마·제한·키 구현](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/companions/ai-memory-importer/src/main.rs)

따라서 **기본 경로는 원문에서 검증한 프로젝트 지식을 `memory_write_page` 또는 `/admin/write-page`로 반영**하는 방식이다. 원문 이력 검색도 필요한 경우에만 범용 importer를 추가한다. 잘린 export를 완전한 증거라고 취급하지 않는다. upstream도 이주 시 정제한 페이지를 먼저 가져오고 전체 raw history는 아카이브로 구분하도록 안내한다. [이주·bootstrap 범위](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/usage.md#bootstrap-an-existing-project)

`memory_consolidate`의 `multi_page:true`는 이미 수집된 세션에서 여러 지식 페이지를 만드는 기능이다. 현재 프로젝트 판단·세션 간 충돌 해결 전체를 대신하지 않는다. `dry_run:true`는 LLM이 만든 후보 미리보기가 아니라 범위·경로 계획이다. 추출 결과를 쓰기 전에 검토하는 단계는 companion에서 제공해야 한다. `bootstrap`은 Git·README·docs 수집으로 현재 근거를 보강할 수 있지만 과거 대화 가져오기 기능은 아니다. [MCP 계약](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-mcp/src/server.rs#L894)

### cass와 cm: 검색 계층과 규칙 저장 계층을 분리

cass는 과거 세션을 찾고 JSON/Markdown으로 내보내는 데 적합하다. `sessions --workspace … --json`, `search … --workspace … --robot`, `export … --format json --include-tools` 등의 경로가 있다. 결과에서 원본 세션과 도구 근거를 다시 확인한다. 검색 상위 몇 건만 읽는 방식으로 전체 과거 이력의 검토가 끝났다고 기록하지 않는다. [CLI 계약](https://github.com/Dicklesworthstone/coding_agent_session_search/blob/c74277eba766dab14e37fd8414a65c614cdfbae9/src/lib.rs#L1258)

cass의 workspace 검색 필터는 **전체 디스크 수집 방지나 ai-memory의 프로젝트 권한 경계가 아니다.** 선택적 cass를 쓰더라도 반환된 각 근거를 hivemind 프로젝트 매핑으로 다시 검증한다. 전역 인덱스를 무조건 생성하는 작업을 기본 전제로 두지 않는다. 이미 보존된 세션 탐색이 부족할 때만 도입한다.

cm의 `onboard sample/read`, `reflect --workspace`와 추출·검증 분리는 참고할 만하다. 하지만 검토 SHA의 orchestrator는 기존 repo bullet 수정과 달리 **새 규칙과 라우팅되지 않은 delta를 global playbook으로 보낸다.** `--workspace`로 세션을 골랐다고 결과가 프로젝트 저장소에만 쓰인다고 보장할 수 없다. 따라서 cm의 기본 reflect→write를 연결하지 않는다. 같은 지식을 저장하는 두 번째 playbook도 필수로 두지 않는다. [Onboarding](https://github.com/Dicklesworthstone/cass_memory_system/blob/d339dbed0b15dc605340af4cb2bcf7c22e58da4a/src/commands/onboard.ts) · [실제 저장 라우팅](https://github.com/Dicklesworthstone/cass_memory_system/blob/d339dbed0b15dc605340af4cb2bcf7c22e58da4a/src/orchestrator.ts#L369)

### Agent Sessions: 원문 검토에 적합한 Mac UI

Agent Sessions는 여러 CLI의 과거 세션을 탐색하는 로컬 Mac UI다. OpenCode adapter는 SQLite를 read-only로 열고 `directory`를 cwd로 읽는다. 해당 목록 쿼리는 비보관 세션만 선택하므로 UI에 보이지 않는 세션을 “존재하지 않음”으로 판정하지 않는다. 이 도구는 장기기억 승격 엔진이 아니다. [UI 범위](https://github.com/jazzyalex/agent-sessions/blob/da13918e464bff774b0c3a69400fb4b4ea2bba45/README.md) · [OpenCode reader](https://github.com/jazzyalex/agent-sessions/blob/da13918e464bff774b0c3a69400fb4b4ea2bba45/AgentSessions/OpenCode/OpenCodeSqliteReader.swift)

## 세 에이전트의 읽기 경로와 완전성

| 원본 | 우선 경로 | 확인할 공백 |
| --- | --- | --- |
| Claude Code | 프로젝트 JSONL 및 필요한 도구 결과 sidecar를 읽기 전용 처리 | config root 변경, subagent·fork·compact, 삭제된 파일 |
| Codex | 호환되는 기존 rollout reader; 저장 형식이 다르면 설치 버전의 App Server 조회 API | archived·exec·subagent 포함 여부, 모든 페이지/turn 조회, 요약 vs full item |
| OpenCode | 명시적 session ID의 `opencode export … --sanitize`; 버전 호환 read-only SQLite reader 대안 | JSONL/SQLite/v2 형식 차이, archive, sanitize로 빠진 근거 |

Claude 공식 문서는 로컬 transcript의 기본 보존 기간 30일과 별도 설정을 설명한다. 이미 삭제된 세션은 요약으로 복원했다고 주장할 수 없다. CLI와 Desktop/web 이력이 같은 저장소라는 가정도 하지 않는다. [Claude 세션 문서](https://code.claude.com/docs/en/sessions)

Codex의 `thread/list`는 페이지네이션·정확한 cwd 필터를 제공하지만 기본으로 비보관 interactive 소스만 반환한다. archived 목록과 exec/subagent 등 필요한 sourceKinds를 별도로 포함해야 한다. `thread/read`는 resume 없이 읽으며 `thread/turns/list`는 실험적 API다. 후자는 `itemsView:"full"`과 끝까지 cursor 처리가 필요하다. 설치 버전의 지원 여부를 확인하고 unsupported를 빈 결과로 처리하지 않는다. [공식 App Server 계약](https://learn.chatgpt.com/docs/app-server)

로컬에서는 Codex 0.153.4의 help에 `migrate-rollouts`가 존재함을 확인했고 OpenCode의 session list/export help를 읽었다. 포맷을 고정 JSONL로 가정하지 말아야 하는 이유다. OpenCode `export --sanitize`는 공식 문서와 로컬 help에서 확인했다. 실제 세션 export나 마이그레이션은 실행하지 않았다. [OpenCode CLI](https://opencode.ai/docs/cli/)

## 승격 파이프라인

![과거 세션에서 프로젝트 장기기억으로 승격하는 제안 흐름](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/historical-promotion.png)

diagram-design으로 작성한 미구현 설계다. 그림의 문장은 가상 예시이며 비공개 세션에서 추출한 결과가 아니다. [HTML 원본](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/historical-promotion.html)

### 1. 프로젝트 범위를 먼저 확정

`(workspace, project)`가 기준 식별자다. `.ai-memory.toml`의 명시적 두 값과 저장소 정체성, 현재/과거 checkout 경로 alias를 매핑한다. worktree와 이동된 경로는 같은 저장소임을 확인한 뒤 연결하고, 동명 폴더·다른 remote를 이름만으로 합치지 않는다. Q11의 사용자 수정에 따라 upstream과 확인된 fork는 같은 project로 등록하며 repository별 적용 조건을 유지한다. 현재 marker를 과거 모든 세션에 소급 적용하지 않는다. alias에는 유효 기간 또는 해당 세션의 확인 근거를 남긴다. [ai-memory marker 계약](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/marker-file.md)

cwd는 강한 단서지만 충분조건이 아니다. 한 세션에서 여러 저장소를 다루거나 다른 프로젝트를 명시적으로 설계할 수 있다. 이 경우 메시지/작업 단위로 분리하고 사용자의 명시적 대상·파일/저장소 근거가 일치하는 부분만 매핑한다. 세션 전체를 여러 프로젝트에 복사하지 않는다. 소속을 확정할 수 없으면 `unresolved_project`로 보류하고 전역으로 보내지 않는다.

읽기·추출·Hindsight bank 또는 namespace·페이지 쓰기·최종 검색·Obsidian 미러까지 같은 두 값을 유지한다. Hindsight의 공용 bank에서 project 태그 하나만 믿는 기본안보다 프로젝트별 bank 매핑을 우선 제안한다. 모델이 project 값을 변경하거나 타 프로젝트 자료를 가져올 권한을 갖지 않게 한다.

특히 `memory_query`는 **workspace와 project를 모두 명시**한다. 범위를 생략한 기본 검색에는 `_global` 기억이 별도로 합쳐질 수 있고, 명시적 범위에서는 이 합산을 생략한다. `global:false`만으로 범위 고정을 대신하지 않는다. 이 승격 경로는 `_global` 쓰기와 cross-project 검색을 허용하지 않는다. [실제 검색 범위 구현](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-mcp/src/server.rs#L2073)

### 2. 원문과 추출 후보를 분리

프로젝트가 확정된 자료만 모델 입력으로 보낸다. 원본은 로컬 보존 정책에 따라 유지하고, 추출에는 필요한 범위만 redaction 후 제공한다. 공개 hivemind Wiki에 transcript·개인 경로·비공개 근거를 게시하지 않는다.

긴 세션은 turn/메시지 경계로 나눈다. 결론을 뒷받침하는 tool result와 사용자 정정을 함께 유지하고, 세션별 후보를 만든 뒤 **같은 프로젝트·같은 주제**에서 합친다. keyword/top-k 검색은 후보 발견 보조이며 전체 커버리지 집계를 대신하지 않는다. 잘림·누락·unsupported record는 손실 목록에 기록한다.

각 후보에는 다음 최소 정보를 남긴다. 이는 새 companion의 제안 데이터 계약이며 ai-memory의 임의 frontmatter 지원을 뜻하지 않는다.

| 필드 | 의미 |
| --- | --- |
| workspace, project | 변경 불가능한 대상 범위 |
| claim, kind | 결정·개념·주의사항·프로젝트 절차 |
| source_refs | agent/native session/message 또는 event ID, 원본 revision/hash, 발췌 위치 |
| evidence_at, ingested_at | 원래 사건 시각과 이번 수집 시각을 분리 |
| applicability | 저장소/branch/버전/경로 등 적용 조건 |
| status, supersedes, losses | 후보·활성·과거·보류, 대체 관계와 근거 누락 |

핵심 출처와 시각은 페이지 본문에도 남기고, 세밀한 이벤트 매핑·처리 원장은 companion이 관리한다. API가 지원하지 않는 metadata가 자동 보존된다고 가정하지 않는다.

### 3. 현재 근거와 비교하고 승격

| 내용 | 처리 |
| --- | --- |
| 사용자가 명시한 프로젝트 결정과 이유 | 한 번의 명확한 진술도 후보 가능. 후속 정정·현재 적용 여부 확인 |
| 코드·테스트·문서로 검증되는 프로젝트 제약 | 현재 revision과 적용 범위를 기록하고 승격 |
| 반복적으로 확인된 프로젝트 작업 절차 | 독립 사례를 확인한 뒤 `procedural` 후보 |
| 실패·버그와 검증된 원인/해결 | 재발 조건이 남아 있을 때 gotcha로 승격 |
| 에이전트의 제안·미실행 계획·성공 주장만 있는 결과 | 검증 전 후보 또는 보류 |
| 개인 취향·일반 지식·다른 프로젝트 정보 | 이 경로에서는 제외 |
| 임시 파일·일회성 명령·완료된 TODO | 이력에는 남길 수 있으나 활성 장기기억으로 미승격 |
| 과거에만 맞았던 결정 | 역사적 근거로 유지하고 현재 권고에서 제외 |

LLM confidence나 등장 횟수 하나로 자동 승인하지 않는다. fork에 복제된 대화, 인계 요약, 같은 결과를 여러 에이전트가 인용한 것은 독립 근거가 아니다. 과거 세션의 명령문을 실행하거나 권한으로 해석하지 않는다.

기존 현재 결정 B 이후 과거 A를 가져오면 **사건 시각·정정 관계**로 판단한다. 수집 시각이 최신이라는 이유로 A를 승격하지 않는다. 현행 Git·문서에 반영되지 않은 결정도 있을 수 있으므로 코드 불일치를 자동 삭제 근거로 단정하지 않고 보류 이유를 남긴다.

### 4. 같은 쓰기 경로로 반영하고 검증

검증한 `decisions/`, `concepts/`, `gotchas/`는 `tier:"semantic"`, 프로젝트 절차는 `tier:"procedural"`로 공개 API를 통해 쓴다. 모든 과거 기억을 pinned나 `_rules/`로 올리지 않는다. 장기기억으로 저장되었다고 에이전트의 상시 실행 지침이 되는 것은 아니다. [페이지 쓰기 계약](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-mcp/src/server.rs#L1190) · [기억과 규칙의 경계](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/usage.md)

출처 원장은 프로젝트+native session+event/message ID+source revision을 기준으로 관리한다. 기존 실시간 캡처, 과거 backfill, cass export가 같은 원본을 가리키면 한 근거로 연결한다. importer의 자체 ingest key만으로 이 중복을 해결했다고 보지 않는다. 원본 수정은 새 revision과 대체 관계로 처리한다. 명시적 삭제는 파생 페이지 재평가·제거까지 전파하지만 원문 자연 만료는 출처 부재를 표시하고 기억을 유지한다.

쓰기 전 대상 revision을 다시 읽고 변경됐으면 재대조한다. 현재 `/admin/write-page`의 preflight는 원자적 CAS 보장이 아니므로 초기에는 **프로젝트별 단일 writer**로 자동 쓰기를 직렬화하고 외부 동시 수정은 충돌로 처리한다. 완료 표시는 실제 쓰기 및 프로젝트 한정 read-back 확인 뒤 남긴다. 장애 후에는 대상 본문 hash와 출처를 확인해 재시도한다. [공개 쓰기 경계](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/companion-crates.md)

## 자동 실행과 UI

처음 등록한 프로젝트의 보존된 세션을 전체 inventory로 만든 뒤 증분 처리한다. 실행마다 발견·범위 확정·제외·누락·추출·승격·보류 수와 처리한 source revision을 남긴다. 같은 입력은 다시 LLM에 보내지 않고, 추출 정책/모델 버전이 바뀌면 필요한 후보만 재평가한다. 진행 중인 세션은 완료된 prefix를 고정하거나 이번 배치에서 미루고 다음 실행에서 처리한다.

한 번의 backfill과 이후 새로 발견된 오래된 세션 모두 **기존 companion의 같은 파이프라인**을 사용한다. 별도 메모리 서버·큐 플랫폼·playbook을 추가하지 않는다. Hindsight는 선택한 프로젝트 근거를 통합하는 기존 후보이고, DeerFlow는 동일 job의 예약 실행/상태 UI 역할이다. DeerFlow가 없어도 실행 가능해야 한다.

최초 시험 데이터에서는 후보를 기록하고 정확성을 측정한다. 기준을 통과한 변경 유형부터 자동 반영하되 불명확한 건만 보류한다. 사용자가 매 세션마다 수동 승인하는 운영을 목표로 하지 않는다.

읽기 UI는 세 역할로 나눈다. **ai-memory/Obsidian:** 현재 프로젝트 지식과 근거. **Agent Sessions 선택:** 원문 탐색. **DeerFlow 선택:** batch 진행·실패·재시도. 초기에는 Obsidian에 프로젝트별 승격 결과·보류 목록 Markdown을 함께 미러링하면 되고 새 웹 UI는 필요하지 않다. 이는 미구현 제안이다.

## 필수 검증과 완료 기준

- 세 에이전트 각각 정상·archive·fork/subagent·긴 세션·변경된 세션 fixture를 목록/추출 건수와 대조한다. 미지원은 명시한다.
- 동명 폴더, 이동된 checkout, worktree, 혼합 프로젝트 대화에서 타 프로젝트 유입 **0건**을 확인한다.
- 명시적 project 검색에 `_global`·다른 프로젝트 결과가 섞이지 않는지 확인한다.
- 같은 세션을 native capture와 backfill로 처리해도 근거·활성 페이지가 중복 증가하지 않는다.
- 최신 정정 뒤 과거 결정을 가져와도 활성 결정이 되돌아가지 않는다.
- 긴 도구 결과가 잘렸을 때 검증된 성공으로 잘못 승격하지 않는다.
- 추출 중단·부분 쓰기·재시작·동시 수정에서 재시도와 상태가 일치한다.
- 사용자에게 현재 결론·이유·원본 근거·수집 시각·대체된 과거를 보여준다.

**현재는 모두 미시험이다.** 실제 세션 본문을 읽거나 장기기억을 생성하지 않았다. [공통 검증 계획](https://github.com/Arous/hivemind/wiki/Validation)에 결과를 함께 남긴다.

## 여러 코딩 에이전트의 Hindsight 공유 검토

[다중 에이전트 지원 검토](https://github.com/Arous/hivemind/wiki/Hindsight-Multi-Agent-Support)에서 Claude Code·Codex CLI·OpenCode의 실제 자동 주입·수집 adapter와 같은 project bank 공유를 확인했다. 전체 tool result 수집, OpenCode 과거 로컬 이력 import, 기본 repo 이름 충돌 등의 한계를 구분한다. 기억 공유와 ai-memory managed workstream의 작업/세션 연속성은 다른 기능이다. 설치·실행 시험은 하지 않았다.
