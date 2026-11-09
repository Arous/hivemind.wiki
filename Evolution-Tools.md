# 지식 갱신과 절차 학습 후보

> **현재 상태(2026-09-09): Hindsight 단독 채택.** 이 페이지의 이전 후보·융합 비교는 선택 근거와 이력이다. 현재 구현 기준은 [상세 설계](https://github.com/Arous/hivemind/wiki/Final-Design)와 [ADR-0006](https://github.com/Arous/hivemind/wiki/ADR-0006-Hindsight-Only)다.


기준일: **2026-09-09** · 모든 판단은 이 세션의 문서·소스 조사에 기반하며 런타임 시험은 하지 않았다.
Hindsight는 추천이고 ECC는 선택적 후보다. 아래 도구 중 ai-memory 보완재로 배포한 것은 없다.

## 최종 설계의 선택 절차

Q16에서 Hindsight 융합과 세계 사실·경험·관찰·정신모델 활용을 채택했다. Q17에서 공식 reset·공개 API 재게시와 전체 Git 이력 초기화·일시 중단을 수용했다. 역할·검색 계약은 상세 설계 중이며 설치·실행하지 않았다. [결정과 융합안](https://github.com/Arous/hivemind/wiki/Engine-and-Deletion-Decisions).

## 주요 후보 빠른 비교

별 수는 2026-09-09 조회 스냅샷이다. 비교 기준은 ai-memory를 유지하면서 부족한 갱신 기능을 보완하는 데 드는 작업이다. 자세한 근거는 아래 각 도구 항목과 [전체 별 수 기록](https://github.com/Arous/hivemind/wiki/Research-Log)에 있다.

| 후보 | Stars | 자동으로 발전시키는 대상 | ai-memory와 조합할 때의 판단 |
| --- | ---: | --- | --- |
| [ECC](https://github.com/affaan-m/ECC) | 253,959 | 반복 작업의 instinct·절차 | 선택적 CLv2. Claude 중심 관찰이며 세 에이전트 동등 지원 아님 |
| [Hermes](https://github.com/NousResearch/hermes-agent) | 243,343 | 자체 에이전트의 기억·스킬 | 전체 런타임 도입 부담이 큼 |
| [DeerFlow](https://github.com/bytedance/deer-flow) | 82,099 | 예약 실행·검토, 사용자 프로필 기억 | 선택적 실행 UI. DeerMem의 프로젝트 추출 범위가 요구와 다름 |
| [Mem0](https://github.com/mem0ai/mem0) | 64,913 | 현재 OSS v3는 자동 추가 | 자동 수정·삭제 요구에는 별도 판단기가 필요 |
| [OpenViking](https://github.com/volcengine/OpenViking) | 36,051 | 세션에서 기억 생성·수정·삭제 | 세 에이전트 지원은 구체적이나 두 번째 플랫폼 |
| [Graphiti](https://github.com/getzep/graphiti) | 30,698 | 시간에 따른 사실 관계 | 그래프 DB와 현재 지식 페이지 작성이 추가 과제 |
| [Cognee](https://github.com/topoteretes/cognee) | 30,590 | 세션의 지속할 교훈 | 추출 호출·연결과 정본 페이지 관리 필요 |
| [Supermemory](https://github.com/supermemoryai/supermemory) | 29,297 | 사실 관계·최신성·만료 | Local 운영 부담을 줄일 대안. 페이지 반영은 별도 |
| [Hindsight](https://github.com/vectorize-io/hindsight) | 23,244 | 근거 기반 관찰·Knowledge Pages | 읽기 좋은 현재 지식 유지에 우선 추천. 연결·검증 필요 |
| [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) | 14,740 | Markdown 위키의 정리·수정 절차 | 선별된 upkeep 스킬 참고. 무인 실행 스케줄러는 별도 |
| [memU](https://github.com/NevaMind-AI/memU) | 14,393 | 안정적 기억의 병합·갱신 | 자체 저장소와 삭제 전파 한계 |
| [MemOS](https://github.com/MemTensor/MemOS) | 11,231 | 피드백에 따른 정책·스킬 수명주기 | 현재 대상 런타임과 통합 범위가 다름 |

## Hindsight: 현재 지식 갱신의 우선 추천

`retain`은 비동기 백그라운드 통합을 유발하며, 근거를 가진 observation을 생성·갱신·중복 정리한다. PostgreSQL에서 근접 중복 조정의 기본 임계값은 0.97이며, 태그와 범위를 올바르게 설정해야 한다. 이 수치는 품질 점수가 아니다. [Observations](https://hindsight.vectorize.io/developer/observations)

원본 문서를 삭제하면 관련 observation을 무효화하고 다시 도출하는 경로가 있다. “삭제 엔진이 없다”는 설명은 부정확하다. [Observations](https://hindsight.vectorize.io/developer/observations)

Knowledge Pages는 이름과 질문으로 정의되고, 관련 observation이 바뀌면 증분 갱신된다. 다른 생성 페이지를 읽지 않는 제약으로 생성물 피드백을 제한한다. Markdown 트리, API bundle, 파일시스템 mount와 웹 control plane을 제공한다. [Knowledge Pages](https://hindsight.vectorize.io/developer/knowledge-pages) · [API](https://hindsight.vectorize.io/developer/api/knowledge-pages)

정확한 검증 공백은 Knowledge Pages의 `is_stale`이 새 쓰기는 감지하지만 삭제는 감지하지 않는다는 점이다. 원본 삭제 엔진과 페이지 stale 감지를 구분하여 삭제의 최종 전파를 시험해야 한다. [Knowledge Pages API](https://hindsight.vectorize.io/developer/api/knowledge-pages)

Claude/Codex/OpenCode 네이티브 통합이 있으나 제안 구성에서는 ai-memory 캡처와 중복 사용하지 않는다. macOS의 embedded PostgreSQL/pg0 경로나 Docker를 선택할 수 있고, 외부 또는 로컬 LLM을 쓸 수 있다. embedded여도 추가 런타임이다. [0.9.0 소개](https://hindsight.vectorize.io/blog/2026/08/06/hindsight-0-9-0) · [API 서버 README](https://github.com/vectorize-io/hindsight/blob/main/hindsight-api/README.md)

Obsidian 플러그인은 **베타**다. Obsidian에서 bank로 upsert/delete하는 단방향 흐름과 근거 기반 채팅을 제공하며, 대화 기억은 opt-in으로 기본 OFF다. 플러그인의 mental-model UX는 로드맵이고, 백엔드 Knowledge Pages는 이미 구현된 기능이다. [Obsidian 통합](https://hindsight.vectorize.io/sdks/integrations/obsidian)

ai-memory 네이티브 bridge는 확인하지 못했다. 추천은 기능 적합성 판단이며, 공급업체 벤치마크를 이 구성의 실행 보증으로 사용하지 않는다.

## ECC CLv2: 반복 절차가 있을 때 선택

검토한 SHA는 `5064474d4d762dc9640234a41617cccb79185cec`이다. CLv2는 프로젝트 범위의 confidence 기반 instinct를 다룬다. 프로젝트 식별은 remote/path hash를 이용하며 같은 ID에서 프로젝트 항목이 전역 항목을 우선한다. [CLv2 스킬](https://github.com/affaan-m/ECC/blob/main/skills/continuous-learning-v2/SKILL.md)

Observer는 기본 OFF다. 5분 간격·20개 observation 기준으로 Claude `haiku --print`를 백그라운드 호출한다. 프롬프트에는 최소 세 번 반복되는 패턴과 기존 instinct의 갱신 지침이 있다. [설정](https://github.com/affaan-m/ECC/blob/main/skills/continuous-learning-v2/config.json) · [Observer loop](https://github.com/affaan-m/ECC/blob/main/skills/continuous-learning-v2/agents/observer-loop.sh) · [Observer 지침](https://github.com/affaan-m/ECC/blob/main/skills/continuous-learning-v2/agents/observer.md)

예약 confidence decay는 설명되어 있지만 실행 observer/CLI에서 동작을 확인하지 못했다. 자동 감쇠를 보장하지 않는다. [CLv2 스킬](https://github.com/affaan-m/ECC/blob/main/skills/continuous-learning-v2/SKILL.md) · [Observer loop](https://github.com/affaan-m/ECC/blob/main/skills/continuous-learning-v2/agents/observer-loop.sh)

Claude는 Pre/PostTool 관찰과 SessionStart에서 confidence 0.7 이상 상위 여섯 개 주입 경로가 있다. Codex 네이티브 훅은 SessionStart이고 CLv2 도구 관찰은 아니다. OpenCode 이벤트는 있으나 `observe.sh` 연결은 없어 세 에이전트의 동등한 절차 학습으로 볼 수 없다. [SessionStart](https://github.com/affaan-m/ECC/blob/main/scripts/hooks/session-start.js) · [Codex 훅](https://github.com/affaan-m/ECC/blob/main/hooks/codex-hooks.json) · [OpenCode 플러그인](https://github.com/affaan-m/ECC/blob/main/.opencode/plugins/ecc-hooks.ts)

`/evolve`는 분석이고 `/evolve --generate`는 `evolved/` 산출물을 쓴다. 모든 에이전트에 자동 설치하지 않으며 `/promote`는 명시적 동작이다. 선택적 수동 설치가 가능하다. [Evolve](https://github.com/affaan-m/ECC/blob/main/commands/evolve.md) · [CLv2 스킬](https://github.com/affaan-m/ECC/blob/main/skills/continuous-learning-v2/SKILL.md)

memory-vault는 기반과 역할이 겹친다. ai-memory의 ECC 연구는 영감의 기록이며 네이티브 연결 증거가 아니다. [Memory vault 설계](https://github.com/affaan-m/ECC/blob/main/docs/design/ecc-memory-vault.md) · [ai-memory 연구](https://github.com/akitaonrails/ai-memory/blob/main/docs/research-ecc.md)

## 다른 기억 엔진

### Supermemory Local

그래프에서 updates/extends/derives 관계와 `isLatest`, dreaming, expiry를 다룬다. [Graph memory](https://supermemory.ai/docs/concepts/graph-memory) · [Memory operations](https://supermemory.ai/docs/recall/memory-operations)

Local은 Apple Silicon/Intel Mac에서 embedded graph와 로컬 임베딩을 사용하고 Ollama 또는 외부 LLM을 선택한다. Docker나 별도 DB가 필요 없는 운영 경로다. 다만 hosted dashboard/MCP와 동등하지 않으며, ai-memory bridge와 읽기 좋은 페이지는 별도 과제다. [개요](https://supermemory.ai/docs/self-hosting/overview) · [빠른 시작](https://supermemory.ai/docs/self-hosting/quickstart) · [Local과 Enterprise](https://supermemory.ai/docs/self-hosting/local-vs-enterprise)

읽기 좋은 합성 페이지보다 운영 무게를 우선하면 대안으로 검토할 수 있다.

### Mem0

**정정:** 현재 OSS v3의 자동 `add()`는 ADD-only이며 자동 UPDATE/DELETE를 수행하지 않는다. 수동 update/delete는 있고 graph는 Platform 전용이다. 예전 문헌의 자동 수정 설명을 현재 OSS에 적용하면 안 된다. [OSS v2→v3 마이그레이션](https://docs.mem0.ai/migration/oss-v2-to-v3)

### Cognee

`improve(session_ids)`는 curator/writer를 통해 근거 기반의 지속할 교훈을 정리하고 일회성·이미 알려진 내용을 거른다. 모든 위키의 자동 정정 기능은 아니다. [Improve](https://docs.cognee.ai/core-concepts/main-operations/improve)

선택 기능인 `functional_relationships`의 시간 기반 단일 값 해결은 최신 `updated_at`을 사용한다. 임의의 진실 판정과 같지 않으며 entity consolidation도 별도 파이프라인이다. [모순 해결 작업](https://github.com/topoteretes/cognee/blob/main/cognee/tasks/graph/resolve_temporal_contradictions.py) · [시간 충돌 해결](https://github.com/topoteretes/cognee/blob/main/cognee/modules/graph/utils/temporal_conflict_resolver.py)

### Graphiti

시간에 따른 사실 대체와 entity/edge 중복 정리를 다루며, 유효·무효 시각과 세계 시각·시스템 시각을 구분한다. Neo4j/FalkorDB 같은 그래프 DB를 쓰며 Markdown 정본 작성기는 아니다. [공식 소개](https://www.getzep.com/platform/graphiti/) · [Edge 관리](https://github.com/getzep/graphiti/blob/main/graphiti_core/utils/maintenance/edge_operations.py)

### OpenViking

세 에이전트의 네이티브 플러그인과 비동기 commit 추출의 add/update/delete 경로가 있다. 덮어쓰기 전 기존 내용을 읽어야 하며 updater는 버전·인덱스를 관리하고 `memory_diff.json`으로 전후 감사를 남긴다. [Codex 플러그인](https://github.com/volcengine/OpenViking/blob/main/examples/codex-memory-plugin/README.md) · [OpenCode 플러그인](https://github.com/volcengine/OpenViking/blob/main/examples/opencode-plugin/README.md) · [추출 루프](https://github.com/volcengine/OpenViking/blob/main/openviking/session/memory/extract_loop.py) · [Updater](https://github.com/volcengine/OpenViking/blob/main/openviking/session/memory/memory_updater.py)

Git remote를 peer 식별에 쓰지만 actor 범위를 제한하지 않으면 넓은 recall에 다른 프로젝트가 포함될 수 있다. Web Studio도 제공한다. 작은 보완재보다는 전체 대체 또는 두 번째 기억 런타임·DB에 가깝다. [세션 API](https://github.com/volcengine/OpenViking/blob/main/docs/en/api/05-sessions.md) · [Agent evolution](https://github.com/volcengine/OpenViking/blob/main/docs/en/api/19-agent-evolution.md) · [Web Studio](https://github.com/volcengine/OpenViking/tree/main/web-studio)

### Hermes Agent

전체 에이전트 런타임이다. 용량 제한이 있는 `MEMORY.md`/`USER.md`에서 add/replace/remove와 백그라운드 review를 제공하며, 용량 압축은 에이전트가 수행한다. [메모리](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/memory.md)

Skill curator는 active/stale/archive를 기본 30/90일로 구분하며 7일 주기·2시간 idle 조건이 있다. LLM consolidation은 기본 OFF이고 전체 sweep은 문서상 50–100 API 호출이다. 관리 대상은 Hermes 스킬 라이브러리이며 ai-memory DB가 아니다. [Curator 문서](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/curator.md) · [구현](https://github.com/NousResearch/hermes-agent/blob/main/agent/curator.py)

### memU

현재 sidecar/wiki는 예약된 prepare→agent edit→commit 흐름이며 로컬 SQLite/cloud를 다룬다. 안정적인 사실에 no-op/merge/new를 적용하고 Claude/Codex 네이티브 경로가 있다. OpenCode는 전용 통합이 아닌 generic JSONL이다. [Bridge 지침](https://github.com/NevaMind-AI/memU/blob/main/src/memu/hosts/bridging/instructions.py) · [Manifest](https://github.com/NevaMind-AI/memU/blob/main/src/memu/hosts/bridging/manifest.py)

`diff_tracked`가 삭제를 제외하고 removal API가 없어 지식 폐기 경로는 불완전하다. [Lifecycle](https://github.com/NevaMind-AI/memU/blob/main/src/memu/app/memorize/lifecycle.py)

### MemOS

L1 traces, L2 policies, L3 world model에서 skills로 이어지고 근거·검증·피드백을 통해 candidate/active/archived 신뢰도 수명주기를 다룬다. 네이티브 대상은 Hermes/OpenClaw/DeepSeekHarness로, 요청한 세 에이전트와 같지 않다. [로컬 스킬 안내](https://github.com/MemTensor/MemOS/blob/main/apps/memos-local-plugin/core/skill/README.md)

로컬 SQLite viewer와 더 큰 graph/vector DB 전체 서비스 구성을 구분해야 한다. verifier가 있다는 사실은 의미적 진실을 보장하지 않는다. [Lifecycle](https://github.com/MemTensor/MemOS/blob/main/apps/memos-local-plugin/core/skill/lifecycle.ts) · [저장소](https://github.com/MemTensor/MemOS)

### Letta

현재 저장소 안내에서 V1은 은퇴·미지원 상태이고 현재 경로는 letta-code 런타임이다. 예전 sleeptime/V1 설명을 지금의 작은 추가 도구로 추천하지 않는다. [저장소](https://github.com/letta-ai/letta)

## Markdown과 캡처에 가까운 후보

### claude-obsidian

Markdown wiki ingest/upkeep, provenance, 충돌 관리, lint, 작업 로그 접기, think를 제공한다. expected hash·lock·atomic write·rollback으로 트랜잭션 편집을 다룬다. 일반적인 자율 transcript 캡처나 scheduler는 아니다. 일부 스킬을 별도 큐레이터에 적용할 수 있다. [Wiki ingest](https://github.com/AgriciDaniel/claude-obsidian/blob/main/skills/wiki-ingest/SKILL.md) · [Think](https://github.com/AgriciDaniel/claude-obsidian/blob/main/skills/think/SKILL.md)

### Basic Memory

Markdown·Obsidian·MCP와 공식 Claude/Codex 플러그인을 제공한다. SessionStart/PreCompact 캡처 로그가 자동으로 정제된 지식이 되는 것은 아니며 Stop은 legacy no-op이다. OpenCode는 일반 MCP이고 네이티브 캡처는 입증되지 않았다. [Obsidian](https://docs.basicmemory.com/integrations/obsidian) · [Harness capture](https://docs.basicmemory.com/integrations/harness-capture)

### claude-mem

현재 README는 Grok Mem으로 리브랜딩되어 있으나 패키지 이름은 유지된다. 자동 observation·압축·재주입·SQLite·웹 viewer를 제공한다. 현재 Codex 네이티브 훅이 있으므로 과거 watcher-only 설명은 폐기한다. [저장소](https://github.com/thedotmack/claude-mem) · [Codex 설치기](https://github.com/thedotmack/claude-mem/blob/main/src/services/integrations/CodexCliInstaller.ts)

OpenCode는 부분 지원이다. 출력이 1,000자로 잘리고 fallback 프로젝트가 `opencode`이며 search URL에 프로젝트 범위가 없다. 설치기는 전역 AGENTS.md를 쓰고 동적 세션별 주입은 확인하지 못했다. [OpenCode 플러그인](https://github.com/thedotmack/claude-mem/blob/main/src/integrations/opencode-plugin/index.ts) · [설치기](https://github.com/thedotmack/claude-mem/blob/main/src/services/integrations/OpenCodeInstaller.ts)

## 얕게 검토한 후보

아래 후보는 심층 소스 검토와 같은 확신 수준으로 비교하지 않는다.

| 후보 | 확인한 범위 | 이번 분류 |
| --- | --- | --- |
| [gbrain](https://github.com/garrytan/gbrain) | 검색·정본·기억·공유 경계 공식 문서 재검토: [2026-11-09 조사](https://github.com/Arous/hivemind/wiki/Baseline-Tools#gbrain-2026-11-09-공개-자료-재조사) | 별도 개인·공유 brain 후보. 실행·프로젝트 격리·삭제·운영 검증은 하지 않았으며 Hindsight 단독 결정을 바꾸지 않음 |
| [LangMem](https://github.com/langchain-ai/langmem) | SDK와 백그라운드 기본 구성 요소 | 바로 쓰는 플러그인 아님 |
| [Paperthin](https://github.com/LilMGenius/paperthin) | ssotize/shower/factchk 스킬 패턴 | 기억 런타임 아님 |
| [obsidian-skills](https://github.com/kepano/obsidian-skills) | 형식·CLI 도구 | 자동 지식 합성 아님 |
| [ReMe](https://github.com/agentscope-ai/ReMe) | 메타데이터만 확인 | 상세 평가 보류 |
| [open-second-brain](https://github.com/itechmeat/open-second-brain) | 메타데이터만 확인 | 상세 평가 보류 |

이름과 별 수만으로 통합 가능성이나 품질을 인증하지 않는다. 별 수의 시점별 기록은 [조사 기록](https://github.com/Arous/hivemind/wiki/Research-Log)에 있다.

## DeerFlow: 선택적 실행·검토 계층

2026-09-09 main 소스를 검토했다. 예약 작업 UI와 MCP로 ai-memory 기반의 큐레이션 실행을 보완할 수 있다. 기본 DeerMem은 사용자 범위의 지속적 사실을 추출하며 프로젝트 한정 요약은 거부한다. 독립적인 프로젝트 지식 합성 엔진이나 Hindsight 대체재로 추천하지 않는다. 초기에는 내장 메모리를 끄고 companion에 제한된 MCP로 연결하는 제안이다. [상세 분석·설계·고정 SHA 출처](https://github.com/Arous/hivemind/wiki/DeerFlow-Integration)

## 과거 세션 승격 보완 기술

cass(1,119 stars)는 과거 세션 검색·내보내기, Agent Sessions(850)는 Mac 원문 탐색 UI 후보다. cm/cass-memory(435)는 이력 기반 규칙 추출 패턴을 제공하지만 새 규칙을 기본 global playbook에 쓰는 구현 때문에 프로젝트 한정 쓰기 경로로 그대로 채택하지 않는다. 별 수는 2026-09-09 조회값이며 설치·실행 시험은 하지 않았다. 기존 ai-memory 기능을 우선 재사용하는 안과 [고정 소스 근거](https://github.com/Arous/hivemind/wiki/Historical-Session-Promotion)를 함께 기록했다.

## 지속적 기억과 개발 자동화 관점의 비교

사용자가 지속적으로 갱신·영속화되는 기억을 기반으로 새 요구사항의 개발·검토 자동화를 구축하려는 최종 목적을 명시했다. ai-memory 자체의 자동 개선도 실제 지식 본문을 갱신하므로 저장 전용 도구로 제한해 비교하지 않는다. [단독·통합 장단점 분석](https://github.com/Arous/hivemind/wiki/Standalone-vs-Hindsight)을 추가했다. Q16 이력은 유지하고 Q18 역할 계약은 결정 전이다. 자동화 구현·merge·배포는 이번 작업 범위가 아니다.
