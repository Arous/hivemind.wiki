# 세 구성 비교: ai-memory 단독·Hindsight 단독·통합

> **현재 상태(2026-09-09): Hindsight 단독 채택.** 이 페이지의 이전 후보·융합 비교는 선택 근거와 이력이다. 현재 구현 기준은 [상세 설계](https://github.com/Arous/hivemind/wiki/Final-Design)와 [ADR-0006](https://github.com/Arous/hivemind/wiki/ADR-0006-Hindsight-Only)다.


조사일: 2026-09-09 · 상태: 설계 비교·사용자 선택 전·미구현·미시험.

ai-memory v2.1.1 `f616c764baef85eb3a9d8743ba33832726fb7260`, Hindsight API manifest 0.9.2 `1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1`를 기준으로 한다. 최신 공식 문서는 조회일의 설명이며 pin과 확인 범위를 구별한다. 기존 ai-memory 채택·Q16 융합 이력은 이 비교만으로 철회하지 않는다.

## 결론과 비교 전제

**Hindsight도 단독 기억 엔진으로 사용 가능하다. 영속화를 위해 ai-memory를 추가할 필요는 없다.** 세계 사실·경험·관찰·정신모델을 실제 기능으로 사용하려면 Hindsight 하나로 기억 처리를 구성하는 안을 검토해야 한다. ai-memory를 반드시 유지한다는 전제에서만 통합을 비교했던 이전 분석의 범위를 확장한다.

세 구성에서 단독은 기억 엔진 하나라는 뜻이다. 과거 세션 reader, 정제·재전송, 프로젝트·적용 조건·승인·삭제·비용 정책, 개발/검토 실행기는 공통으로 필요하다. Hindsight 단독이라도 원문·정제 근거·제어 원장과 백업을 모두 Hindsight 하나로 없애는 안은 아니다.

목표가 기존 코딩 도구의 교훈·절차를 Markdown 위키로 관리하는 것이면 ai-memory가 단순한 선택이다. 목표가 근거에서 관찰·정신모델을 지속적으로 갱신하고 이를 자동 개발·검토에 사용하는 것이라면 **Hindsight 단일 기억 엔진 + 중앙 정책 프로그램**을 우선 설계 후보로 추천한다. 이는 기능 적합성과 중복 제거에 대한 판단이며 한국어·코딩 성과·비용의 실측 우위가 아니다. 두 제품 통합은 ai-memory의 독립적인 위키 운영·승인 기능을 반드시 유지할 이유가 있을 때 선택한다.

## 같은 기준으로 비교

| 기준 | ai-memory 단독 | Hindsight 단독 | 두 제품 통합 |
| --- | --- | --- | --- |
| 기억 기본 구조 | Git Markdown 지식 페이지·SQLite 운영 상태 | DB의 원본 document·추출 기억·관찰·정신모델 | 두 구조와 게시 대응 |
| 지식 발전 | consolidation·auto-improve·cross-session experience | retain·관찰 통합·정신모델 갱신 | Hindsight 합성 후 ai-memory 게시. 중복 합성은 제한 |
| 갱신의 제한 | auto-improve의 기존 patch는 rules/procedures 중심 | 모델 합성은 정확성·사용자 결정 우선·승인 상태를 보장하지 않음 | 양쪽 한계에 게시 지연과 충돌까지 추가 |
| 세계 사실·경험·관찰·정신모델 | 개념을 페이지로 표현 가능. 같은 동작 구현은 별도 | 제품의 기본 기능으로 활용 | Hindsight의 기능과 동일하며 통합만으로 추론 능력이 추가되지는 않음 |
| 읽기 쉬운 현재 설명 | Markdown 위키 | 정신모델·Knowledge Pages | ai-memory로 선별 게시 |
| 경험 탐색·상황별 추론 | 기존 검색과 에이전트의 종합 | recall·reflect와 근거 탐색 | 현재 페이지와 Hindsight 탐색 경로 모두 관리 |
| 확정된 현재 지식 | pending·승인·audit 기능 활용 가능. 프로젝트 정책 보완 | 후보와 채택본 구분을 중앙에서 보완 | 중앙 검증 후 ai-memory 게시. 연결 자체는 구현 필요 |
| 사람이 편집·검토하는 방식 | 공개 API 기반 위키 변경·diff·승인 | 생성 페이지 조회·질의·API 변경. Git 위키와 같은 편집 흐름은 아님 | ai-memory의 사람 중심 위키 흐름 유지 |
| 여러 코딩 에이전트 연결 | Claude/Codex/OpenCode 지원 | 공식 통합 안내와 API/MCP 있음 | 네이티브 수집을 이중으로 켜지 않도록 통제 |
| 영속화·복구 | Git 외 DB-only 상태도 백업 필요 | PostgreSQL 상태·설정·제어 원장 백업 필요 | 두 엔진과 연결 상태의 일관된 복구 |
| 삭제 | 현재 페이지·Git·pending·backup | 원본·관찰·정신모델 history·작업·backup | 양쪽 삭제를 끝내야 완료 |
| 운영 복잡성 | 상대적으로 낮음 | PostgreSQL·API/worker·모델 작업 운영 | 두 엔진과 동기화가 있어 가장 많은 구성 요소 |
| 실제 비용·품질 | 미측정 | 미측정 | 미측정. 통합이 무조건 더 비싸거나 정확하다고 수치 단정하지 않음 |
| 자동 개발·검토 실행 | 별도 | 별도 | 별도 |

ai-memory 기능의 실제 범위와 소스는 [자체 기억 진화 검토](https://github.com/Arous/hivemind/wiki/Native-Memory-Evolution)에 있다. 두 제품의 이름보다 실제 사용 경로를 비교해야 한다. 내장 학습을 전부 끈 ai-memory와 Hindsight만 비교하는 것은 공정하지 않다.

## Hindsight 단독에서 가능한 것

Hindsight는 저장 없는 추론 플러그인이 아니다. 프로젝트별 기억 bank에 근거를 retain하고, world/experience와 observations를 저장하며 recall/reflect로 사용할 수 있다. 정신모델은 저장된 설명이고 Knowledge Pages는 이를 폴더·페이지 형태로 구성하는 층이다. 정신모델·페이지 조회 때문에 매번 LLM을 호출할 필요는 없지만 생성·갱신·reflect와 일부 검색 구성에는 모델 비용이 든다. [retain](https://hindsight.vectorize.io/developer/retain) · [관찰](https://hindsight.vectorize.io/developer/observations) · [정신모델 API](https://hindsight.vectorize.io/developer/api/mental-models).

[Knowledge Pages API](https://hindsight.vectorize.io/developer/api/knowledge-pages)는 트리·본문·검색·Markdown export를 제공한다. 따라서 읽기용 Markdown이나 선택적 Obsidian 미러만 필요하다면 ai-memory 전체를 추가하는 이유가 약하다. 미러의 정제·삭제·생성 문서 재입력 방지는 별도 계약이며 export는 완전 DB 백업과 다르다.

고정 소스에서도 [Markdown export](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-docs/docs/developer/api/knowledge-pages.mdx)와 [공식 backup/restore](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-docs/docs/developer/admin-cli.md#L109)를 확인했다. 백업 기능이 있다는 것과 예약 백업·삭제 원장·복구 시험이 준비됐다는 것은 다르다.

운영에는 PostgreSQL과 vector extension, API/worker가 필요하다. embedded 개발 모드를 운영 백업·복구 설계의 대체재로 삼지 않는다. [설치 요구](https://hindsight.vectorize.io/developer/installation). 사람에게 읽히는 파일과 DB 전체 복구본의 목적을 구분하고 RPO/RTO 시험이 필요하다.

## ai-memory를 빼면 무엇을 잃는가

ai-memory의 Git Markdown 중심 운영, 기존 페이지 종류·검색·lint·피드백·pending 승인·audit·정적 routing 등의 묶음을 그대로 쓰지 못한다. Hindsight에 페이지·history가 있다고 동일한 Git 위키 운영 기능을 제공한다고 보면 안 된다.

반면 기억 영속화, 읽기 페이지, 기억 검색, 경험 통합, 정신모델을 잃는 것은 아니다. Hindsight 자체에서 제공한다. Claude/Codex/OpenCode의 [공식 통합](https://hindsight.vectorize.io/sdks/integrations/claude-code)·[Codex](https://hindsight.vectorize.io/sdks/integrations/codex)·[OpenCode](https://hindsight.vectorize.io/sdks/integrations/opencode)도 있으므로 연결을 위해 ai-memory가 필수인 것은 아니다. 다만 안내 존재가 과거 세션 전수 처리·여러 Ubuntu durable spool·명시적 project/fork 매핑·비밀정보 제거 요구의 충족을 뜻하지 않는다. 현재 pin의 [통합 coding-agents 패키지](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-integrations/coding-agents/README.md)는 여러 harness, 정규화된 과거 대화 import, Git 입력과 worktree 처리를 제공한다. 기존 개별 안내만으로 지원 범위를 판단하지 않는다. 그러나 정규화 import와 모든 로컬 과거 이력의 자동 발견·완전 추출은 다르다. 기본 자동 수집·bank 관리·자동 업데이트를 그대로 켜면 현재 중앙 쓰기·고정 project registry·정제 전송·버전 고정 정책과 어긋날 수 있다. 커넥터별 트리거·버전·보존 범위는 상세 설계에서 확인한다.

## 가장 중요한 공백: 생성된 최신본과 채택한 현재본

새 정신모델이 생성됐다는 것과 사용자의 확정 결정을 반영한 현재본이라는 것은 다르다. Hindsight의 자동 갱신·태그·directive를 완성된 승인 트랜잭션으로 간주하지 않는다. 사용자 결정이 모델의 추론으로 바뀌지 않도록 서버의 검증과 게시 상태를 유지해야 한다.

**고정 소스 확인:** 공개 mental-model create/update 요청은 name·source_query·tags·trigger 등을 받지만 임의의 `content`를 받지 않는다. 개념 문서의 manual update/history 표현을 정확한 본문 쓰기 API로 해석하지 않는다. [요청 schema](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-api-slim/hindsight_api/api/http.py#L3359) · [생성된 client 요청 모델](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-clients/python/hindsight_client_api/models/update_mental_model_request.py#L27).

단독안의 구체적인 보완 제안은 기존 companion 제어 원장에 채택한 본문 snapshot·hash·revision·출처·적용 조건·삭제 세대를 보존하는 것이다. Hindsight 결과를 검사한 뒤 한 트랜잭션으로 현재 포인터를 바꾸고 작업 시작에는 해당 snapshot을 반환한다. 생성이 지연되거나 실패하면 기존 채택본을 유지하되 새 정정·삭제로 무효화된 본문은 반환하지 않는다.

이 snapshot은 추가 영속 데이터이며 백업·삭제 대상이다. 이를 숨긴 채 모든 것이 Hindsight 기본 기능이라고 하지 않는다. 다만 별도 추출·임베딩·검색 엔진을 두거나 ai-memory를 다시 만드는 것은 아니다. 생성 이력은 Hindsight, 채택 여부·명시적 결정의 논리 이력은 제어 원장으로 구분한다. 실제 schema·원자성·정정 전파·복구 순서는 선택 후 닫아야 한다.

Hindsight의 자동 갱신을 끄거나 승인 태그만 붙이는 것만으로 충분하지 않다. 진행 중 작업이 본문을 바꾸는 경합과 사용자가 정정한 뒤 예전 결과가 늦게 도착하는 경우를 처리해야 한다.

## Hindsight 단독 흐름 — 제안

1. 여러 Ubuntu의 수집기가 원문을 기기에 남기고 등록 프로젝트의 정제 근거를 전송한다.
2. 중앙 프로그램이 프로젝트·실제 actor·repository/branch/commit·시각·중복·삭제 여부를 검증하고 Hindsight에 retain한다.
3. Hindsight가 기억을 추출·통합하고 필요한 정신모델을 갱신한다. 생성 결과를 새로운 독립 근거로 반복 retain하지 않는다.
4. 중앙 프로그램이 사용자 결정·근거·적용 조건을 확인해 채택 snapshot을 갱신하거나 보류한다.
5. 개발 에이전트가 채택한 현재 지식을 받고, 추가 경험이 필요할 때 제한된 Hindsight recall/reflect를 사용한다. 후보·추론을 확정 지침과 구별한다.
6. 새 요구사항은 실제 코드와 테스트로 검토하고 개발·리뷰 결과를 근거로 다시 입력한다. 실행·merge·배포 권한은 기억에서 얻지 않는다.

ai-memory를 사용하는 단독안도 유사한 외부 흐름이지만 3단계는 내장 개선/experience와 필요한 보완, 4단계는 ai-memory 페이지 승인·게시가 된다. 통합안은 Hindsight 처리 결과를 ai-memory로 게시하고 양쪽 상태를 추적하는 단계가 추가된다.

## 삭제·정정·영속화의 비교

Hindsight 단독에서 Git 이력 삭제를 위한 ai-memory reset은 필요 없다. 그렇다고 삭제가 단순 delete 한 번으로 끝나는 것은 아니다. source document, observations, 정신모델·페이지 history, 진행 중 작업, snapshot, logs·backup을 처리해야 한다. [페이지 stale의 삭제 공백과 재생성 검토](https://github.com/Arous/hivemind/wiki/Engine-and-Deletion-Decisions).

Q17은 ai-memory reset 정책을 수용한 결정이다. Hindsight 단독으로 변경한다면 이 경로는 해당 구성에서 적용 대상이 없어지며 Hindsight 삭제·복구 계약을 별도로 정한다. Q17을 Hindsight 전체 bank/DB 초기화의 실행 승인으로 확대하지 않는다. 명시적 삭제 24시간·백업 30일·RPO 24시간·RTO 1일 요구는 유지한다.

## 어떤 조건에서 무엇을 선택할 것인가

- **ai-memory 단독:** 코딩 세션의 교훈·규칙·절차·결정 위키를 중심으로 시작하고 Git Markdown과 기존 운영 기능을 중시할 때. 광범위한 근거 재평가·정정은 추가 작업이다.
- **Hindsight 단독:** 네 기억 개념, 경험 간 근거 통합, 상황별 recall/reflect, 지속 정신모델이 제품의 핵심일 때. 정책 검증과 채택본 관리·개발 실행은 추가 작업이다.
- **통합:** Hindsight의 기억 엔진과 ai-memory의 독립적인 위키·검토 운영 환경을 모두 반드시 유지해야 할 때. 단순 영속화·Markdown 보기·코딩 에이전트 연결만으로 통합을 필수라고 할 근거는 부족하다.

이번 요청은 ai-memory 유지 전제를 풀고 비교하는 것이므로, 현재 목적에는 Hindsight 단일 기억 엔진을 우선 검토하는 판단을 추가한다. 이전 ai-memory 단일 엔진 권고는 ai-memory 유지 시 통합이 필수는 아니라는 비교로 남긴다. 선정 결과를 사용자에게 넘겨둔 채 최종 설계라고 부르지 않으며, 기존 결정 변경은 사용자의 선택 후 기록한다. 구현·설치·유료 모델 호출·실제 세션 추출은 수행하지 않았다.

## 여러 코딩 에이전트의 Hindsight 공유 검토

[다중 에이전트 지원 검토](https://github.com/Arous/hivemind/wiki/Hindsight-Multi-Agent-Support)에서 Claude Code·Codex CLI·OpenCode의 실제 자동 주입·수집 adapter와 같은 project bank 공유를 확인했다. 전체 tool result 수집, OpenCode 과거 로컬 이력 import, 기본 repo 이름 충돌 등의 한계를 구분한다. 기억 공유와 ai-memory managed workstream의 작업/세션 연속성은 다른 기능이다. 설치·실행 시험은 하지 않았다.
