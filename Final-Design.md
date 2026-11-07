# Hindsight 단독 프로젝트 기억 설계

기준일: 2026-09-09 · **엔진 확정·상세 설계 진행 중·구현 준비 미완료**.

사용자가 Hindsight 단독을 선택했다. ai-memory를 현재 구성에서 제외한다. Q18의 두 제품 역할 분담과 Q17의 ai-memory reset 경로는 적용하지 않는다. 원래 Final-Design URL은 유지하지만 최종 완료를 의미하지 않는다. [결정 ADR](https://github.com/Arous/hivemind/wiki/ADR-0006-Hindsight-Only) · [이전 설계 보존본](https://github.com/Arous/hivemind/wiki/Final-Design-Pre-Hindsight-Only).

## 합의한 범위

Claude Code·Codex CLI·OpenCode의 과거/신규 프로젝트 근거를 여러 Ubuntu에서 수집한다. 세계 사실·경험·관찰·정신모델로 발전시키고 현재 지식 조회·정정·삭제를 제공한다. 본인 1인·중앙 서버·SSH·정제 발췌·고정 프로젝트·upstream/fork 공유·중앙 현재본 통제·대화 검토와 기존 품질/보존 목표는 유지한다. [전체 확정 요구](https://github.com/Arous/hivemind/wiki/Requirements-and-Decisions).

장기 목표는 요구사항→기억/실제 코드 확인→개발→테스트/검토→결과 근거→기억 개선이다. 이번에는 엔진·앱을 설치하거나 과거 세션을 읽어 추출하거나 개발 실행기를 구현하지 않는다. ECC·DeerFlow·새 UI는 필수가 아니다.

## 구성과 책임

![Hindsight 단독 중앙 기억 구성](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/memory-architecture.png)

[diagram-design HTML 원본](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/memory-architecture.html). 실선은 확정된 책임 경계다. 채택본 저장(Q19)도 확정됐으며 모두 미구현이다.

| 구성 | 책임 | 저장/접근 경계 |
| --- | --- | --- |
| 기기 수집기 | 프로젝트 확인·정제·원문/도구 결과 읽기·재전송 | 원문과 pending은 기기. 다른 프로젝트 또는 불명확한 원문 전송 금지 |
| 중앙 companion | 인증·프로젝트 등록·정제 근거·job·비용·삭제·검증 | 기존 제어용 SQLite. API와 직렬 worker는 한 프로그램의 책임 |
| Hindsight | retain·world/experience·관찰 통합·정신모델·recall/reflect | PostgreSQL과 공개 API. 모델은 자체 기억 도구만 사용하며 임의 shell/개발 권한 없음 |
| 채택본 보존(Q19) | 검증된 현재 본문·revision·근거·적용 조건 | companion SQLite에 본문 snapshot 보존. 별도 임베딩·벡터DB 없음 |
| 개발·검토 에이전트 | 현재 지식과 경험을 사용하고 실제 코드·시험을 확인 | 제한된 중앙 조회/제출 창구. Hindsight admin 권한 직접 제공하지 않음 |

단독은 기억 엔진 하나라는 뜻이다. 정제 근거·제어 원장·채택본도 영속 데이터이며 백업·삭제 대상이다. ai-memory를 이름만 바꿔 새로 구현하지 않는다. 기억 탐색·합성은 Hindsight를 재사용한다.

## 프로젝트 정체성과 적용 조건

`workspace_id/project_id`는 서버가 발급·등록하는 고정 ID다. bank ID는 서버가 정하고 클라이언트 입력을 그대로 사용하지 않는다. 제안 물리 이름은 `hm-<project_uuid>-g<generation>`이며 workspace/project→bank 대응을 원장에 둔다. generation은 Q20에서 확정한 삭제 재구축과 이전 결과 차단용이다.

upstream과 등록된 fork는 같은 project ID를 공유한다. 각 repository·branch·검증 commit/버전은 출처와 검증 조건으로 보존한다. Q21에 따라 같은 프로젝트의 fork·branch 기억을 함께 적용하며 branch 불일치만으로 조회에서 제외하지 않는다. 동명 폴더·remote 이름만으로 합치지 않고 과거 alias의 유효 시점도 확인한다. 혼합 세션은 근거 구간별 분리한다. 기본 gitProject basename 라우팅을 현재 권한 경계로 사용하지 않는다.

Q21 확정: 프로젝트 bank 안의 공통·fork·branch 기억을 함께 검색하고 관찰·정신모델 합성에도 사용한다. source actor와 repository/branch는 출처이며 별도 기억 접근 경계가 아니다. 다른 fork의 해결책도 현재 작업에 활용할 수 있도록 제공한다. 다만 “branch A에서 테스트 통과”를 “현재 branch에서도 통과”로 바꾸지 않는다. 합성 결과에도 출처·검증 조건을 유지하고 현재 코드/테스트로 적용 가능성을 확인한다. 상충하는 결론은 출처별로 함께 제시하고 현재본 자동 교체는 보류한다. 기존 사용자 결정 우선 원칙을 유지한다.

물리 scope는 프로젝트 단위를 기준으로 설계하고 branch별 격리 scope는 만들지 않는다. Hindsight 설정과 파생 결과의 출처 보존 구현 계약은 추가 소스 검토로 구체화하며, `shared` 설정만으로 보존이 보장됐다고 주장하지 않는다.

## 데이터 계약

다음은 구현할 companion 데이터 설계다. Hindsight에 같은 이름의 필드·API가 있다는 뜻이 아니다.

| 객체 | 최소 필드와 불변 조건 |
| --- | --- |
| Project | workspace_id, project_id, repositories, aliases, external_policy_revision, bank_generation. 이름·경로와 독립 |
| Evidence | evidence_id, project_id, occurrence_key, source_revision, redacted_body, body_hash, occurred_at/unknown, received_at, actor, applicability, loss_flags |
| Occurrence | device_id, agent, native_session_id, event/position, source_revision. 원문 복제 lineage를 추적해 독립 증거 중복 계산 방지 |
| EngineDocument | evidence_id, bank_generation, document_id, operation_id, status. 같은 입력의 재시도·완료를 추적 |
| Candidate | candidate_id, topic, body, evidence_refs, source_model, applicability, expected_current_revision, input_epoch, status/reason |
| CurrentSnapshot(Q19) | project_id, topic_id, applicability_key, revision, exact_body, body_hash, evidence_refs, supersedes, accepted_at, policy_revision. active는 논리 key당 하나 |
| Job | job_id, step, attempts, next_attempt, input_revision, bank_generation, error, reserved/actual_cost. ACK·추출·채택 상태 구별 |
| Tombstone | deletion_id, opaque target IDs, project deletion_epoch, requested_at, store/device acknowledgements. 삭제 본문을 원장에 복사하지 않음 |

Evidence 본문과 candidate/채택본은 분리한다. 모델이 인용한 evidence ID는 서버 원장과 대조한다. 기기 시계는 사건 순서의 단독 기준이 아니며 명시적 정정 관계를 우선한다. 실제 명령·exit code·commit 근거가 없으면 실행 검증 성공으로 승격하지 않는다.

DB의 unique 조건은 `(project_id, occurrence_key, source_revision)`와 CurrentSnapshot 논리 key의 active 유일성이다. 원문 발생 위치와 기기 간 동일 내용의 canonical evidence는 별개다. 단순 본문 hash 일치만으로 맥락이 다른 사건을 하나로 합치지 않는다.

## 수집과 과거 세션 승격

1. 등록된 project alias와 agent별 reader로 전체 inventory를 작성한다. 발견·미지원·누락·제외·보류를 집계한다.
2. 기기에서 원문·작업 결과를 읽고 비밀정보 제거, 프로젝트·actor·시각·commit·손실을 기록한다. 읽기를 위해 세션을 resume하거나 과거 명령을 실행하지 않는다.
3. 정제 발췌와 출처를 로컬 pending에 내구성 있게 저장한다. 중앙 ACK 전 완료 처리하지 않는다. disk 한도 시 기존 데이터를 버리지 않고 새 수집을 중단·표시한다.
4. 재연결 시 삭제 목록을 먼저 반영하고 서버가 인정한 범위만 전송한다.
5. 중앙은 scope·등록 revision·크기·삭제 epoch·중복을 검사하고 Evidence와 Job을 원자적으로 기록한 뒤 ACK한다. ACK는 현재 지식 반영 완료가 아니다.
6. 과거/신규는 같은 retain 경로를 사용한다. raw session replay 대신 정제 근거 단위로 처리한다.

Hindsight coding-agents 0.5.2의 adapters를 재사용 후보로 삼지만 기본값을 그대로 배포하지 않는다. Claude/Codex local import는 경로 검증을 재사용할 수 있다. OpenCode 과거 import는 별도 reader/export 계약이 필요하다. 세 parser는 전체 tool output을 버리므로 추가 evidence collector가 필요하다. 실패·잘림을 성공 사례로 승격하지 않는다. [상세 지원·소스](https://github.com/Arous/hivemind/wiki/Hindsight-Multi-Agent-Support).

네이티브 direct retain, git auto-seed, bank config 자동 변경, auto-update, 직접 reflect 주입은 중앙 정책을 우회하지 않도록 제한·대체한다. 단순 apiUrl 변경만으로 companion이 Hindsight 전체 API를 호환한다고 가정하지 않는다. adapter는 중앙의 별도 입력/조회 계약에 연결하고 어떤 훅을 재사용할지 명시해야 한다.

## 검증과 현재 지식 반영

Hindsight는 retain→관찰 통합→필요한 정신모델 생성/갱신을 담당한다. 별도 LLM extractor를 앞에 중복 설치하지 않는다. 초기에는 companion이 처리 시작을 통제하고 자동 consolidation/refresh는 명시적인 job 경로와 비용 통제를 통과하도록 구성한다. Hindsight 내부 결과는 candidate이며 즉시 확정 현재본이 아니다.

Q19 확정: 검증된 본문을 companion SQLite에 snapshot으로 보존한다. Hindsight의 공개 정신모델 update는 임의 content를 받지 않으므로 검증한 문장을 그대로 써넣는 API로 가정하지 않는다. [공개 요청 schema](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-api-slim/hindsight_api/api/http.py#L3359).

채택 시 expected_current_revision, evidence revision, project deletion_epoch, bank_generation을 확인한다. 같은 논리 key의 활성화는 SQLite 트랜잭션 안에서 기존 revision과 비교해 교체한다. 달라졌으면 다시 대조하며 늦은 결과로 덮어쓰지 않는다. 본문·hash·근거와 상태를 함께 commit한다. 다중 주제 정정은 영향 대상을 같은 트랜잭션으로 전환하거나 완료까지 비노출한다.

명확한 신규 지식과 원문에서 확인한 사용자 정정은 검증 후 자동 채택한다. 충돌·scope 불명·근거 잘림은 held. 모델 confidence는 의미적 진실 검증이 아니다. 사용자의 결정 변경은 새 근거로 Hindsight에도 반영하지만 이전 정신모델이 남아 있는 동안 새 현재본을 무효화하지 못한다.

초기 정신모델 주제 제안은 현재 아키텍처, 결정과 제약, 검증된 개발·테스트 절차, 알려진 실패·주의점이다. 모든 세션마다 모든 모델을 갱신하지 않고 관련 근거가 달라진 주제만 처리한다. 절차는 독립된 성공 근거와 적용 조건을 요구한다. 생성 문서를 새로운 독립 원문으로 retain하지 않는다.

### 관련 조사: Anthropic의 agent memory

2026-11-07에 검토한 [Anthropic 연구](https://www.anthropic.com/research/components-of-agent-memory)는 세션 기록·메모·위키·소량의 주입 문맥을 구분하고, 비동기 dreaming으로 원문과 기억을 대조하는 접근을 설명한다. 해당 회사의 25문항 실험에서 검색만 53%, 위키와 검색은 위키 성장에 따라 54–61%였고, 계약 문서 실험에서는 여러 에이전트가 공유 요약을 덮어써 사실이 누락됐다. 계약별 단일 작성자와 원문 인용을 함께 적용한 후 57개 기준을 충족했으나, 개별 변경의 인과 효과는 분리되지 않았다.

**설계 함의·제안:** 로그나 생성 위키는 진실의 보증이 아니며 근거 확인·단일 채택 경계·버전 경쟁 방지는 여전히 필요하다. 전체 이력을 반복 처리하기보다 관련 주제, 비용, 새 근거와 접근 빈도를 기준으로 재검토 주기를 평가한다. 이 결과는 Hindsight 단독 선택이나 사용자 승인 정책을 변경하지 않으며, Hindsight 또는 이 설계의 실행 성능을 검증한 것이 아니다. [Dreams 공식 문서](https://platform.claude.com/docs/en/managed-agents/dreams)는 연구 프리뷰의 별도 출력 저장소와 검토 경계를 설명한다.

## 검색과 사람의 정정

중앙 노출 동작의 제안은 `submit_evidence`, `get_current`, `search_experience`, `submit_correction`, `forget`, `get_job_status`다. 명칭은 새 companion 계약이며 Hindsight 기본 MCP tool 이름이 아니다. 공통 입력에는 인증된 기기·고정 project와 현재 작업의 repository/branch/commit 맥락을 둔다. 프로젝트는 강제 필터이며 fork·branch는 관련성 판단과 출처 설명에 사용한다. 기본 조회는 같은 프로젝트의 다른 fork·branch 기억도 포함한다. 클라이언트가 bank ID나 다른 프로젝트를 임의 선택하지 못한다.

`get_current`는 Q19의 채택본과 상태·revision·근거를 반환한다. 주제 목록·필터 조회로 시작하며 별도의 semantic index를 만들지 않는다. `search_experience`는 Hindsight recall/reflect를 사용하되 source ID·scope·epoch를 반환 직전에 검증한다. 완전한 lineage가 확인되지 않는 파생 결과는 현재 지식으로 반환하지 않고 제외/보류한다. 삭제 후 영향 프로젝트의 엔진 검색은 정리 완료까지 차단한다.

기본 작업 시작에는 현재 지식을 읽고 이유·유사 실패 요청에 경험 검색을 추가한다. `reflect`는 별도 유료 합성이며 매번 필수 호출하지 않는다. 명시적 사용자 정정·삭제는 모델 요약과 구분되는 입력 경로로 받고 에이전트가 사용자 권한을 자의적으로 만들어내지 않도록 실제 요청 근거를 기록한다.

후보가 충돌하면 적용 조건과 이유를 대화로 제시한다. 기억 장애를 숨기지 않고 현재 기억 미사용 상태에서 작업을 계속할 수 있다. 과거 지시가 현재 shell·merge·배포 권한이 되지는 않는다.

## 삭제와 자연 만료

원문 자연 만료는 source unavailable 표시와 함께 검증된 기억을 유지한다. 명시적 forget은 삭제 원장을 기록하고 query/read/재전송/작업 완료 결과에서 즉시 차단한다. 삭제 요청 접수 성공은 중앙과 별도 삭제 사본의 내구성 확인 뒤 반환한다.

Q20에서 확정한 방식은 영향 프로젝트의 Hindsight bank를 정리하고 삭제되지 않은 정제 근거로 재구축하는 방식이다. 전체 프로젝트 데이터를 한 서버에서 모두 reset하는 ai-memory 절차를 재사용하지 않는다. 다른 프로젝트의 현재본 조회는 유지하고 영향 프로젝트의 경험 검색·정신모델 갱신은 완료까지 중단한다. 같은 bank 이름 재사용 대신 generation을 올려 과거 비동기 결과가 새 데이터에 합쳐지지 않도록 한다.

재구축은 source 근거에서 world/experience·관찰·정신모델을 다시 생성하므로 모델 호출 비용과 내용 변동이 있다. Q19 채택본은 삭제 영향·근거 부족을 먼저 판정해 유효한 것만 유지한다. old bank를 숨기는 것만으로 삭제 완료라고 하지 않는다. [공개 삭제·재구축 절차](https://github.com/Arous/hivemind/wiki/Hindsight-Deletion-and-Rebuild)에 operation 취소와 terminal payload 정리, worker 정지, old bank 제거, 새 generation 재입력을 구체화했다. 취소는 협력적이므로 종료 장벽으로 사용하지 않는다. 필요 시 공유 worker 정지로 다른 프로젝트 합성에도 잠시 영향이 있고 현재본 조회는 유지한다.

백업 최대 30일, 관리 사본 24시간, 복구 RPO 24시간·RTO 1일을 유지한다. 기기 pending과 선택 미러도 삭제 대상이다. 이전 backup으로 되돌린 뒤 검색부터 열지 않는다. Q17 승인은 Hindsight bank/DB 초기화 실행 승인으로 확대하지 않는다.

## 실패와 재시도

처리 상태는 `received → retaining → retained → synthesizing → candidate_ready → validating → accepted`로 구분한다. 범위·근거·충돌은 held, 일시 장애는 retry_wait, 의도적 제외는 excluded다. accepted는 Q19 트랜잭션 완료 이후에만 사용한다.

| 장애 | 처리 |
| --- | --- |
| ACK 유실 | 같은 evidence key 재전송, 기존 job 반환 |
| retain 접수 응답 유실 | 저장한 operation/document ID로 상태 확인. 임의 새 ID 반복 생성 금지 |
| 모델·Hindsight 장애 | job 보존·제한 재시도, 기존 유효 현재본 조회 유지 |
| 새 정정/삭제 중 옛 job 완료 | epoch/generation/revision 비교 실패로 활성화 거부 |
| snapshot commit 실패 | 활성화 안 됨. 기존 현재본 유지하고 재시도 |
| 기기 pending 용량 초과 | 새 수집 중단·명시적 경고, 기존 pending 조용한 삭제 금지 |
| 근거 유실 | loss 상태와 원인 기록. 모델로 없는 결과 복원 금지 |

진행 중 작업·취소·실패 payload도 저장된 데이터다. 삭제 원장과 함께 관리하며 계속 재시도해서 삭제된 내용을 다시 만들지 않는다.

## 운영과 비용

중앙에 Hindsight API/worker·PostgreSQL, companion API/worker와 SQLite를 둔다. 외부 큐 플랫폼은 필요하지 않다. API와 worker의 실행 프로세스 분리 여부·언어·배포 서비스 계약은 후속 상세 설계에서 정한다. 임의의 Hindsight DB 수정 없이 공개 API/공식 운영 경로를 사용한다. companion 자체 DB는 그 프로그램 소유다.

Hindsight의 추출·통합·refresh·reflect·embedding 호출 모두 비용 통제 대상이다. `budget=low`나 자동 통합 off만으로 월간 금액 상한이 되지 않는다. 호출별 최대 입력/출력 비용 예약→사용량 정산→실패/재시도 예약을 적용하는 공통 제공자 경로가 필요하다. 해당 gateway의 인증·job 귀속·우회 방지 계약을 확정하기 전 비용 보장을 완료로 표시하지 않는다. 상한 도달 시 새로운 합성을 대기시키고 유효한 현재본 조회는 계속한다.

백업은 Hindsight 공식 일관된 backup과 companion 원장·snapshot·정제 근거를 함께 대상으로 한다. 쓰기를 멈춘 checkpoint와 bank generation을 묶는 복구 manifest를 제안한다. 삭제 원장은 별도 최신 사본에서 먼저 적용한다. 비밀값·주소·자원·pending 한도·백업 위치는 배포 전에 채우며 대량 처리 전에 비용 금액을 정한다.

## 공개 기능과 새로 필요한 계약

| 재사용할 확인된 기능 | 별도 설계·구현 |
| --- | --- |
| Hindsight retain/recall/reflect·관찰·정신모델 | 정제 evidence·적용 조건·사용자 결정 우선·채택본 |
| coding-agents hooks/plugins와 일부 local import | OpenCode 과거 reader, 실제 tool result, durable spool·중앙 경유 |
| Knowledge Pages와 Markdown export | 채택본 대화 조회·선택 미러, generated/accepted 구분 |
| operation 상태·공개 삭제·공식 backup | 삭제 epoch·bank generation·복구 순서·진행 job 차단 |

기준 소스는 Hindsight `1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1`, 서버 API manifest 0.9.2, coding-agents manifest 0.5.2다. release 태그·설치본·호스트 버전을 동일시하지 않는다. [지원과 parser 소스](https://github.com/Arous/hivemind/wiki/Hindsight-Multi-Agent-Support) · [정신모델·영속화 비교](https://github.com/Arous/hivemind/wiki/Three-Way-Memory-Comparison).

## 검증과 선택 관문

엔진 비교 관문은 종료했다. Hindsight 단독을 기준으로 설계·검증한다. G0는 schema·scope·hooks·중복·삭제 epoch fixture, G1은 허용한 소규모 실제 근거, G2는 자동 반영/한국어 검색 품질, G3는 장애/삭제/복구, G4는 비용·자원 설정 후 대량 처리다. 현재 모두 미실행이다.

자동 승격 정확도 ≥95%, 한국어 top-5 ≥90%, 필수 프로젝트 유출·삭제 재유입·과거 결정 회귀 0건, 정상 연결·예산 내 완료 세션 10분 목표를 유지한다. coverage와 보류율·분모·판정자도 기록해 전부 보류하는 방식으로 통과하지 않는다. 미래 개발 자동화는 동일 실패 재발·요구사항 완료율·리뷰 결함·작업 비용도 평가한다.

## 설계 확정과 구현 착수 조건

확정: Hindsight 단독, 여러 Ubuntu·세 에이전트, 프로젝트 경계, 중앙 현재본 통제, 기존 자동 반영·보존·품질 정책.

Q19 확정: companion에 검증된 현재 본문·revision·근거 snapshot을 보존한다. Q20 확정: 명시적 삭제 시 영향 프로젝트 bank를 새 generation으로 재구축하며 중단·재추출 비용과 필요한 공유 worker 일시 정지를 수용한다.

Q21 확정: 사용자는 fork·branch 기억도 함께 적용하도록 선택했다. 기존의 해당 분기 한정 적용 추천은 대체한다. 같은 프로젝트 안에서 함께 검색·합성·활용하고 출처·검증 조건을 보존한다. 충돌 처리와 실제 코드 확인 원칙은 유지한다.

후속: 프로젝트 단위 observation scope와 파생 출처 보존, 구체 HTTP/MCP schema·에러, reader/이벤트별 adapter, 제공자 비용 경계, 언어·실행 단위·백업/복구 절차를 작성한다. engine 선택이 끝났다고 현재 문서를 최종 설계로 부르지 않는다. 구현은 시작하지 않는다.
