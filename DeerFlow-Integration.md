# DeerFlow 분석과 hivemind 통합 설계

> **현재 상태(2026-09-09): Hindsight 단독 채택.** 이 페이지의 이전 후보·융합 비교는 선택 근거와 이력이다. 현재 구현 기준은 [상세 설계](https://github.com/Arous/hivemind/wiki/Final-Design)와 [ADR-0006](https://github.com/Arous/hivemind/wiki/ADR-0006-Hindsight-Only)다.


기준일: **2026-09-09** · 상태: **소스 검토와 통합 제안, 미설치·미시험**

**통합은 가능하다. ai-memory를 기억의 기반으로 유지하고, DeerFlow는 예약 검토·연구 실행·작업 이력 UI가 필요할 때 선택적으로 추가하는 구성이 적합하다.** 메모리 자동 갱신만 필요하면 기존 연결 프로그램에 작은 예약 큐레이터를 두는 편이 단순하다. DeerFlow 전체 플랫폼을 필수 의존성으로 만들 이유는 아직 없다.

DeerMem을 Hindsight 대체재로 채택하지 않는다. 기본 자동 추출은 프로젝트 지식보다 사용자 프로필을 대상으로 하며, 프로젝트 범위·근거 보존·현재 지식 페이지 갱신이라는 요구와 차이가 크다. 이 판단은 Hindsight의 품질을 실행으로 입증했다는 뜻도 아니다.

## 최종 설계에서의 위치

Q1에서 DeerFlow는 첫 버전 범위에서 제외했다. 현재는 1인·여러 Ubuntu·중앙 companion·대화 검토이며 아래 통합안은 후속 선택지의 조사 기록이다. [최종 설계](https://github.com/Arous/hivemind/wiki/Final-Design)를 우선한다. DeerFlow를 도입할 때도 upstream/fork 같은 프로젝트와 중앙 쓰기·삭제 경계를 따라야 한다.

## 조사 스냅샷

| 항목 | 확인 내용 |
| --- | --- |
| 저장소 | [bytedance/deer-flow](https://github.com/bytedance/deer-flow) |
| Stars | 82,099 — 2026-09-09 GitHub REST 조회 |
| 검토 SHA | `05432f4b437fc5413008d571a4ac138668558418` |
| 버전 표기 | 해당 main의 backend manifest는 2.1.0. README의 2.0 브랜드와 구분하며 릴리스 태그로 간주하지 않음 |
| 범위 | Gateway·스케줄러·MCP·ACP·확장 계약·메모리 구현·UI·관련 테스트 소스 |
| 실행 검증 | 설치, 서비스 기동, 통합 코드 작성, 런타임 테스트 없음 |

[버전 manifest](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/pyproject.toml)

## 기존 구성에서 맡길 역할

![DeerFlow 선택적 실행 계층과 독립적인 기억 갱신 경로](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/deerflow-integration.png)

**제안 구성도**이며 배포 상태가 아니다. 실선은 기존 캡처 경로, 점선은 별도 연결·검증이 필요한 경로다. diagram-design으로 제작했다. [HTML 원본](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/deerflow-integration.html)

- Claude/Codex/OpenCode의 기존 캡처는 ai-memory가 담당한다.
- 독립적인 hivemind companion이 변경 전달·중복 제거·검증·공개 API 쓰기·미러 게시를 담당한다. 이 프로그램은 아직 없다.
- Hindsight는 관찰 통합과 현재 지식 갱신의 추천 후보로 유지한다.
- DeerFlow는 companion의 제한된 MCP 도구로 근거를 읽고, 예약 검토나 추가 조사를 수행하여 갱신 후보를 만든다.
- 현재 지식은 ai-memory와 Obsidian에서 읽고, 실행 상태·결과물·예약 작업은 DeerFlow UI에서 본다.

**DeerFlow 중단이 기본 캡처·전달·지식 갱신을 중단시키지 않도록 한다.** 정해진 데이터 복사와 재시도를 LLM 에이전트에게 맡기지 않는다. 원본 삭제·충돌 검증도 프롬프트가 아니라 연결 프로그램의 책임이다.

## 실제로 제공하는 통합 지점

| 기능 | 소스에서 확인한 내용 | hivemind에서의 의미 |
| --- | --- | --- |
| 실행 플랫폼 | LangGraph harness, FastAPI Gateway, Next.js UI, sandbox·subagent·산출물 | 연구와 검토를 실행하고 결과를 보는 플랫폼. 작은 메모리 플러그인보다 운영 구성 요소가 많음 |
| MCP | stdio, HTTP, SSE 서버 연결 | ai-memory/companion 도구 노출 가능. 연결만으로 자동 호출·갱신이 보장되지는 않음 |
| 예약 작업 | once/cron, 시간대, 일시정지·재개·즉시 실행·실행 이력 UI | 정기 검토에 이용 가능. scheduler 기본 OFF |
| 외부 확장 | 시작 시 로드하는 plugins, middleware, task lifecycle, Gateway service/router 등 | 심화 연동 지점은 존재하나 별도 패키지와 구현 필요 |
| 메모리 backend | 외부 classpath의 MemoryManager 사용 가능 | 나중에 DeerFlow 자체 세션의 캡처·주입이 필요할 때 검토 |
| ACP | 외부 ACP 에이전트를 별도 subprocess/session으로 실행 | 기존 터미널 세션을 이어받는 기능과 다름 |

근거: [런타임 구조](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/AGENTS.md) · [MCP client](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/mcp/client.py) · [예약 기본값](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/config/scheduler_config.py) · [예약 UI](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/frontend/src/app/workspace/scheduled-tasks/page.tsx) · [확장 구조](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/extensions/AGENTS.md) · [MemoryManager 계약](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/agents/memory/manager.py) · [ACP 실행 도구](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/tools/builtins/invoke_acp_agent_tool.py)

예약 작업은 기본 `fresh_thread_per_run`, 기본 동시 실행 상한 3이다. 생성 API는 `assistant_id="lead_agent"`를 사용한다. 별도 큐레이터 assistant를 선택할 수 있다고 가정하지 않는다. 예약 실행은 비대화형 일반 run 경로로 들어가며, 겹친 실행은 enqueue된다. lease가 있다는 사실만으로 외부 기억 쓰기가 exactly-once가 되지는 않는다. [예약 API](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/app/gateway/routers/scheduled_tasks.py) · [예약 실행 서비스](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/app/scheduler/service.py)

Task lifecycle의 `TaskInfo`에는 run/thread/agent 식별자가 있지만 전체 메시지·결과·project_id가 없다. stop callback 하나로 완전한 프로젝트 캡처가 되는 것은 아니다. callback은 영속 작업 큐의 대체도 아니다. 실제 데이터가 필요하면 middleware 또는 run 조회와 명시적 범위 매핑이 추가되어야 한다. [확장 공개 계약](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/extension-api/deerflow_extension_api/contracts.py)

## DeerMem이 자동 진화 요구를 충족하는 정도

### 프로젝트 지식과 기본 추출 범위가 다르다

기본값은 `memory.enabled=true`, `injection_enabled=true`, `mode=middleware`, `manager_class=deermem`이다. 저장은 사용자 공통 요약과 에이전트별 사실로 나뉘며, 계약에 독립적인 `project_id`가 없다. `thread_id`는 프로젝트 검색 범위를 대신하지 않는다. [메모리 기본값](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/config/memory_config.py) · [저장 범위](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/agents/memory/backends/deermem/deermem/core/paths.py)

자동 추출 게이트는 **user 범위·durable·descriptive 사실**만 허용한다. 프로젝트/스레드 한정 지식이나 일시적 지시·권한 부여는 장기 사실에서 제외한다. 테스트는 프로젝트 범위 요약의 거부도 확인한다. 이는 개인 프로필 메모리의 의도된 경계이며 hivemind의 프로젝트 결정 저장소와 다르다. 수동 CRUD로 사실을 넣어도 프로젝트 격리가 자동으로 추가되지는 않는다. [범위 게이트 테스트](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/tests/test_memory_scope_gate.py#L94)

Claude/Codex/OpenCode를 서로 다른 `agent_name`으로 매핑하면 사실 버킷도 분리된다. 공유 프로젝트 정체성과 어느 클라이언트에서 생긴 근거인지는 구분해서 모델링해야 한다.

### 캡처와 검색은 원본 보존·의미 검색을 대신하지 않는다

DeerMem은 사용자 메시지와 도구 호출 없는 AI 응답을 선별한다. 도구 실행 결과·호출 과정 등을 완전하게 저장하는 원본 transcript 저장소가 아니다. 추출 프롬프트에서는 1,000자를 넘는 메시지를 앞 500자와 뒤 500자로 줄인다. 긴 설계 설명의 중간 근거가 빠질 수 있다. [메시지 선별](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/agents/memory/backends/deermem/deermem/core/message_processing.py) · [잘림 검증 소스](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/tests/test_updater_truncation.py)

기본 검색은 SQLite FTS5/BM25와 substring fallback이다. 내부의 hybrid라는 이름을 벡터 의미 검색으로 해석하지 않는다. 한국어 표현을 바꾼 검색은 별도 검증이 필요하다. [검색 구현](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/agents/memory/backends/deermem/deermem/core/retrieval.py)

30초 debounce 큐는 프로세스 메모리에 있고, 요약 직전 `add_nowait`도 영속 저장 완료를 보장하지 않는다. 실패·강제 종료·재시작에서 원본 보존과 재시도를 보장하는 수집 계층의 대체로 삼지 않는다. [메모리 큐](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/agents/memory/backends/deermem/deermem/core/queue.py) · [요약 전 캡처](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/agents/middlewares/summarization_middleware.py)

### 정리 기능은 있지만 현재 지식 페이지 운영과 다르다

| 기능 | 실제 기본값·경계 |
| --- | --- |
| 사실 용량 | 에이전트 버킷당 100개, confidence 기준 축출 |
| 추출 confidence | 0.7 이상 |
| 노후화 검토 | ON, 기본 90일, 후보 3개부터 검토, 회당 최대 10개 삭제 |
| 병합 | OFF. 카테고리당 8개 이상부터 후보 |
| 자동 실행 계기 | 일반 메모리 추출 LLM 호출에 동승. 대화가 없어도 돌아가는 독립 정리 스케줄러가 아님 |
| 병합의 보존성 | 원래 사실을 삭제하고 병합 사실로 교체. 원문 대신 source ID 관계를 남기는 손실 있는 처리 |

[DeerMem 설정](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/agents/memory/backends/deermem/deermem/config.py) · [갱신 구현](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/agents/memory/backends/deermem/deermem/core/updater.py) · [병합 테스트 소스](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/tests/test_memory_consolidation.py)

따라서 “대화가 쌓일수록 자동 정리된다”와 “프로젝트의 현재 결정·이유·대체 관계가 신뢰성 있게 유지된다”를 동일시하지 않는다. DeerMem을 추가 실험하더라도 재생 가능한 파생 캐시로 한정하고, 그 삭제·병합을 ai-memory 원본에 그대로 전파하지 않는다.

## UI와 외부 에이전트의 경계

**DeerFlow 메모리 Settings는 ai-memory Markdown UI가 아니다.** `user`, `history`, `facts` 형태와 관리 API를 기대한다. 최소 MemoryManager의 `from_config`, `add`, `get_context`만 구현하면 대화 주입은 가능해도 관리 기능은 501이 될 수 있다. 프로젝트 선택 UI도 별도다. 기존 Obsidian 읽기 미러를 유지하는 편이 간단하다. [메모리 관리 API](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/app/gateway/routers/memory.py) · [메모리 UI](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/frontend/src/components/workspace/settings/memory-settings-page.tsx)

커스텀 backend는 `memory.manager_class: "hivemind.memory:Backend"`처럼 외부 classpath로 연결할 수 있지만, **이 이름의 구현은 현재 존재하지 않는다.** 네트워크 쓰기는 비동기 경계를 구현하고, 사용자·에이전트·스레드에서 프로젝트를 안전하게 결정해야 한다. `search`에는 thread_id도 없으므로 범위를 프롬프트에서 추측하면 안 된다. [MemoryManager 계약](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/agents/memory/manager.py)

ACP 예제에서 Claude/Codex는 각각 ACP adapter가 필요하다. 해당 CLI를 그대로 ACP 프로세스로 실행하는 구성이 아니다. 매 호출은 독립 작업 공간과 새 ACP 세션을 사용한다. 기존 저장소 checkout/worktree와 파일 전달은 추가 설정 사항이다. OpenCode 전용 연동은 이번 검토에서 입증하지 않았다. [ACP 설정 예제](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/config.example.yaml#L1717) · [ACP 실행 도구](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/tools/builtins/invoke_acp_agent_tool.py)

`auto_approve_permissions=false`는 대화형 승인 UI가 아니라 권한 요청 거부 동작이다. 무인 예약 작업에서 승인을 기다릴 것으로 예상하면 실패한다. 초기 MCP 검토에는 ACP가 필요하지 않으며 이 값을 켜는 제안을 하지 않는다. [ACP 권한 설정](https://github.com/bytedance/deer-flow/blob/05432f4b437fc5413008d571a4ac138668558418/backend/packages/harness/deerflow/config/acp_config.py)

## 가장 작은 통합안

아래는 **새로 구현할 계약과 검증 순서**다. 제공 제품의 기존 함수나 완료된 설정으로 읽지 않는다.

1. **범위:** 단일 사용자·hivemind 한 프로젝트로 검증한다. companion MCP 서버의 설정/인증에 프로젝트를 고정하고 프롬프트의 임의 project_id를 신뢰하지 않는다.
2. **연결:** DeerFlow는 companion HTTP MCP에만 붙인다. 제안 도구는 `list_changes`, `read_evidence`, `propose_update`, `get_job_status`다. 임의 저장소 파일 쓰기를 노출할 필요가 없다.
3. **중복과 충돌:** 원본 ID+revision을 멱등 키로 사용하고, 후보에 출처 ID·근거 시각·생성 여부·대상 페이지 expected revision을 넣는다. 충돌은 자동 격리하고 원본을 보존한다.
4. **반영:** 검증된 후보만 companion이 ai-memory 공개 쓰기 API로 반영한다. 생성 결과를 새로운 원본 근거로 재수집하지 않는다. Hindsight 갱신 결과와 DeerFlow 후보도 같은 쓰기 경계를 통과한다.
5. **운영:** 기존 companion의 처리 상태를 재사용한다. DeerFlow run DB는 작업 이력이며 지식 원본으로 쓰지 않는다. 새 큐 플랫폼이나 별도 UI는 만들지 않는다.

초기 설정 제안은 다음과 같다. 적용한 설정 파일이 아니다.

```yaml
memory:
  enabled: false
  injection_enabled: false
scheduler:
  enabled: false  # 수동 검증 후에만 활성화
```

수동 시나리오를 통과하면 scheduler를 켜고 동시 실행 상한 1, `fresh_thread_per_run`, `Asia/Seoul` 기준 매일 02:00 검토를 시작하는 안이다. 주기는 운영 비용에 맞춰 변경한다. 변경이 없는 실행은 읽기 확인 후 종료한다. 예약 run 자체의 최소 모델 호출 비용까지 0이라고 가정하지 않는다.

처음에는 결과를 보고만 하는 검증 단계로 정확성을 측정하고, 통과한 변경 유형부터 자동 반영한다. 매번 사용자가 수동 승인하는 운영을 목표로 삼지 않는다. 충돌·근거 부족은 자동 격리하고 UI에서 확인 가능하게 한다.

## 대안 선택

| 선택 | 선택할 때 | 추가 비용·공백 |
| --- | --- | --- |
| ai-memory + 작은 예약 큐레이터 | 자동 기억 갱신만 필요 | 의미적 충돌·삭제 처리는 직접 설계 |
| ai-memory + Hindsight + companion | 근거 통합과 현재 지식 갱신이 핵심 | 기존 추천안, 연결·품질 검증 필요 |
| 위 구성 + 선택적 DeerFlow | 예약 연구·실행 추적·산출물 UI도 실제로 필요 | Gateway·UI·sandbox 등 플랫폼 운영 추가 |
| DeerMem으로 Hindsight 교체 | 현재 추천하지 않음 | 프로젝트 추출 범위·검색·원본 보존·페이지 합성의 차이 |
| DeerFlow를 네 번째 작업 에이전트로 도입 | 자체 세션을 장기간 운영하기로 결정한 뒤 | custom MemoryManager·범위 매핑·UI 호환, ACP는 별도 검증 |

**이번 검토로 사용자 채택 상태를 바꾸지 않는다.** ai-memory만 기반 채택 상태이며, Hindsight와 DeerFlow는 추천/조건부 후보다.

## 구현 전에 통과해야 할 검증

- DeerFlow를 내려도 기존 세 에이전트의 캡처와 companion 처리가 계속된다.
- 동일 변경을 두 번 처리하거나 예약 실행을 재시도해도 한 번만 반영된다.
- 프로젝트 B를 요청하는 프롬프트로 프로젝트 A 서버 범위를 벗어날 수 없다.
- 현재 정정 B 이후 과거 A를 재생해도 B를 덮어쓰지 않는다.
- 삭제된 원본이 최종 페이지·미러까지 반영되고 생성물이 근거로 재유입되지 않는다.
- run 완료 직전 쓰기 실패·재시작에서 미반영 상태를 재처리할 수 있다.
- UI에서 검토 결과의 원본 근거와 실제 반영 revision을 확인한다.
- MemoryManager/ACP를 나중에 추가하면 기존 MCP 검증과 별개로 캡처·주입·권한·파일 경계를 시험한다.

모두 **미시험**이다. [전체 검증 계획](https://github.com/Arous/hivemind/wiki/Validation)과 함께 결과를 남긴다.

## 후속 요구: 과거 세션 backfill

[프로젝트 한정 과거 세션 승격](https://github.com/Arous/hivemind/wiki/Historical-Session-Promotion)을 같은 companion job으로 설계했다. DeerFlow는 선택적으로 이 job을 실행하고 진행·보류·실패를 보여준다. native 세션을 resume하거나 과거 명령을 재실행하지 않는다. 자체 DeerMem으로 프로젝트 지식을 추출하는 대안은 계속 추천하지 않는다.
