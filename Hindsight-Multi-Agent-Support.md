# Hindsight 단독의 여러 코딩 에이전트 지원

> **현재 상태(2026-09-09): Hindsight 단독 채택.** 이 페이지의 이전 후보·융합 비교는 선택 근거와 이력이다. 현재 구현 기준은 [상세 설계](https://github.com/Arous/hivemind/wiki/Final-Design)와 [ADR-0006](https://github.com/Arous/hivemind/wiki/ADR-0006-Hindsight-Only)다.


검토일: 2026-09-09 · 문서·소스 확인, 설치·실행·세션 추출 없음.

기준: Hindsight commit `1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1`, 해당 소스의 coding-agents package manifest **0.5.2**. 서버 API manifest 0.9.2와 별개의 버전이며 npm 배포물·사용자 설치본의 동작을 시험한 것이 아니다.

## 결론

**Hindsight 단독 기억 엔진으로 Claude Code·Codex CLI·OpenCode가 같은 프로젝트 기억을 공유할 수 있다.** 공식 `@vectorize-io/hindsight-coding-agents`에는 에이전트별 진입점과 공통 기억 처리 코어가 있다. MCP를 수동으로 호출하는 방법만 있는 것이 아니라 hooks/plugins를 통한 자동 조회·문맥 주입·기록 경로도 존재한다. 따라서 여러 에이전트 지원 자체는 ai-memory만의 장점이 아니다.

이는 Claude Code와 Codex CLI 지원에 대한 결론이다. Claude 웹/모바일, Codex 앱의 모든 실행 모드, 임의의 SDK/백그라운드 실행에서 같은 hook이 동작한다고 확대하지 않는다. 실제 설치 버전·headless 실행 모드 호환은 별도 시험 대상이다.

## 세 도구의 연결 방식

| 도구 | 공식 연결 | 자동 기억 사용 | 자동 수집 | 주의점 |
| --- | --- | --- | --- | --- |
| Claude Code | lifecycle hooks + MCP + 안내 skill | 첫 유효 프롬프트의 자동 reflect와 문맥 주입 | Stop 경계에서 대화 기록 | Stop은 턴 경계이며 모든 강제 종료의 수집을 보장하지 않음 |
| Codex CLI | lifecycle hooks + MCP | 첫 유효 프롬프트의 자동 reflect와 문맥 주입 | Stop 경계에서 transcript 읽기 | 설치 버전의 hooks 활성화·신뢰·실행 모드 확인 필요. README의 legacy flag를 그대로 적용하지 않음 |
| OpenCode | 네이티브 plugin·tools | 공통 코어의 자동 reflect와 plugin 문맥 주입 | 턴 처리와 idle 시점에 대화 반영 | MCP가 필수 아님. 버전별 plugin API를 구별 |
| OpenCode 2 | 별도 v2 진입점 | 기본 기억 사용 경로 제공 | 세션 write-back 제공 | v1과 설정 파일 공유, v2 API 차이. 초기 codebase survey/UI 기능도 차이 |

[공식 통합 안내](https://hindsight.vectorize.io/sdks/integrations/coding-agents) · [고정 README](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-integrations/coding-agents/README.md) · [패키지 버전](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-integrations/coding-agents/package.json).

실제 [공통 hook](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-integrations/coding-agents/src/core/hook.ts#L86)·[Claude/Codex lifecycle](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-integrations/coding-agents/src/harness/hook-lifecycle.ts#L205)·[OpenCode adapter](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-integrations/coding-agents/src/harness/opencode.ts#L91)를 확인했다. 통합의 자동 프롬프트 경로는 공통 reflect/inject 동작이며 기본 reflect는 세션 첫 eligible prompt에 실행·캐시된다. 매 턴 새 LLM 합성을 보장하는 구조가 아니다. 이것과 에이전트가 MCP/네이티브 도구를 선택해 추가 질문하는 경로는 다르다. 기억이 주입됐다는 것과 에이전트가 올바르게 사용했다는 것도 구분한다. 저장·관찰 통합·페이지 갱신은 비동기일 수 있어 다른 에이전트가 곧바로 최신 기억을 받는다고 보장하지 않는다.

## 실제 수집 범위: 개발 검증 근거의 공백

세 도구의 parser 모두 사용자/assistant 본문과 도구명·주요 대상의 짧은 action을 남기지만 전체 tool result를 보존하지 않는다. Claude tool_result, Codex function_call_output, OpenCode tool output/error/full input은 해당 변환에서 빠진다. Claude/Codex JSONL 읽기도 최대 마지막 32 MiB로 제한되어 앞부분이 잘릴 수 있다.

[Claude parser](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-integrations/coding-agents/src/core/transcript.ts#L1) · [Codex parser](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-integrations/coding-agents/src/core/transcript-codex.ts#L1) · [OpenCode parser](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-integrations/coding-agents/src/core/transcript-opencode.ts#L36) · [tail 제한](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-integrations/coding-agents/src/core/jsonl.ts#L25).

이 방식은 일반 결정·교훈 공유에 사용할 수 있지만 assistant가 “테스트 통과”라고 말한 것과 실제 exit code·실행 결과의 보존은 다르다. 자동 개발·검토의 근거로 사용할 명령·결과·commit은 추가 evidence collector 또는 제한된 parser 보완을 통해 수집해야 한다. 주입된 기억 wrapper 제거는 일반 비밀정보 정제가 아니다. 단절·중단 세션의 durable retry도 기본 hook만으로 충족됐다고 하지 않는다.

## Codex 설정 문서와 구현의 차이

README는 `codex_hooks=true`를 안내하지만 [실제 installer](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-integrations/coding-agents/src/installer.ts#L619)는 legacy key를 인식하고 현대 설치에 `hooks=true`를 쓴다. 따라서 오래된 안내를 모든 Codex 버전에 적용하지 않는다. 선택한 CLI 버전에서 기능 활성화와 신뢰 설정, SessionStart/UserPromptSubmit/Stop의 실제 전달을 확인한다. 등록 성공과 hook 실행 성공은 별개다.

## 같은 프로젝트 기억을 공유하는 방법

기본 bank 이름은 `coding-agent::{gitProject}`로 에이전트 이름을 포함하지 않는다. 같은 서버의 같은 bank를 사용하면 Claude가 남긴 내용을 Codex와 OpenCode도 조회한다. 출처의 harness 정보는 남기면서 기억의 프로젝트 경계는 공유하는 구조다.

예를 들어 Ubuntu A의 Claude가 실패 원인과 사용자 결정을 기록하고, 중앙 Hindsight가 처리한 뒤, Ubuntu B의 Codex가 같은 프로젝트에서 관련 기억을 받아 개발하고, OpenCode가 리뷰하며 새 결과를 기록할 수 있다. 이것은 공유 기억을 활용하는 동작 예시이며 개발·리뷰 실행을 자동 배정하는 기능을 확인했다는 뜻은 아니다.

**기본 이름을 그대로 쓰면 우리 요구에는 부족하다.** gitProject는 worktree를 고려한 저장소 이름이므로 같은 이름의 다른 저장소가 충돌하거나 같은 프로젝트를 다른 이름으로 checkout했을 때 갈라질 수 있다. 확인된 upstream과 fork도 이름으로 자동 동일시하면 안 된다.

설계에서는 중앙에 등록한 project_id를 bank에 매핑하고 각 기기의 허용 경로를 그 ID로 연결한다. linked worktree 처리는 재사용할 수 있지만 프로젝트 식별의 최종 기준은 중앙 등록 정보로 둔다. repository·branch·commit과 실제 작업 주체는 별도로 보존한다. path/bank 설정은 클라이언트 라우팅일 뿐 서버 인증·권한 경계의 대체재가 아니다.

기본 observationScopes=shared는 bank 안에서 여러 harness의 관찰을 합치는 목적이다. 이 shared는 개인/전역 기억 허용이 아니며 여러 프로젝트를 한 bank에 섞는 권고도 아니다. upstream/fork의 적용 조건이 관찰·정신모델 합성에서 사라지지 않도록 범위 상속을 별도로 설계한다.

## 여러 Ubuntu 공유

공식 통합은 cloud·self-hosted·local daemon 모드를 제공한다. 기존 요구에는 중앙 Ubuntu의 self-hosted Hindsight를 공통 대상으로 두고 각 기기가 SSH 터널과 제한된 중앙 창구를 통해 접근하는 안이 맞는다. 기기마다 별도 local daemon을 쓰는 것만으로 DB가 자동 동기화되는 것은 아니다. 설정에서 self-hosted 모드만 지정하고 URL을 생략하지 않는다. 실제 apiUrl과 기기별 인증·SSH 터널 목적지를 명시적으로 확인해야 한다.

모든 기기에서 같은 프로젝트를 같은 bank로 라우팅해야 한다. 인증 폐기·정제·비용·승인·삭제는 중앙 정책 프로그램이 통제한다. native client가 raw admin 권한으로 서버를 직접 쓰는 기본 연결과 이 설계는 다르며 adapter 재사용·중앙 경유 경계를 구현해야 한다.

## 새로운 세션 지원과 과거 이력 가져오기는 별개

- Claude Code·Codex: 고정 소스의 `--import-conversations`는 로컬 transcript의 기록된 작업 경로로 프로젝트를 대조해 가져오는 경로가 있다. 재추출 비용이 들며 적용 전 범위·발화자·비밀정보 제거를 확인해야 한다.
- OpenCode·OpenCode 2: 새 작업의 plugin capture는 지원하지만 이 로컬 과거 이력 importer는 내부 SQLite schema를 안정된 계약으로 보지 않아 건너뛰고 사유를 표시한다. 과거 이력까지 필요하면 지원 export/reader로 정규화해 별도 import 경로에 연결해야 한다.
- 정규화된 대화 import가 있다고 모든 에이전트의 과거 도구 실행 결과·중단된 턴이 자동으로 완전 복원되는 것은 아니다.

[고정 소스의 migration/import 설명](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-integrations/coding-agents/README.md#L292). 이전 분석에서 정규화 import만 강조한 설명은 이 로컬 import 지원과 구분해 보완한다.

## 그 밖의 에이전트

같은 패키지는 Cursor CLI, GitHub Copilot CLI, Kilo CLI, Qwen Code, Factory Droid, Cline CLI, pi, Prime Agent, DeepAgents Dcode 등도 등록한다. 이것은 등록된 연결 경로가 있다는 뜻이며 지원 수준이 모두 동일하거나 이번에 실행 검증했다는 뜻은 아니다. 예를 들어 일부 headless 모드는 자동 recall이나 쓰기 도구 승인에서 차이가 있다. 정확한 모드별 동작을 선택한 대상만 검증한다.

## ai-memory와 비교할 실제 차이

프로젝트 장기기억을 여러 도구에서 공유하는 것은 둘 다 가능한 범주다. Hindsight는 공통 project bank와 hooks/plugins로 기억을 공유한다. ai-memory의 [지원표](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/support-matrix.md)는 lifecycle 캡처와 MCP뿐 아니라 별도의 managed workstreams도 설명한다.

공유 기억과 실행 중인 작업의 이관은 구분해야 한다. 사용자의 실제 우선순위가 Claude로 시작한 작업을 Codex로 정확하게 이어가거나 각 도구의 native session을 재개하는 것이라면 ai-memory의 managed workstreams를 별도 비교할 가치가 있다. Hindsight의 bank 공유를 해당 작업/세션 재개 기능과 동등하다고 하지 않는다.

ai-memory는 hooks 기반 다음 세션 인계도 제공하며 managed 실행은 더 깊은 연속성에 대한 선택이다. managed workstream은 하나의 논리 작업에 도구별 native session을 연결하고, 전환 시 가시적 메시지와 완료된 도구 실행/결과의 bounded delta를 넘기며 원래 도구로 돌아갈 때 기존 native session을 resume한다. 다만 단일 writer·repository/worktree 범위·서버 가용성·정제 위치의 제약이 있어 현재 요구에 그대로 부합한다고 단정하지 않는다. Hindsight에 동등 기능이 절대 없다는 주장이 아니라 ai-memory에서 확인된 별도 강점이다. [managed 전환·복귀](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/managed-workstreams.md#L245).

## 남은 검증과 설계 권고

필수 시험은 Claude→Codex→OpenCode 간 같은 project recall, Ubuntu 간 공유, 같은 이름의 다른 repo 격리, fork/worktree 적용 조건, 동시 작업의 source 귀속, 중단·재시작·네트워크 단절 후 재전송, 과거 이력 누락·비밀정보 제거, 정정/삭제 이후 재유입 차단이다. 설치 버전과 코드 pin을 고정하고 auto-update·auto-seed·bank 설정 자동 관리 등 기본값을 기존 정책과 맞춰야 한다.

**다중 에이전트 기억 공유 때문에 ai-memory를 반드시 유지해야 한다는 근거는 없다.** Hindsight 단독 후보는 유효하다. 다만 전체 동작 검증 전이며 기존 ai-memory 채택·Q16 결정을 이번 조사로 변경하지 않는다. 개발/검토 실행기는 별도 설계 대상이다.
