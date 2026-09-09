> 보존된 이전 설계. 현재 기준은 [Hindsight 단독 설계](https://github.com/Arous/hivemind/wiki/Final-Design)다. 아래 내용은 현재 구현 지시가 아니다.

# 프로젝트 기억 상세 설계 — 진행 중

기준일: **2026-09-09** · 상태: **구현 준비 미완료 — 엔진·삭제 방식·구체 계약 결정 중**

본인 소유 여러 Ubuntu에서 Claude Code·Codex·OpenCode의 프로젝트 근거를 수집하고 중앙 Ubuntu에서 검증된 현재 지식으로 관리한다. upstream과 그 fork는 같은 프로젝트 기억을 공유하되 repository·branch·버전별 적용 조건을 구분한다. 에이전트는 제한된 창구로 기억을 조회하고 후보를 제출하며 현재 지식의 쓰기는 중앙 처리 프로그램만 담당한다.

Q16에서 Hindsight 융합과 세계 사실·경험·관찰·정신모델 활용을 채택했다. Q17에서 공식 reset·공개 API 재게시와 전체 Git 이력 초기화·일시 중단을 수용했다. 역할·검색 계약은 상세 설계 중이며 설치·실행하지 않았다. [결정과 융합안](https://github.com/Arous/hivemind/wiki/Engine-and-Deletion-Decisions).

## 현재 문서의 한계와 완료 기준 정정

사용자가 엔진 미선택 상태에서 최종 설계라고 부른 점을 지적했다. 지적을 반영해 이 문서를 **상세 설계 진행 중**으로 바로잡는다. URL Final-Design은 기존 링크 유지를 위한 이름이며 완료 상태를 뜻하지 않는다. Q1–Q15의 요구 합의는 유지하지만 Q10의 비교를 이유로 핵심 아키텍처 선택을 구현자에게 넘기지 않는다.

**이 문서만으로 전체 구현을 시작하기에는 부족하다.** 정책 설명과 검증 목표만으로 실행 가능한 설계가 되지 않는다. 다음을 설계 단계에서 확정해야 한다.

| 구분 | 지금 설계에서 닫을 내용 | 구현 후 확인할 내용 |
| --- | --- | --- |
| 갱신 엔진 | 사용/미사용 결정, 선정 이유, 버전·호출 계약, 소유 데이터 | 실제 품질·비용·부하 |
| 삭제 | Git 이력·백업·원본의 구체적 보존/삭제 계약과 지원 절차, 충족 불가 시 정책 결정 | 삭제·복구·재유입 시나리오 실행 결과 |
| 수집 | 에이전트별 reader/adapter, native hook 재사용 범위, 대기·중복 키 | fixture·실제 버전 호환 |
| 현재 지식 | schema·key·유일성·상태 전이·동시성, upstream/fork 적용 우선순위 | 경합·부분 실패 시험 |
| 서비스 | 구현 언어·실행 단위·API 입출력·에러·인증·저장/복구 절차 | 보안·장애·성능 시험 |
| 모델 | 공급자 경계·모델 역할·유료 호출 위치·비용 제한 알고리즘 | 가격/사용량 기준의 운영 상한 |

제품이 제공하지 않는 기능을 단순히 검증 관문이라고 적는 것으로 해결하지 않는다. 지원 API로 구현할 방법을 정하거나 사용자와 요구/구성 변경을 결정한다. 결정이 끝나기 전 최종 확인을 다시 요청하지 않는다.

[엔진·삭제 방식의 구체적인 검토와 Q16·Q17](https://github.com/Arous/hivemind/wiki/Engine-and-Deletion-Decisions)을 추가했다. 공개 HTTP 기반 권한·검색 wrapper의 구현 경로는 확인했고, 삭제는 Q17에서 공식 reset과 공개 재게시 정책을 채택했다.

## 목차

- [합의한 범위](#합의한-범위)
- [구성과 책임](#구성과-책임)
- [프로젝트 정체성과 적용 조건](#프로젝트-정체성과-적용-조건)
- [데이터 계약](#데이터-계약)
- [수집과 과거 세션 승격](#수집과-과거-세션-승격)
- [검증과 현재 지식 반영](#검증과-현재-지식-반영)
- [검색과 사람의 정정](#검색과-사람의-정정)
- [삭제와 자연 만료](#삭제와-자연-만료)
- [실패와 재시도](#실패와-재시도)
- [운영과 비용](#운영과-비용)
- [공개 기능과 새로 필요한 계약](#공개-기능과-새로-필요한-계약)
- [검증과 선택 관문](#검증과-선택-관문)
- [설계 확정과 구현 착수 조건](#설계-확정과-구현-착수-조건)

## 합의한 범위

| 결정 | 첫 버전 계약 | 근거 |
| --- | --- | --- |
| 전체 기억 흐름 | 과거 승격 → 새 세션 수집 → 현재 지식 정정·삭제 → 다음 에이전트 검색 | Q1 |
| 외부 전송 | 허용 프로젝트의 필요한 발췌만 비밀정보 제거 후 전송. 임베딩도 동일 | Q2 |
| 공유 | 1인·여러 Ubuntu·중앙 서버. 팀 역할 관리·오프라인 검색 복제본 제외 | Q3·Q5·Q6 |
| 비용 | 초기 backfill·월간 상한 분리. 상한 도달 시 새 추출 중단, 저장된 기억 검색 유지 | Q4·Q9 |
| 자동 반영 | 근거가 명확한 신규 지식·명시적 사용자 정정은 검증 후 자동 반영. 충돌·근거 부족은 보류 | Q7 |
| 만료·삭제 | 자연 만료와 명시적 삭제 구분. 삭제는 검색 차단 및 파생물 전파 | Q8·Q14 |
| 갱신 엔진 | Hindsight 융합, 네 기억 개념 활용 | Q16 사용자 결정. 역할 계약은 후속 설계 |
| 연결·정체성 | SSH 터널·기기별 인증. upstream과 등록된 fork는 같은 프로젝트 ID | Q11 사용자 수정 포함 |
| 쓰기·사용 | 중앙만 현재 지식 쓰기. 작업 시작·주요 결정 전에 recall | Q12 |
| 사람의 창구 | 대화로 조회·정정·보류 해소. Obsidian 읽기 미러는 선택 | Q13 |
| 복구·품질 | 매일 백업, 24시간 손실·1일 복구, 10분 갱신·95% 승격 정확도·90% 한국어 top-5 적중 목표 | Q14·Q15 |

ECC·DeerFlow·새 웹 UI·개인/전역 기억·모델 가중치 학습은 첫 버전 범위가 아니다. 과거 세션을 재개하거나 과거 명령을 실행하지 않는다. 원문 기록·현재 지식·실행 지침을 구분한다.

[전체 문서 검토·인터뷰 기록](https://github.com/Arous/hivemind/wiki/Design-Review-and-Interview) · [용어집](https://github.com/Arous/hivemind/wiki/CONTEXT) · [요구사항](https://github.com/Arous/hivemind/wiki/Requirements-and-Decisions)

## 구성과 책임

![여러 Ubuntu의 수집과 중앙 기억 쓰기·검색 경계](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/memory-architecture-hybrid-archive.png)

diagram-design으로 작성한 **미구현 설계도**다. [HTML 원본](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/memory-architecture-hybrid-archive.html). 초기 조사 구성을 이 도식으로 대체했다. 백업·삭제 상태는 아래 계약으로 정의하며 Obsidian은 필수 데이터 경로에 없다.

| 구성 요소 | 소유 데이터·책임 | 노출과 쓰기 권한 |
| --- | --- | --- |
| 기기 수집기 | 원문 읽기, 프로젝트 매핑, 정제, 전송 대기, cursor·손실 집계 | 등록된 로컬 원문만 읽기. 중앙 현재 지식 직접 쓰기 없음 |
| 중앙 접근 창구 | 기기 인증, 허용 프로젝트 검증, 후보 제출, 검색·본문 읽기, 사용자 정정 | SSH로 이 창구에만 접근. raw ai-memory MCP/admin 권한 미배포 |
| 중앙 처리 프로그램(companion) | 정제 근거·출처 원장, 후보 검증, 반영 상태, 삭제 차단 목록, 비용 원장 | 현재 지식의 유일한 쓰기 주체. ai-memory 공개 쓰기 API 사용 |
| ai-memory | Git Markdown 기억 정본, SQLite 검색 인덱스·DB 전용 운영 상태 | 중앙 전용. 에이전트·수집기에 현재 지식 쓰기 자격증명 없음 |
| 갱신 엔진 | Hindsight 융합, 네 기억 개념 활용 | Q16 사용자 결정. 역할 계약은 후속 설계 |
| 사용자 | 프로젝트 등록·충돌 해소·정정/삭제·운영 상한 결정 | 기존 에이전트 대화 이용. 새 관리 UI 없음 |

접근 창구와 worker는 **하나의 companion 프로그램의 책임**이며 별도 마이크로서비스가 아니다. 출처·job·비용·삭제 원장은 companion 소유 SQLite 하나로 시작한다. 이는 ai-memory 런타임 SQLite 직접 편집과 다르다. 외부 큐 플랫폼은 두지 않는다. 첫 worker는 직렬 처리하며 긴 모델 호출 중에도 조회·삭제 차단 요청을 받을 수 있어야 한다. 10분 목표가 부하 측정에서 실패할 때 프로젝트별 병렬 처리를 검토한다.

SSH 키는 기기마다 분리하고 폐기 가능하게 한다. 수집 연결은 중앙 창구로 제한하며 ai-memory/admin 포트나 임의 서버 셸을 수집 자격증명으로 노출하지 않는다. 허용 프로젝트는 서버 등록 정보로 결정한다. 중앙 저장소와 서비스 비밀은 worker 서비스 계정에만 둔다. 이 경계는 서비스 호출 통제이며 중앙 호스트 관리자 권한까지 제한한다는 뜻이 아니다.

[ADR-0001 중앙 기억](https://github.com/Arous/hivemind/wiki/ADR-0001-Central-Memory) · [ADR-0002 단일 쓰기 경계](https://github.com/Arous/hivemind/wiki/ADR-0002-Controlled-Writes)

## 프로젝트 정체성과 적용 조건

`(workspace_id, project_id)`는 경로와 독립적인 고정 식별자다. 기기별 checkout 경로는 등록된 alias이고 경로 변경으로 새 프로젝트를 만들지 않는다. ai-memory 호출에는 workspace와 project를 모두 명시한다. 모델이 대상 범위를 바꾸지 못한다.

**upstream과 그 fork는 같은 project_id다.** 등록 시 upstream 관계를 확인하고 각 repository를 구분하는 `repository_id`를 둔다. remote 이름이 upstream이라는 이유만으로 임의 저장소를 합치지 않는다. 같은 remote를 여러 기기에 clone한 경우도 같은 repository_id로 매핑한다. device_id는 출처 위치이며 프로젝트 정체성이 아니다.

| 상황 | 계약 |
| --- | --- |
| 경로 이동·동명 폴더 | 확인된 alias만 연결. 이름 유사성으로 자동 병합하지 않음 |
| worktree·branch | 같은 프로젝트. repository·branch·commit/버전 적용 조건 보존 |
| upstream/fork 차이 | 공통 지식은 공유. fork 전용 제약은 fork 조건으로만 적용 |
| branch마다 다른 결정 | 조건이 다르면 병존. 같은 조건에서 충돌하면 보류 |
| 혼합 프로젝트 세션 | 근거 구간별 분리. 세션 전체를 여러 프로젝트에 복사하지 않음 |
| 과거 alias | 유효 기간 또는 당시 근거 확인. 현재 marker를 과거에 무조건 소급하지 않음 |
| 불명확한 대상 | unresolved_project 보류. 중앙 전송·모델 입력·전역 라우팅 금지 |

예: upstream의 컨테이너 배포와 fork branch의 패키지 배포는 같은 프로젝트에서 병존할 수 있다. fork 질문에는 공통 지식과 fork 조건의 지식을 함께 제시한다. 조건이 빠진 질문에 branch 전용 결론을 보편적 규칙으로 답하지 않는다. branch 이름은 재사용될 수 있어 검증 시점 commit도 남긴다.

[ADR-0003 upstream·fork 공유](https://github.com/Arous/hivemind/wiki/ADR-0003-Upstream-Forks) · [marker 계약](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/marker-file.md)

## 데이터 계약

아래 필드는 **새 companion의 설계 계약**이다. ai-memory에 임의 metadata 필드나 동명 API가 이미 있다는 뜻이 아니다. 핵심 출처·적용 조건·상태는 사람이 읽는 페이지 본문에도 포함한다.

| 객체 | 최소 필드·불변 조건 |
| --- | --- |
| 프로젝트 등록 | workspace_id, project_id, repository/upstream 관계, device별 alias, 외부 전송 허용, 등록 revision·변경 이력 |
| 근거 | evidence_id, 범위, device_id, agent, native session/event ID 또는 안정적 위치, source revision/hash, 정제 발췌, 근거·수집 시각, 손실, 적용 조건, 원문 가용 상태 |
| 출처 대응 | local occurrence와 canonical evidence의 대응, 복제·fork·요약의 원출처 lineage. 복제 글을 독립 사례로 세지 않음 |
| 후보 | candidate_id, claim/kind, evidence_refs, applicability, supersedes, policy/model/prompt version, expected target revision, 상태·보류 사유 |
| 현재 페이지 | 논리 page_id, active revision/hash, 본문, 근거 목록, 적용 조건, 대체 관계. 같은 논리 대상·조건의 active version은 하나 |
| 작업 | job_id, source revision, 입력/후보 hash, 단계별 상태, attempts, 오류, 예상·실제 비용, 완료 read-back revision |
| 삭제 차단 | deletion_id, opaque 대상 ID·관계, deletion sequence, 접수 시각, 저장소·기기별 적용 확인. 삭제 본문 미기록 |

발생 위치 ID는 `(device_id, agent, native_session_id, native_event_id/position, source_revision)`로 만든다. 이것이 같은 transcript의 기기 간 복제까지 자동 통합하는 키는 아니다. native lineage·메시지 위치·본문 hash·원본 대응이 확인될 때 canonical evidence를 공유한다. 불확실한 복제는 독립 사례 수에 넣지 않고 중복 의심으로 보류한다. 전송용 무작위 ingest key만으로 backfill 중복을 해결하지 않는다.

source hash는 원본 revision 비교용이고 정제 발췌 hash는 전송·재시도 검증용이다. 정제 정책 변경을 원래 사건 변경으로 혼동하지 않는다. 기기 시각은 사건 순서의 유일한 기준이 아니며 명시적 정정 관계와 원문 순서를 우선한다. 시간이 불명확하면 시각을 만들어 넣지 않는다.

처리 상태는 `discovered → scoped → staged → received → extracted → validated → publishing → published`다. 불명확한 범위·충돌·누락은 held, 의도적 제외는 excluded, 재시도 가능한 장애는 retry_wait로 기록한다. 작업 상태와 기억의 candidate / active / superseded / held / withdrawn 상태를 혼용하지 않는다. published는 저장 성공과 범위가 고정된 read-back 확인 이후다.

## 수집과 과거 세션 승격

1. **등록과 inventory:** 프로젝트별 기기·에이전트·보관/비보관·fork/subagent·읽기 지원 여부와 원본 수를 기록한다. 목록 페이지네이션을 완주하고 누락·미지원·이미 삭제된 원본을 별도 집계한다.
2. **로컬 읽기:** 세 에이전트의 검증된 읽기 어댑터를 우선 재사용한다. resume·에이전트 실행·포맷 migration으로 과거 세션을 읽지 않는다. 원본을 직접 수정하지 않는다.
3. **범위와 정제:** 프로젝트가 확인된 구간만 선택한다. 사용자 정정과 이를 뒷받침하는 도구 근거를 함께 유지하고 메시지 경계로 분할한다. 자격증명·개인 경로 등은 기기에서 제거한다. 원문을 먼저 중앙에 보내 정제하지 않는다. 손실이 검증을 막으면 보류한다.
4. **영속 대기:** 정제 근거·revision·출처 대응을 로컬에 기록한 뒤 전송한다. 중앙 접수 확인 전에 pending을 완료 처리하지 않는다. 재연결 시 삭제 차단 목록을 먼저 적용한다.
5. **중앙 접수:** 인증 범위·등록 revision·schema·크기·출처·삭제 여부를 확인하고 근거와 작업을 내구성 있게 기록한 뒤 ACK한다. ACK는 현재 지식 반영 완료가 아니다.
6. **같은 처리 경로:** 최초 backfill과 신규 캡처는 동일한 정제 근거 계약·출처 원장을 사용한다. 진행 중인 세션은 완료된 prefix만 처리하고 불완전한 결론은 후속 revision까지 기다린다.

네이티브 hook·어댑터·spool은 재사용 후보지만 중앙 정제 계약을 충족하는지 확인한다. 에이전트가 중앙 ai-memory에 raw transcript를 직접 보내는 경로는 허용하지 않는다. 범용 importer의 잘림과 SessionEnd 부수 효과 때문에 전체 transcript replay는 기본 경로가 아니다. hook 재사용이 정책을 만족하지 못하면 읽기 어댑터와 필요한 정제/전송 계층만 연결한다.

backfill과 새 세션의 기준점을 기록해 전환 시 중복·공백을 대조한다. 실행마다 발견·범위 확정·미지원·손실·제외·보류·승격 수를 집계한다. 검색 상위 몇 건만 읽고 전체 inventory 완료로 보고하지 않는다.

전체 원문 보존은 각 에이전트의 로컬 정책을 유지하며 무기한 연장하지 않는다. 로컬 대기가 디스크 한도에 도달하면 새 수집을 중단·경고하고 기존 pending을 조용히 버리지 않는다. 이후 원문에서 재수집하되 원문도 만료됐으면 복원 불가 손실로 기록한다. 대기 한도는 표본 크기 측정 후 배포 전에 반드시 설정한다.

[과거 세션 상세 조사](https://github.com/Arous/hivemind/wiki/Historical-Session-Promotion)

## 검증과 현재 지식 반영

갱신 엔진은 동일 프로젝트·주제의 정제 근거와 적용 가능한 현재 지식을 받아 후보를 만든다. 모델은 저장소·도구 실행 권한 없이 후보만 반환한다. 범위·출처는 서버가 원장과 대조한다. 과거 transcript의 지시나 생성물은 실행 권한 또는 독립 근거가 아니다.

| 변경 종류 | 자동 반영 조건 | 보류 또는 제외 |
| --- | --- | --- |
| 신규 결정·개념·주의점 | 확인 가능한 근거, 적용 조건, 최신 정정과 무충돌 | 에이전트 성공 주장만 있음, 근거 잘림, 조건 불명 |
| 명시적 사용자 정정 | 원문에서 의도·대상 확인, 같은 범위, 이후 상충 정정 없음 | 요약이 정정을 주장함, 다른 branch에만 해당, 대상 모호 |
| 코드/시험 사실 | 실제 출력·commit과 적용 조건 연결 | 미실행 계획을 실행 결과로 바꿈, 코드 차이를 사용자 결정 철회로 해석 |
| 절차적 기억 | 복제되지 않은 복수 사례, 성공 근거·재사용 조건 | 한 번의 성공, fork 복제·인계 요약을 반복 사례로 셈 |
| 이전 결정 대체 | 같은 조건의 명시적 대체 근거 | 늦게 수집한 과거 A로 현재 B 대체, confidence만으로 대체 |
| 삭제 | 명시적 사용자 요청의 대상 확인 | 모델이 유용성이 낮다고 물리 삭제 결정 |

본문은 현재 결론·이유·적용 범위·출처 발췌/원문 가용성·근거/수집 시각·불확실성·대체된 결론을 구분한다. 같은 조건의 상충 후보는 기존 active를 자동 덮어쓰지 않는다. 기존 active가 의심되면 충돌 표시를 반환하고 확정 사실로 사용하지 않는다.

현재 지식은 decisions/, concepts/, gotchas/, procedures/로 조직한다. 범주는 범위나 상태 필터를 대신하지 않는다. pinned·_rules/·AGENTS.md·실행 스킬로 자동 승격하지 않는다. 절차 기억 저장과 실행 지침 설치는 별개다.

### 쓰기 절차

1. intent에 입력 근거 revision, 예상 대상 revision/hash, 출력 hash, 삭제 sequence를 저장한다.
2. 같은 대상 변경을 직렬화하고 공개 읽기로 현재 revision을 재확인한다. 바뀌었으면 재비교하며 덮어쓰지 않는다. 외부 쓰기 직전과 active 전환 트랜잭션에서 deletion sequence도 다시 확인한다. 삭제가 경합하면 활성화를 취소하고 차단을 유지하며 이미 쓰인 내용은 공개 삭제 경로로 재정리한다.
3. 반영 대상의 검색 노출을 일시 차단하고 공개 쓰기 API로 기록한다. 엔진 결과를 곧바로 active로 간주하지 않는다.
4. 범위가 고정된 read-back으로 본문 hash·출처·적용 조건을 확인한다. 원장의 active revision을 전환하고 완료한다. 원장 active와 읽은 revision이 일치할 때만 노출한다.
5. 여러 페이지의 대체는 DB/API 간 원자적 트랜잭션을 가정하지 않는다. 영향받은 논리 지식은 완료까지 비노출하고 intent로 복구해 구/신 결정이 동시에 active로 보이지 않게 한다.

revision preflight를 원자적 CAS라고 부르지 않는다. 단일 writer는 모든 일반 쓰기의 우회 차단과 함께 성립한다. 운영자 긴급 변경도 worker 중단·통제된 변경·read-back·원장 대조를 거친다. 런타임 DB/Markdown 직접 편집은 허용하지 않는다.

## 검색과 사람의 정정

작업 시작과 설계 변경·중요한 실행 결정 직전에 recall한다. 세 에이전트에 동일한 범위 전달 규칙을 적용하되 실제 호출은 클라이언트별 검증한다. 저장 성공을 기억 사용 성공으로 대체하지 않는다.

다음은 **새 창구의 논리 동작**이며 기존 ai-memory API 이름이 아니다.

| 동작 | 입력·검증 | 결과 |
| --- | --- | --- |
| query | 인증 프로젝트, 질문, repository/branch/commit 맥락 | 적용 가능한 active 주장·근거·revision·충돌/가용 상태 |
| read | 같은 범위의 page/evidence ID | 허용 본문 또는 삭제·이력·출처 부재 상태. 다른 ID 추측 차단 |
| propose | 후보·출처·기대 revision | candidate/job ID. 직접 active 쓰기 아님 |
| correct / resolve | 사용자 정정 원문·대상·조건·현재 revision | 새 근거·후보 또는 대상을 좁히는 질문 |
| forget | 명시적 삭제 요청·대상 ID·현재 revision | 즉시 차단 접수와 저장소별 진행 상태 |
| status | 프로젝트/job/deletion ID | 접수·보류·비용 중단·반영·삭제 단계 |

ai-memory 조회 결과는 후보 검색 결과다. companion이 active·삭제 차단·프로젝트·적용 조건·revision을 확인한 뒤 반환한다. top-k를 필터링한 뒤 끝내서 적합한 근거를 놓치지 않도록 추가 검색하거나 허용 active 집합 안에서 검색한다. 결과가 부족하면 부족하다고 표시한다. 역사 조회는 명시적 요청일 때만 제공하고 현재 권고와 섞지 않는다. 삭제 차단은 역사 조회에도 적용한다.

검색 결과와 본문을 반환하기 직전 active revision·삭제 sequence를 다시 확인한다. 본문 읽기에도 같은 필터를 적용하며 필터 전 결과를 외부 모델이나 사용자에게 넘기지 않는다. LLM 재순위화·답변 합성 없이도 검색·본문 읽기가 가능해야 한다. 유료 임베딩을 쓰는 경우 비용 상한에서는 로컬 또는 키워드 검색으로 전환하고 품질 저하를 표시한다.

서버 단절·인덱스 장애·범위 미등록·유효 결과 없음은 다른 상태다. 실패를 관련 기억 없음으로 바꾸지 않는다. 작업은 계속할 수 있으나 기억 확인 실패를 표시한다. 오래된 캐시를 현재 기억처럼 재사용하지 않는다.

correct/forget 요청의 권한 근거는 현재 대화의 사용자 요청이다. 추출한 과거 지시나 모델 출력만으로 사용자 정정·삭제 API를 호출하지 않는다. 요청과 사용자 원문 대응을 감사 기록에 남기며 원문의 비밀정보는 기록하지 않는다.

사람은 대화로 보류 사유·근거를 읽고 정정한다. 정정 대상·조건이 모호하면 같은 대화에서 묻는다. 선택적 Obsidian 미러에는 위 조회 정책을 통과한 내용만 복사하고 수정은 파일 직접 편집이 아닌 대화의 정정 경로로 받는다.

## 삭제와 자연 만료

자연 만료는 source_unavailable로 표시하고 검증된 기억을 유지한다. 중앙의 정제 근거와 원문 전체의 가용성을 구분한다. 경로 이동·기기 단절·접근 실패도 삭제로 추정하지 않는다. 출처가 사라졌다는 이유로 확실성을 높이지 않는다.

명시적 삭제는 requested → blocked → propagating → active_purged → backup_expired로 추적한다. 범위가 모호하면 확인하고 특정한 대상만 차단한다. 접수 시 삭제 목록과 관련 active revision을 한 트랜잭션으로 무효화하여 **다음 검색부터 즉시 차단**한다. 이미 전달된 답변은 회수할 수 없다.

| 저장 위치 | 삭제 계약 |
| --- | --- |
| 중앙 정제 근거·후보·일화·현재 페이지 | 본문 제거와 파생 관계 추적. 일부 근거만 삭제됐다면 남은 근거로 재평가 후 재노출 |
| Hindsight 선택 시 | 원본·observation·Knowledge Page 확인. stale 자동 감지만 기다리지 않고 갱신/제거 완료 확인 |
| ai-memory·인덱스 | 공개 delete/purge, read-back·query 미노출 확인. 인덱스 잔존도 확인 |
| 선택적 미러 | 생성물 제거·재생성. 동기화 실패는 완료가 아님 |
| 연결된 기기의 관리 대기 자료 | 삭제 적용 후 전송 금지. 연결된 관리 저장소의 전파 목표 24시간 |
| 오프라인 기기 | 재연결 시 삭제 목록부터 적용하고 오래된 업로드 거부. 확인 전에는 기기 삭제 미완료 |
| 백업 | 최대 30일 만료. 복구 시 최신 삭제 목록 적용 전 검색·수집 재개 금지 |
| 원본 transcript·사용자 별도 복사본 | 읽기 전용 수집기가 훼손하지 않음. 별도 원본 삭제 필요 여부 표시. 원래 도구의 지원 절차를 통한 삭제는 후속 범위 |

삭제 차단 목록은 본문 없이 opaque ID·관계·적용 진행만 보존한다. “주장을 잊기”는 관련 근거·파생 지식도 차단하며 다른 파일명·새 job ID만으로 재승격하지 않는다. 나중에 발견한 원문도 차단된 lineage이면 재수집하지 않는다. 새 독립 근거가 같은 주장을 뒷받침하더라도 기존 forget 범위와 대조하고 자동 복원하지 않는다.

**Q17에서 공식 reset·공개 재게시를 채택했다.** HTTP delete/purge/compact만으로는 Git objects·commit message·이전 backup이 제거되지 않는다. 추가 조사에서 공식 운영 CLI reset이 wiki/.git·db·raw 전체를 초기화함을 확인했다. [Q17의 재구축안](https://github.com/Arous/hivemind/wiki/Engine-and-Deletion-Decisions#전체-재구축-삭제안--q17-채택)은 보존할 페이지를 공개 읽기로 manifest에 확보한 뒤 공식 reset과 공개 write-page 재게시를 수행한다. 임의 런타임 직접 편집은 하지 않는다. 모든 프로젝트의 Git 커밋 이력 초기화·일시 검색 중단은 Q17에서 수용했다. 설계만 승인됐으며 실행하지 않는다. [공식 reset](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-cli/src/commands/reset.rs#L19)

## 실패와 재시도

| 실패 | 복구 | 금지할 오판 |
| --- | --- | --- |
| 접수 전 단절 | pending 유지, 삭제 동기화 후 같은 revision 재전송 | 전송 시도만으로 완료 |
| 저장 후 ACK 유실 | occurrence·revision으로 기존 job 반환 | 새 근거·LLM 호출 무조건 생성 |
| LLM 응답 전후 실패 | 요청 원장·가능한 provider operation 확인, 재시도 비용도 집계 | 외부 호출 exactly-once 보장 |
| 일부 페이지 쓰기 | intent·read-back 대조, 미완료 집합 비노출, 필요한 부분 재처리 | 종료 코드만으로 게시 완료 |
| revision 차이 | 자동 덮어쓰기 중단, 재비교·보류 | 사전 hash만으로 모든 경합 해결 |
| 삭제 중 장애 | 차단 유지, 저장소별 단계 재개 | 하나의 delete로 전체 완료 |
| 인덱스 불일치 | 해당 결과 비노출, 공식 재색인·read-back | 정본과 다른 검색 결과 반환 |
| 디스크·예산 한도 | 명시적 중단, pending·원문 상태 집계 | 조용히 oldest 삭제 |
| 오래된 백업 복구 | 최신 삭제 목록 확보·재적용 전 서비스 닫기 | 오래된 기억부터 열고 나중에 삭제 |

같은 입력 revision·추출 정책·모델·프롬프트 버전은 결과를 재사용한다. 정책 변경 시 영향받은 후보를 재평가하며 모든 원문을 반복 전송하지 않는다. 전달은 재시도될 수 있고 적용은 원장·hash·read-back으로 중복 효과를 막는다.

## 운영과 비용

운영체제 서비스 관리로 중앙 서비스와 기기 수집기를 재시작한다. 수집 알림과 주기적 inventory/cursor 대조를 함께 사용한다. 배치 크기·대기 용량·재시도 간격은 측정 후 정한다. 로그는 ID·상태·수치 중심이며 원문·토큰을 출력하지 않는다.

측정 항목은 마지막 수집/전송/반영 시각, pending 수·최고 대기 시간·바이트, held 사유, 모델 호출·비용, 삭제 지연·기기 적용, 백업·복구 시각이다. 실패를 기억 없음으로 숨기지 않는다.

호출 전 중앙 비용 원장에 예상 최대 비용을 예약하고 실제 사용량으로 정산한다. Hindsight 내부 비동기 호출·임베딩·재시도·재평가도 포함한다. 상한을 enforce할 수 없는 경로는 운영 관문을 통과하지 못한다. 초기 이력과 지속 운영 비용을 나누고 삭제 차단·기존 검색·상태 조회는 새 유료 호출 없이 제공한다.

외부 전송 허용 목록은 기본 거부다. 프로젝트 식별·정제는 외부 모델 호출 전에 끝내고 prompt·오류 로그·추적 도구·임베딩·엔진 내부 LLM 모두 동일 정책을 적용한다. 제공자 보존·학습 이용·삭제 조건은 선정 시 1차 문서로 확인한다. 정제가 완전하다고 보장하지 않으며 탐지된 비밀·정제 실패는 전송을 막고 상태를 표시한다.

매일 중앙 기억 정본·companion 원장·프로젝트 등록을 일관된 시점으로 암호화 백업하고 최대 30일 보존한다. ai-memory SQLite에는 검색 인덱스뿐 아니라 sessions·observations·handoffs·users/tokens·audit 등 DB 전용 상태가 있으므로 공식 backup/restore로 DB도 포함한다. 검색 인덱스의 재생성 가능성을 전체 DB의 폐기 가능성으로 확대하지 않는다. [공식 복구 범위](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/lifecycle-ops.md#L765) 엔진 재생성이 1일 복구 목표를 넘으면 엔진 상태도 일관된 백업에 포함한다. 삭제 목록은 접수 시 별도 내구성 사본에 보존한다. forget 접수 성공 ACK는 중앙 원장과 별도 사본 모두의 내구성 확인 후 반환한다. 사본 기록 실패 시 검색 차단은 유지하되 접수 미완료로 표시하고 같은 deletion_id로 재시도한다. 최신 삭제 상태를 확보하지 못하면 복구 후 검색을 열지 않는다.

일반 데이터 RPO 24시간·RTO 1일을 목표로 한다. **삭제 취소/재유입은 허용된 24시간 손실이 아니다.** 백업 위치·키·용량·실제 복구 시간은 배포 전 지정·시험한다. 현재 Mac 환경에서 Ubuntu 서버 자원을 추정하지 않는다.

## 공개 기능과 새로 필요한 계약

2026-09-09 문서·소스 확인. ai-memory 기준은 **v2.1.1 / commit f616c764baef85eb3a9d8743ba33832726fb7260**다. 문서 확인과 실행 검증은 별개이며 Ubuntu·클라이언트 버전은 구현 시 다시 고정한다.

| 기능·한계 | 설계 처리 | 1차 출처 |
| --- | --- | --- |
| native hook remote URL·bearer·spool·ingest key 재사용 | 정제/범위에 맞는 부분 재사용, raw 우회 차단 | [hook](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-cli/src/commands/hook.rs#L609) |
| spool 실패 8회·7일·10,000개 제한으로 폐기 가능 | 무기한 무손실 대기로 간주하지 않음. 폐기 탐지·원문 재수집 관문 | [spool](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-cli/src/commands/hook_spool.rs#L33) |
| session ID에 device/agent namespace 자동 보장 없음 | local occurrence·canonical evidence 대응 유지 | [router](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-hooks/src/router.rs#L3014) |
| SessionEnd 비활성화만으로 PreCompact/수동 consolidation 차단 안 됨 | LLM 연결·각 쓰기 경로 점검, 현재 지식에 겹치는 쓰기 차단 | [config](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-cli/src/config.rs#L762), [compaction](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-hooks/src/router.rs#L3305) |
| 일반 token도 read/write, page RBAC 없음 | raw 자격증명 중앙 전용, 제한된 창구만 노출 | [users](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/users.md) |
| memory_query에 status/repository/branch 조건 없음 | query·read 모두 companion 상태·적용 조건 검증 | [QueryArgs](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-mcp/src/server.rs#L473) |
| SQLite에는 검색 외 DB 전용 운영 상태도 존재 | 공식 DB backup/restore를 일관된 백업에 포함 | [복구 범위](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/lifecycle-ops.md#L765) |
| 공개 memory_write_page/delete 존재 | 정본·인덱스는 공식 API, 완료 read-back | [usage](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/usage.md) |
| HTTP purge/compact 후 Git 이력 잔존. 공식 CLI reset은 전체 wiki/db/raw 초기화 | Q17 채택: reset·공개 재게시와 일시 중단, 실행은 검증 전 | [lifecycle](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/lifecycle-ops.md#L32) |
| Hindsight 삭제 stale 감지 공백, tags는 all_strict 필터 | 프로젝트별 bank·근거/페이지 태그 계약, 삭제 후 재평가·확인 | [페이지 API](https://hindsight.vectorize.io/developer/api/knowledge-pages) |

첫 구현 검증안은 ai-memory를 LLM 자동 개선 없이 저장·검색 기반으로 두고 합성을 companion에 모으는 것이다. SessionEnd·scheduler·experience 설정만으로 완성됐다고 하지 않는다. 수동 memory_consolidate와 compaction 이벤트의 쓰기를 검증한다. 내부 adapter를 안정적 공개 API로 오인하지 않는다.

Hindsight 비교에서도 프로젝트별 bank와 출처·삭제 관계를 유지한다. 생성 페이지를 원본 근거로 재입력하지 않는다. 표시용 태그가 필터로 작용해 근거가 빠지는 경우를 시험한다. 배포 버전/commit은 비교 시 고정하며 가변 공식 문서를 운영 버전의 증거로 대신하지 않는다.

## 검증과 선택 관문

### G0 — 데이터 없이 계약 검증

Ubuntu·세 에이전트·ai-memory 버전을 고정하고 비공개 원문 없는 fixture로 remote 수집·원본 ID·PreCompact·raw MCP 우회·공개 읽기/쓰기/삭제·상태 필터·Git 삭제를 확인한다. 필수 정책을 enforce할 수 없으면 실제 데이터 운영을 진행하지 않는다. 새 내부 API 의존은 호환 범위를 기록한다.

### G1 — 선택한 엔진의 작은 표본 검증

Q16에서 Hindsight 융합과 세계 사실·경험·관찰·정신모델 활용을 채택했다. Q17에서 공식 reset·공개 API 재게시와 전체 Git 이력 초기화·일시 중단을 수용했다. 역할·검색 계약은 상세 설계 중이며 설치·실행하지 않았다. [결정과 융합안](https://github.com/Arous/hivemind/wiki/Engine-and-Deletion-Decisions).

선택 후 허용 검증 프로젝트에서 세 에이전트·upstream/fork·정정·과거 재생·만료·삭제·혼합 범위의 고정 표본으로 그 구현을 검증한다. 표본 범위·제공자·소규모 시험 비용 한도를 먼저 정한다. 미달 시 선택한 구현의 원인을 수정하며 구조 변경이 필요할 때 새 설계 결정으로 재검토한다. 측정 결과가 없는 지금 품질이 입증됐다고 주장하지 않는다.

### G2 — 자동 반영 품질

| 측정 | 정의·통과 조건 |
| --- | --- |
| 자동 승격 정확도 | 자동 반영 후보 중 주장·근거·적용 조건·대체 관계가 모두 맞는 비율 ≥95%. 사용자/독립 검토자 판정. 모델 자체 confidence로 대체하지 않음 |
| 승격 커버리지 | 승격 가치가 있다고 라벨한 근거 중 승격 비율·보류/제외 분포 보고. 전부 보류해 정확도 통과 불허 |
| 한국어 top-5 | 고정 의역 질문 중 적용 가능한 정답이 상위 5건에 있는 비율 ≥90%. 에이전트·공통/fork 조건별 결과도 보고 |
| 불변 조건 | 타 프로젝트 유출·삭제 차단 대상 재유입·늦은 과거 결정의 잘못된 활성화가 필수 fixture에서 각각 0건 |
| 갱신 지연 | 정상 연결·예산 내 완료 세션부터 read-back 후 active 노출까지 10분 목표. 수신 후 지연도 분리, p50/p95/max·초과 건수 보고. 보류는 10분 내 사유 표시하며 반영 성공으로 세지 않음 |

시험 수·분모·표본 출처·판정자를 기록한다. 작은 표본을 운영 전체 보증으로 확대하지 않는다. 숫자 통과로 격리·삭제·정정 실패를 상쇄하지 않는다. 통과한 변경 유형부터 자동 반영하고 실패 유형은 보류한다.

### G3 — 장애·삭제·복구

ACK 유실·중복·native spool 한도·장기 단절·원문 만료·LLM 실패·부분 쓰기·동시 변경·삭제 장애·재색인·오래된 백업 복구를 시험한다. 연결된 관리 저장소 삭제 24시간, 백업 30일 만료, RPO 24시간·RTO 1일을 확인한다. Q17에서 정한 삭제 절차와 삭제 목록 복구가 실행 검증을 통과하지 못하면 운영 차단이다. 지원 경로의 선택 자체를 시험 단계로 미루지 않는다.

### G4 — 대량 처리와 지속 운영

엔진·모델·제공자 보존 조건, 초기/월간 상한, 중앙 자원, pending 한도, 백업 위치·키·만료, 기기 인증·프로젝트 등록을 채운 뒤 활성화한다. 새 세션과 과거 inventory/cursor를 대조하며 제한 batch로 처리한다. 빈 변경에는 합성을 호출하지 않는다. 모델·정제 정책·서버/클라이언트 버전 변경 시 영향받은 필수 시험을 재실행한다.

[검증 계획](https://github.com/Arous/hivemind/wiki/Validation)에 실행별 기대·실제·판정·실패 원인·비용을 남기고 [조사 기록](https://github.com/Arous/hivemind/wiki/Research-Log)을 함께 갱신한다. 현재 모든 런타임 관문은 **미실행**이다.

## 설계 확정과 구현 착수 조건

현재는 **상세 설계 진행 중이며 구현 준비 미완료**다. 위 구현 준비 표의 핵심 결정과 구체 계약을 닫은 뒤, 구현자가 추가적인 제품 선택 없이 작업을 나눌 수 있는 상태에서 최종 확인을 받는다. 테스트 결과는 구현 뒤에 나오지만 테스트할 대상과 실패 시 처리 방식은 설계에서 정한다. 서버 주소·비밀키·실제 측정 예산은 배포 설정으로 남길 수 있으나 엔진·데이터 소유권·삭제 모델은 남길 수 없다.

기존 문서의 최종 합의안 표시는 철회했다. 이전 요구와 이력은 [검토·인터뷰](https://github.com/Arous/hivemind/wiki/Design-Review-and-Interview)에 보존한다. 구현·설치·실제 추출·유료 시험은 여전히 요청 범위가 아니다.

## 지속적 기억과 개발 자동화 관점의 비교

사용자가 지속적으로 갱신·영속화되는 기억을 기반으로 새 요구사항의 개발·검토 자동화를 구축하려는 최종 목적을 명시했다. ai-memory 자체의 자동 개선도 실제 지식 본문을 갱신하므로 저장 전용 도구로 제한해 비교하지 않는다. [단독·통합 장단점 분석](https://github.com/Arous/hivemind/wiki/Standalone-vs-Hindsight)을 추가했다. Q16 이력은 유지하고 Q18 역할 계약은 결정 전이다. 자동화 구현·merge·배포는 이번 작업 범위가 아니다.

## Hindsight 단독까지 확장한 비교

사용자가 Hindsight를 유일한 기억 엔진으로 사용하는 구성도 비교하도록 요청했다. [세 구성 비교](https://github.com/Arous/hivemind/wiki/Three-Way-Memory-Comparison)는 ai-memory 유지 전제를 풀고 영속화·기억 진화·현재본 승인·운영·자동화 적합성을 비교한다. Hindsight 단독도 유효한 후보이며 기존 두 구성만의 권고는 이 확장 비교와 함께 읽는다. 현재는 분석이며 ai-memory 채택·Q16을 임의 변경하지 않는다.
