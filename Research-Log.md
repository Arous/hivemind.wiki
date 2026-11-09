# 조사 기록과 유지 규칙

기준일: **2026-09-09** · 상태: **상세 설계 재개·핵심 선택 미완료, 구현·런타임 시험 없음**

## 조사 범위와 근거 수준

이 기록은 프로젝트 기억과 자동 지식 갱신을 조사한 세션의 요구사항, 사실, 출처와 판단을 정리한 것이다.
초기 문서화 이후 DeerFlow의 메모리·예약 실행·MCP·ACP·UI 소스를 추가로 검토했다. 설치와 런타임 검증은 하지 않았다.
공식 문서·저장소 소스, README 수준 검토, 메타데이터만 본 후보를 구분한다.
로컬 vault는 읽기 전용으로 조사되었으며 비공개 원문은 공개 문서에 복사하지 않는다.

| 근거 | 기준 |
| --- | --- |
| ai-memory | v2.1.1, 2026-09-08 릴리스 |
| ECC | SHA `5064474d4d762dc9640234a41617cccb79185cec` |
| DeerFlow | SHA `05432f4b437fc5413008d571a4ac138668558418`, main manifest 2.1.0 |
| 별 수 | 2026-09-09 GitHub REST `stargazers_count` 조회 스냅샷 |
| 기타 문서·main 소스 | 조사 시점 내용, 이후 변경 가능 |
| 로컬 설치 스킬 | planning-with-files 3.12.1, 당시 upstream 3.17 계열과 차이 |
| 로컬 CLI | Codex 0.153.4 / OpenCode 1.18.20 / Claude 2.1.71 |
| 메모리 엔진 실행 | 미설치·미시험 |

버전 근거: [ai-memory 릴리스](https://github.com/akitaonrails/ai-memory/releases/tag/v2.1.1) · [ECC 검토 커밋](https://github.com/affaan-m/ECC/tree/5064474d4d762dc9640234a41617cccb79185cec) · [planning-with-files](https://github.com/othmanadi/planning-with-files)

## 조사와 결정의 흐름

1. 최초 다섯 후보에서 실행 계획, 원문 기억, 외부 문서, 지식 분류, 공통 기억 기반의 역할을 나눴다.
2. 사용자가 ai-memory를 기반으로 선택했다.
3. 현재 지식의 갱신과 높은 인기도의 보완 후보를 추가로 검토했다.
4. Hindsight를 추천하고 ECC 절차 학습을 선택지로 남겼다. 두 도구는 채택하거나 배포하지 않았다.
5. 로컬 dev vault의 관련 노트와 자동화 경계를 읽기 전용으로 살폈다.
6. 구성 제안과 검증 계획을 공개 hivemind 위키에 정리하고 두 도식을 추가했다.

## GitHub 인기도 스냅샷

다음 값은 **2026-09-09**에 조회한 REST `stargazers_count` 기록이다.
현재 실시간 수치나 품질 평가가 아니다. 기존 수치는 초기 조사 기록이며 DeerFlow는 추가 검토 시 조회했다.
저장소 링크는 후보의 1차 출처다. ai-memory·cass·Agent Sessions·cm은 과거 세션 추가 검토 때 측정했다. 그 밖의 최초 후보와 Basic Memory·claude-mem은 보존한 측정값이 없는 항목을 공란으로 남겼다.

| 저장소 | 별 수 |
| --- | ---: |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 253,959 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 243,343 |
| [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | 82,099 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | 64,913 |
| [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) | 48,038 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 36,051 |
| [getzep/graphiti](https://github.com/getzep/graphiti) | 30,698 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | 30,590 |
| [garrytan/gbrain](https://github.com/garrytan/gbrain) | 29,723 |
| [supermemoryai/supermemory](https://github.com/supermemoryai/supermemory) | 29,297 |
| [letta-ai/letta](https://github.com/letta-ai/letta) | 24,659 |
| [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight) | 23,244 |
| [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) | 14,740 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) | 14,393 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) | 11,231 |
| [agentscope-ai/ReMe](https://github.com/agentscope-ai/ReMe) | 3,434 |
| [langchain-ai/langmem](https://github.com/langchain-ai/langmem) | 1,652 |
| [LilMGenius/paperthin](https://github.com/LilMGenius/paperthin) | 1,087 |
| [itechmeat/open-second-brain](https://github.com/itechmeat/open-second-brain) | 395 |
| [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory) | 6,159 |
| [Dicklesworthstone/coding_agent_session_search](https://github.com/Dicklesworthstone/coding_agent_session_search) | 1,119 |
| [jazzyalex/agent-sessions](https://github.com/jazzyalex/agent-sessions) | 850 |
| [Dicklesworthstone/cass_memory_system](https://github.com/Dicklesworthstone/cass_memory_system) | 435 |
| [othmanadi/planning-with-files](https://github.com/othmanadi/planning-with-files) | — |
| [huggingface/funes](https://github.com/huggingface/funes) | — |
| [upstash/context7](https://github.com/upstash/context7) | — |
| [tsingyuai/growth-lab](https://github.com/tsingyuai/growth-lab) | — |
| [basicmachines-co/basic-memory](https://github.com/basicmachines-co/basic-memory) | — |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | — |

## 이후 설명에서 유지해야 할 정정

| 오래되었거나 과도한 해석 | 현재 기록 | 근거 |
| --- | --- | --- |
| ai-memory SQLite 전체는 파생 인덱스 | 인덱스 외 session·observation·handoff·인증/감사 등 DB 전용 상태 존재. 공식 DB backup/restore 필요 | [복구 범위](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/lifecycle-ops.md#L765) |
| Mem0 OSS는 add 시 자동 수정·삭제 | OSS v3 자동 add는 ADD-only, 수동 update/delete는 존재 | [마이그레이션](https://docs.mem0.ai/migration/oss-v2-to-v3) |
| Hindsight에 삭제 처리가 전혀 없음 | 관찰 삭제·재도출은 있고 페이지 stale 삭제 감지가 공백 | [관찰](https://hindsight.vectorize.io/developer/observations) · [페이지 API](https://hindsight.vectorize.io/developer/api/knowledge-pages) |
| Hindsight Knowledge Pages도 로드맵 | 백엔드는 구현, Obsidian mental-model UX가 로드맵 | [페이지](https://hindsight.vectorize.io/developer/knowledge-pages) · [플러그인](https://hindsight.vectorize.io/sdks/integrations/obsidian) |
| ai-memory 개선은 모두 기본 ON | 세션 통합·경험 추출은 opt-in OFF, 백그라운드 개선과 구분 | [개선 루프](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/auto-improvement-loop.md) · [경험](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/experience.md) |
| ai-memory는 모든 정본 페이지를 자동 수정 | 패치 대상은 `_rules/`·`procedures/` | [소스](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/crates/ai-memory-consolidate/src/auto_improve.rs#L939) |
| ECC는 세 에이전트에서 동일한 관찰 학습 | Claude 중심, Codex/OpenCode는 부분 지원 | [Codex 훅](https://github.com/affaan-m/ECC/blob/main/hooks/codex-hooks.json) · [OpenCode](https://github.com/affaan-m/ECC/blob/main/.opencode/plugins/ecc-hooks.ts) |
| claude-mem Codex는 watcher만 지원 | 현재 네이티브 Codex 훅 존재 | [Codex 설치기](https://github.com/thedotmack/claude-mem/blob/main/src/services/integrations/CodexCliInstaller.ts) |
| planning-with-files는 OpenCode 미지원 | 현재 upstream 통합 존재, 설치 버전·경로 주의 | [저장소](https://github.com/othmanadi/planning-with-files) |
| 과거 Letta sleeptime이 현재 소형 보완재 | V1 은퇴·미지원, 현재 letta-code 경로와 구분 | [저장소](https://github.com/letta-ai/letta) |

로컬 ECC 노트의 2026-08-26 별 수 243,371은 과거 기록이다. 이번 스냅샷의 253,959와 혼용하지 않는다.
로컬 생성 노트의 결론은 최신 공개 원본의 검토 내용을 덮어쓰는 근거로 쓰지 않는다.

## 미해결 사실과 운영 조건

- ai-memory–Hindsight 네이티브 bridge는 확인하지 못했으며 제안 연결은 미구현이다.
- Hindsight 원본 삭제가 최종 Knowledge Pages에 어떻게 반영되는지 실행 확인이 필요하다.
- ECC confidence decay의 실행 observer/CLI 동작은 검증되지 않았다.
- 한국어 recall, 프로젝트 격리, 에이전트 전환, 중복·실패 재시도는 시험하지 않았다.
- gbrain은 2026-11-09에 README 외 공식 검색·정본·기억·공유 경계 문서까지 재검토했다. ReMe와 open-second-brain은 당시 메타데이터만 봤다.
- 외부 전송 범위·여러 Ubuntu 공유·비용 상한 정책은 1차 설계 인터뷰에서 일부 확정했다. 2차 인터뷰에서 1인·중앙 Ubuntu 공유와 자동 반영·삭제 원칙도 확정했다. 3차에서 SSH·fork 공유·쓰기에 대한 경계·대화 검토·삭제/복구·품질 목표까지 합의했다. 엔진·제공자·비용 금액·실제 배포 값은 측정 후 결정한다.

## 변경 시 유지 규칙

이 주제의 조사·결정·구현이 바뀌는 작업에서는 완료 전에 영향받는 위키 페이지와 이 기록을 함께 갱신한다.
근거 날짜, 버전 또는 SHA를 남기고 기존 편집을 보존하며 force push를 하지 않는다.
폐기된 결론은 역사로 남기되 활성 추천에서 제거한다.
공개 위키를 문서의 원본으로 유지하고 메인 저장소에 같은 본문을 중복 관리하지 않는다.

메인 저장소에 [AGENTS.md](https://github.com/Arous/hivemind/blob/master/AGENTS.md)와 [CLAUDE.md](https://github.com/Arous/hivemind/blob/master/CLAUDE.md) 참조를 게시해 유지 규칙을 남겼다. 이번 조사가 시작된 로컬 작업 공간에도 이 주제에 한정한 Wiki 갱신 지침을 추가했다.
이 규칙은 에이전트가 관련 작업을 할 때 따르는 작업 흐름이며, 외부 변경을 상시 감시하는 자율 데몬이 아니다.
갱신 후 실제 페이지·목차·그림·출처 링크를 확인하고 게시 URL을 완료 보고에 남긴다.

## 변경 이력

| 날짜 | 변경 | 상태 |
| --- | --- | --- |
| 2026-09-09 | 조사 스냅샷, ai-memory 기반 결정, Hindsight 추천, 후보 비교, Obsidian 제안, 검증 계획을 7개 페이지와 사이드바로 작성 | 7개 페이지·사이드바·도식 2개 게시 |

문서 본문과 유지 지침 초안 작성은 설치된 Codex CLI의 `gpt-6-astra`, 추론 `low`에 위임했다. 내장 위임 도구의 세션 한도 때문에 CLI 경로를 사용했으며, 최종 검토·도식·게시를 이어서 수행했다.

### 2026-09-09: DeerFlow 통합 검토

[고정 소스](https://github.com/bytedance/deer-flow/tree/05432f4b437fc5413008d571a4ac138668558418)를 기준으로 메모리 구현과 관련 테스트, 예약 작업, 확장 계약, MCP, ACP, UI를 조사했다. 메모리 검토는 설치된 Codex CLI의 `gpt-6-astra`, 추론 `low`에 위임하고 통합 경로와 최종 문서를 함께 검토했다.

DeerFlow는 선택적 실행·검토 계층으로 제안한다. 기본 DeerMem은 프로젝트 한정 지식을 자동 추출에서 제외하며, 메모리 UI도 ai-memory용으로 바로 호환되지 않는다. Hindsight 교체나 사용자 채택으로 기록하지 않는다. 초기 메모리 OFF·companion MCP 연결과 독립적인 기본 갱신 경로를 설계했다.

[DeerFlow 통합 검토](https://github.com/Arous/hivemind/wiki/DeerFlow-Integration)와 diagram-design 도식 1개(HTML·PNG)를 추가하고 홈·결정·구성·후보·검증·목차를 함께 갱신했다. 소스 경로와 문서 링크, 도식 렌더링을 확인했다. 실제 설치·통합 구현·런타임 시험은 수행하지 않았다.

### 2026-09-09: 과거 세션의 프로젝트 장기기억 승격

사용자가 Claude/Codex/OpenCode의 과거 세션에서 중요한 기억을 추출하고 **프로젝트 단위로만** 승격하는 구조를 요청했다. [새 설계 페이지](https://github.com/Arous/hivemind/wiki/Historical-Session-Promotion)에 기존 ai-memory 기능, cass·cm·Agent Sessions, 원본 읽기 계약, 프로젝트 격리, 출처·시각·중복·충돌 처리와 자동 운영을 정리했다. diagram-design 도식 1개와 관련 홈·결정·구성·후보·검증·DeerFlow·목차를 갱신했다.

| 검토 소스 | 고정 SHA |
| --- | --- |
| ai-memory v2.1.1 | `f616c764baef85eb3a9d8743ba33832726fb7260` |
| cass | `c74277eba766dab14e37fd8414a65c614cdfbae9` |
| cm | `d339dbed0b15dc605340af4cb2bcf7c22e58da4a` |
| Agent Sessions | `da13918e464bff774b0c3a69400fb4b4ea2bba45` |

기억 승격은 공개 쓰기 API를 우선하고 전체 transcript replay는 선택적으로 제한한다. cm의 새 규칙 global 라우팅과 ai-memory 무범위 조회의 `_global` 합산을 프로젝트 한정 설계에서 제외했다. Codex의 기본 목록 필터와 실험적 페이지 조회, OpenCode sanitize export, Claude의 보존 공백도 기록했다.

ai-memory 기능 조사는 Codex CLI의 `gpt-6-astra`, 추론 `low`에 위임하고, 별도 도구 소스와 최종 설계를 함께 검토했다. 로컬에서는 CLI help만 확인했다. 실제 세션 본문 열람·export·추출·장기기억 생성·런타임 설치는 하지 않았다.

메인 저장소 AGENTS.md에도 과거 세션 승격의 프로젝트 한정 조건과 새 설계 참조를 추가했다. 문서 내부 링크와 고정 소스 경로, 도식 self-check·1200×800 렌더링을 확인했다. 공식 문서 두 곳은 일반 HEAD 요청이 403이어서 웹 조회 결과로 확인했다.


### 2026-09-09: 최종 설계 인터뷰 시작

Wiki 기준 커밋 `4fb27203474f8e88ae4b48b33bbcd86abd9dbd63`의 본문 9개와 목차를 검토하고 [최종 설계 검토 초안](https://github.com/Arous/hivemind/wiki/Final-Design), [용어집](https://github.com/Arous/hivemind/wiki/CONTEXT)을 작성했다. 페이지별 보완점, writer 경합, 보존 만료와 명시적 삭제, 적용 범위별 현재 지식, 조회 계약과 결정 트리를 기록했다. 기반·후보·DeerFlow 문서의 사실 검토는 보조 에이전트에 위임했다.

첫 라운드의 범위·외부 전송·사용자/기기·예산은 사용자 답변 대기다. 기존 ai-memory 채택과 프로젝트 한정 요구를 유지하며 새 도구 채택을 확정하지 않았다. Hindsight 공식 [페이지 API](https://hindsight.vectorize.io/developer/api/knowledge-pages)의 삭제 stale 공백과 태그 필터, [ai-memory v2.1.1 usage](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/usage.md)의 공개 경계는 문서로 재확인했다. 새 설치·구현·실제 세션 추출·런타임 검증은 하지 않았다. 도식은 기존 제안 구성을 유지하므로 수정하지 않았다.


### 2026-09-09: 최종 설계 1차 답변 반영

사용자가 전체 기억 흐름, 허용 프로젝트의 정제 발췌 외부 전송, 초기/월간 비용 상한 분리 정책에 동의했다. 단일 Mac 추천 대신 **여러 Ubuntu 공유**를 요구했다. 금액과 사용자 수, 중앙 서버 및 별도 서비스 운영 허용 여부는 답변에서 확정되지 않아 미정으로 남겼다. [최종 설계](https://github.com/Arous/hivemind/wiki/Final-Design)·요구사항·Home을 갱신하고 2차 질문을 기록했다. 기존 Mac 조사와 도식은 과거 제안이며 Ubuntu 배포 검증으로 해석하지 않는다. 이번 변경은 사용자 답변 기록이고 신규 제품 조사·구현·실행 시험은 없다.


### 2026-09-09: 최종 설계 2차 답변 반영

사용자가 Q5–Q9 추천에 동의했다. 본인 소유 여러 Ubuntu와 중앙 서버, 단절 중 수집·재전송 및 온라인 공유 검색, 근거가 명확한 신규 지식·명시적 정정의 자동 반영, 자연 만료와 명시적 삭제 구분을 확정했다. 추가 서비스 운영은 허용하되 Hindsight 채택과 비용 상한 금액은 비교·소규모 측정 뒤 정한다. 이는 측정을 이번에 실행하라는 요청이 아니다.

[설계 문서](https://github.com/Arous/hivemind/wiki/Final-Design)·요구사항·Home·용어집을 갱신하고 중앙화 절충을 [ADR-0001](https://github.com/Arous/hivemind/wiki/ADR-0001-Central-Memory)에 기록했다. Wiki 원본 원칙과 페이지 탐색을 위해 ADR은 Wiki 최상위 페이지에 둔다. 3차 질문에는 엔진 선택 관문, 접속·프로젝트 식별, 쓰기·검색, 사람 검토, 보존·복구, 품질 목표를 제안으로 남겼다. 도구 버전은 기존 조사 기준이며 신규 설치·코드 구현·실행 검증은 없다. 기존 구성도는 과거 추천 도식으로 유지하고 중앙 Ubuntu 도식은 구성 세부 확정 후 작성한다.


### 2026-09-09: 최종 설계 합의안 작성과 Q10–Q15 반영

사용자가 Q10·Q12–Q15 추천을 수용했고 Q11에서 **upstream의 fork도 같은 프로젝트**로 수정했다. 초기 fork 분리 추천은 폐기하고 repository·branch 적용 조건으로 분리하는 계약과 ADR-0003을 작성했다. 원문/현재 지식/명령 권한 구분, 중앙 단일 writer, 제한된 검색·본문 읽기, 삭제·복구 상태, 수치 품질 기준과 G0–G4 관문을 [최종 설계](https://github.com/Arous/hivemind/wiki/Final-Design)에 통합했다. 전체 문서의 마지막 확인 대기이며 런타임 구현 완료가 아니다.

[검토·인터뷰](https://github.com/Arous/hivemind/wiki/Design-Review-and-Interview)에 원래 9개 본문·목차 검토와 Q1–Q15를 보존했다. ADR-0002 단일 쓰기 경계, ADR-0003 fork 공유, 용어집을 갱신하고 관련 Home·요구사항·구성·과거 승격·기반·후보·DeerFlow·검증·목차를 일치시켰다. 중앙 Ubuntu 도식과 과거 승격 도식의 HTML/PNG를 함께 갱신하고 초기 아키텍처 도식은 연구 이력 이름으로 보존했다. 한국어는 기존 Pretendard/Apple SD Gothic Neo 폰트 스택으로 표시하며 HTML의 환경별 fallback과 달리 PNG는 고정 렌더다.

ai-memory v2.1.1 commit `f616c764baef85eb3a9d8743ba33832726fb7260`를 보조 에이전트가 읽기 전용 재검토했다. native spool 제한(실패 8회·7일·10,000개), session ID namespace 공백, compaction/수동 쓰기 경로, raw token 쓰기 권한·상태/branch 검색 필터 부재를 확인했다. 고정 소스 링크는 최종 설계의 공개 기능 표에 모았다. Git objects·commit message와 기존 backup까지 지우는 공개 경로는 확인하지 못해 완전 삭제 운영 관문으로 남겼다. 사용자 정책을 우회하여 런타임 파일을 직접 수정하지 않는다.

기존 SQLite 전체 파생 인덱스 설명을 정정했다. [공식 복구 문서](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/lifecycle-ops.md#L765)에 DB 전용 상태가 있어 전체 DB 백업을 포함한다. 최종 문서 검토에서 삭제 중 publishing의 sequence 재확인과 별도 삭제 사본 내구성 확인 후 접수 성공 조건도 보완했다. 신규 메모리 엔진 설치·실제 세션 열람/추출·LLM 호출·실행 시험은 하지 않았다.

게시 검증: Wiki commit `0cfe0b9` 게시 후 최종 설계의 표 10개·구성 이미지·목차 앵커와 관련 페이지 본문을 브라우저/HTTP로 확인했다. 내부 Wiki 링크·자산 95개에 누락이 없었고 최종 설계의 외부 1차 출처 10개는 HTTP 200을 확인했다. 도식 두 개의 self-check·화면 내 텍스트 경계·PNG 가독성을 확인했다. 웹 검색 도구에서 lifecycle 문서는 cache miss였지만 고정 소스 Git checkout과 직접 HTTP 접근으로 확인했다. 이는 문서 검증이며 런타임 기억의 성공률·복구 성능 검증이 아니다.


### 2026-09-09: 최종 설계 표시 철회와 구현 준비 재검토

사용자가 Hindsight 선택이 남은 문서를 최종 설계라고 한 점과 구현 착수 가능성을 지적했다. 최종 합의안·마지막 확인 대기 표시를 철회하고 상세 설계 진행 중으로 정정했다. 요구/정책 합의와 구현 가능한 계약을 구분하고 엔진·삭제 모델·수집 adapter·schema·API·운영 모델을 설계에서 닫기로 했다. 단순히 미지원 기능을 검증 관문으로 미루는 것은 완료 조건이 아니다. 소스 검토를 계속하며 설치·실행·추출은 하지 않는다.


### 2026-09-09: 엔진 역할 비교와 공식 reset 재구축 경로 확인

[엔진·삭제 방식](https://github.com/Arous/hivemind/wiki/Engine-and-Deletion-Decisions)에 두 구체 선택을 작성했다. Hindsight commit `1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1`(API manifest 0.9.2)을 읽기 전용 검토했다. content 재추출, 관측/페이지·삭제 history, 내부 비동기 LLM 호출과 비용 상한 책임을 확인했다. ai-memory와 중앙 승격 통제를 유지할 때 자체 구현이 사라지지 않고 저장소·삭제·운영 책임이 추가되므로 첫 버전 Hindsight 제외·직접 큐레이터로 추천을 변경했다. **사용자 채택 전 Q16 권고**이고 품질 실측에 따른 판단은 아니다.

ai-memory v2.1.1의 공개 목록/본문/write/delete API로 중앙 권한·검색 wrapper 경로를 구체화했다. 추가로 공식 `reset --confirm`은 정지 상태의 wiki/.git·db·raw 전체를 초기화함을 소스에서 확인했다. 기존의 “공개 삭제 경로 없음”은 선택적 HTTP Git 이력 삭제에 한정한다. 공식 CLI reset·보존 페이지 manifest·공개 재게시 조합은 설계 가능한 별도 운영 절차다. 이를 허용하고 전체 Git 커밋 이력 초기화·일시 중단을 수용할지 Q17로 묻는다. 임의 런타임 파일 편집 금지는 유지하며 reset은 실행하지 않았다.

Home·요구사항·현재 설계·후보·구성·검증·목차를 현재 상태와 권고에 맞추고 중앙 도식 HTML/PNG의 상태·엔진 문구도 수정했다. 조사와 후보 비교는 보조 에이전트 두 명에 위임했고 최종 책임 비교·공개 소스 대조·문서는 함께 검토했다. 설치·실제 세션 열람·추출·모델 호출·런타임 시험은 없다.

## 2026-09-09: Q16 Hindsight 융합·Q17 공식 재구축 채택

Q16에서 Hindsight 융합과 세계 사실·경험·관찰·정신모델 활용을 채택했다. Q17에서 공식 reset·공개 API 재게시와 전체 Git 이력 초기화·일시 중단을 수용했다. 역할·검색 계약은 상세 설계 중이며 설치·실행하지 않았다. 기존 제외 추천은 이력으로 보존하고 현재 권고에서 교체했다. 네 기억 개념과 역할 분담(Q18), 현재 지식 우선·필요시 경험 탐색(후속 제안)을 후속 제안으로 기록했다. retain·observations·mental models 공식 문서를 재확인했으며 고정 소스 기준은 Hindsight `1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1`, ai-memory `f616c764baef85eb3a9d8743ba33832726fb7260`이다. 관련 본문·용어집·ADR·구성도 HTML/PNG를 갱신한다. 런타임 설치·세션 추출·모델 호출·reset은 수행하지 않았다.

## 2026-09-09: 단독·통합 재비교와 최종 자동화 목적 명료화

[비교 문서](https://github.com/Arous/hivemind/wiki/Standalone-vs-Hindsight)를 추가했다. ai-memory v2.1.1 `f616c764baef85eb3a9d8743ba33832726fb7260`의 auto-improvement·eval 문서와 구현을 재검토했다. 저장 전용으로 비칠 수 있던 역할 설명을 정정하고 내장 지식 수정과 Hindsight 관찰·정신모델의 재사용 가치를 비교했다. Hindsight 기준은 `1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1`, 공식 개념 문서 재조회일은 오늘이다. 자동 개발·검토는 별도 실행·검증·결과 환류가 필요하다는 설계 분석이며 런타임 성능 우위는 미측정이다. Q16 선택 이력·Q17 정책은 유지하고 Q18은 미결정이다. 설치·모델 호출·세션 추출·자동 개발은 하지 않았다. 현재 구성 변경을 확정하지 않아 기존 도식을 바꾸지 않고 비교표로 설명했다.

소스 상세 검토에서 auto-improve의 patch 대상이 `_rules/`·`procedures/`로 제한됨을 확인해 문서의 넓은 표현을 정정했다. cross-session experience는 구현돼 있고 같은 검증 경로를 사용한다. feedback·curator·rules promotion의 실제 범위는 [소스 검토](https://github.com/Arous/hivemind/wiki/Native-Memory-Evolution)에 기록했다. 소스 검토를 보조 에이전트에 위임했으며 Wiki 링크와 게시 렌더링을 확인한다.

## 2026-09-09: Hindsight 단독을 포함한 세 구성 비교

[세 구성 비교](https://github.com/Arous/hivemind/wiki/Three-Way-Memory-Comparison)를 추가했다. ai-memory 유지 전제를 풀고 Hindsight 자체의 영속화·정신모델·Knowledge Pages·코딩 에이전트 통합을 검토했다. ai-memory는 Hindsight의 저장·읽기 페이지에 필수 의존성이 아니며, 두 엔진 동기화를 제거하는 단독안을 설계 후보로 추가했다. 자동 생성본의 채택 상태는 기본 기능으로 보장된다고 하지 않고 companion의 채택 snapshot·revision·삭제 원장 보완을 명시했다. 단독도 별도 수집·정책·실행 구성이 필요하다.

ai-memory pin `f616c764baef85eb3a9d8743ba33832726fb7260`, Hindsight pin `1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1` 및 오늘 조회한 공식 API·설치·통합 문서를 사용했다. 소스 사실 확인은 보조 에이전트에 위임했다. 비교표로 제시하며 구성 선택이 변경되지 않아 기존 도식은 유지한다. Q16 채택 이력과 Q17의 ai-memory 한정 정책을 유지한다. 설치·구현·개인 세션 추출·LLM 호출·실행 품질 시험은 하지 않았다.

추가 고정 소스 확인: Hindsight의 공개 정신모델 create/update에는 임의 content 입력이 없어 정확한 채택본 저장을 native 기능으로 가정하지 않았다. 공식 backup/restore·Knowledge Pages Markdown export·통합 coding-agents의 정규화 과거 대화 import를 확인했다. 통합 패키지의 기능과 사용자의 중앙 쓰기·정제·과거 이력 완전성 요구 사이의 공백을 별도로 기록했다. 관련 Wiki 페이지·내부 링크·출처·게시 표 렌더링을 검증한다.

## 2026-09-09: Hindsight의 Claude·Codex·OpenCode 실제 연결 검토

[다중 에이전트 검토](https://github.com/Arous/hivemind/wiki/Hindsight-Multi-Agent-Support)를 추가했다. Hindsight pin `1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1`, coding-agents manifest 0.5.2의 실제 hooks/plugin/parser/config를 확인했다. 자동 reflect는 기본 세션 첫 eligible prompt이며 tool 호출 경로와 구분했다. 세 parser의 도구 결과 누락·32 MiB tail, repo basename bank 충돌, Codex README legacy flag와 installer의 현대 hooks flag 차이를 기록했다. Claude/Codex 로컬 과거 import와 OpenCode 자동 import 제외를 구별했다.

ai-memory pin `f616c764baef85eb3a9d8743ba33832726fb7260`의 managed workstreams는 같은 작업의 도구 전환·native session 복귀에 관한 별도 장점임을 확인했다. 소스 검토는 보조 에이전트 두 명과 나누었다. 다중 에이전트 지원만으로 ai-memory가 필수라는 근거는 없지만 실제 Ubuntu·CLI 버전 호환과 검증 근거 수집은 미시험이다. 코드·설정·런타임을 변경하지 않았고 실제 세션·LLM을 사용하지 않았다. 구성 선택은 바꾸지 않아 기존 도식은 유지하며 지원표로 설명했다. 관련 Wiki·목차·출처와 게시 렌더링을 확인한다.


## 2026-09-09 — Hindsight 단독 채택으로 설계 전환

사용자가 “hindsight 단독 사용으로 설계 진행”을 명시했다. [ADR-0006](https://github.com/Arous/hivemind/wiki/ADR-0006-Hindsight-Only)으로 이전 ai-memory 채택과 Q16 융합을 대체했다. Q17 ai-memory reset 합의는 Hindsight 삭제 승인으로 전용하지 않으며 Q18 역할 분담 질문은 폐기한다. 구현·설치·실제 기억 처리·실행 검증은 하지 않았다.

Home, Requirements-and-Decisions, Final-Design, Architecture-and-Obsidian, Historical-Session-Promotion, Validation 및 현재 도식을 단독 엔진 기준으로 갱신했다. 이전 상세 설계는 Pre-Hindsight-Only 페이지와 hybrid-archive HTML/PNG로 보존하고 비교 문서에 현재 상태를 표시했다. Q19 채택본 snapshot과 Q20 프로젝트 bank 세대 재구축은 추천이며 아직 사용자 확정이 아니다.

삭제 조사 기준은 Hindsight commit `1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1`(API manifest 0.9.2)이다. 작업 취소는 cooperative cancellation이며 종료 장벽이 아니다. Bank 삭제의 SQL cascade와 별도 export blob 정리는 구분해야 한다. 문서 단위 삭제만으로 모든 정신모델·이력·작업 payload 삭제를 보장하지 않는다. 정확한 경로와 1차 소스는 [Hindsight-Deletion-and-Rebuild](https://github.com/Arous/hivemind/wiki/Hindsight-Deletion-and-Rebuild)에 기록했다. 이는 소스 검토 결과이며 삭제 실행 검증 결과가 아니다.


## 2026-09-09 — Q19·Q20 확정

사용자가 “19-예 20-예”로 답했다. 검증된 현재 기억 본문·revision·근거를 companion SQLite에 보존하고, 명시적 삭제 시 영향 프로젝트 bank를 새 세대로 재구축한다. 재추출 비용·해당 경험 검색 중단·필요 시 공유 worker 일시 정지를 수용했다. 일반 정정은 bank 재구축 없이 처리한다. 기존 Q19/Q20 대기 기록은 당시 이력이며 현재 상태는 확정이다.

현재 설계·요구사항·Home·구성·삭제 절차·검증 계획·도식 HTML/PNG를 갱신했다. 신규 제품 사실 조사는 없으며 기존 Hindsight 소스 pin `1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1`을 유지한다. 구현·설치·삭제·모델 호출·런타임 검증은 수행하지 않았다.

다음 질문 Q21: 같은 프로젝트의 공통 기억은 상속하되 fork/branch 전용 기억은 명시된 조건에서만 적용하고, 범위 불명·충돌은 보류하며 자동 공통 승격은 하지 않는 정책을 추천한다. Q21은 아직 미확정이다.


## 2026-09-09 — Q21 fork·branch 기억 함께 적용 확정

사용자가 “21- fork, branch 기억도 함께 적용.”으로 답했다. 해당 분기에만 적용하자는 추천을 대체하고 같은 프로젝트의 공통·fork·branch 기억을 함께 검색·합성·활용한다. 출처·검증 당시 repository/branch/commit은 유지하며 branch 불일치 자체로 제외하지 않는다. 다른 분기에서 성공한 결과를 현재 코드의 검증 완료로 바꾸지 않으며 충돌은 기존 정책대로 보류한다.

Home·요구사항·현재 설계·과거 승격·검증·ADR-0003·현재 도식 HTML/PNG를 갱신했다. 신규 제품 사실 조사는 없고 기존 Hindsight pin `1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1`을 유지한다. 설치·구현·실제 추출·모델 호출·런타임 검증은 하지 않았다. 후속은 프로젝트 단위 합성과 출처 보존의 구체 API/데이터 계약이다.

## 2026-11-07 — claude-mem 공개 자료 재조사

[claude-mem v15.10.1](https://github.com/thedotmack/claude-mem/releases/tag/v15.10.1), commit `016c4c34c01f77790b3d47f867319fadf300e49d`의 README·OMP 어댑터·보안 정책과 공식 구조·검색·설정을 살폈다. 캡처·관찰·검색과 외부 전송 경계를 [기반 도구](https://github.com/Arous/hivemind/wiki/Baseline-Tools#claude-mem-2026-11-07-공개-자료-재조사)에 기록했다. 기존 Hindsight 단독 결정은 바꾸지 않았다.

제품 설치, 모델 호출, 사용자 세션 수집 및 기억 기능 실행 시험은 하지 않았다. 프로젝트 격리·삭제·다중 기기·한국어 검색·비용은 측정하지 않았다. 이 기록은 공개 문서와 소스의 주장이지 운영 검증이 아니다.

## 2026-11-07 — Anthropic agent memory와 dreaming

[The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory)(2026-11-06)와 [Dreams 문서](https://platform.claude.com/docs/en/managed-agents/dreams), [Sleep-time Compute 논문](https://arxiv.org/abs/2504.13171)을 검토했다. 기억 계층, 원문 대조, 위키+검색의 25문항 결과, 공유 쓰기 유실과 분리된 문서 작성 사례를 [현재 설계의 관련 조사](https://github.com/Arous/hivemind/wiki/Final-Design#관련-조사-anthropic의-agent-memory)에 근거·제안으로 추가했다.

Hindsight 단독 채택과 승인·범위·삭제 정책을 변경하지 않았다. 이 자료는 벤더 평가 및 연구 프리뷰 설명이며, Hindsight 통합·실제 사용자 세션·기억 품질·비용을 실행 검증하지 않았다. 다이어그램 구조나 확정 구성은 바꾸지 않았다.

## 2026-11-09 — gbrain 공개 문서 재조사

[gbrain v0.60.619.0의 기준 commit](https://github.com/garrytan/gbrain/tree/15e3ab8c563a99829ccb872fe3071a285a745ee5)의 README와 검색·정본·기억·공유 경계 문서를 검토하고 [기반 도구](https://github.com/Arous/hivemind/wiki/Baseline-Tools#gbrain-2026-11-09-공개-자료-재조사)에 근거를 추가했다. 앞선 “README만 검토”는 당시 기록으로 보존한다. 파일 재색인과 DB 전체 복구, 철회와 원문·백업 삭제, 로컬과 원격 쓰기 후 그래프 반영을 구분했다.

이는 문서상 동작의 조사이며 설치·코드 실행·사용자 세션 수집·기억 처리·모델 호출·품질·격리·삭제·비용 검증은 하지 않았다. Hindsight 단독 사용자 결정과 기존 정책은 바뀌지 않았다. 기존 도식과 구성은 변경하지 않았다.
