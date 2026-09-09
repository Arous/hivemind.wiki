# 엔진과 삭제 방식 — 설계 결정을 위한 검토

> **현재 상태(2026-09-09): Hindsight 단독 채택.** 이 페이지의 이전 후보·융합 비교는 선택 근거와 이력이다. 현재 구현 기준은 [상세 설계](https://github.com/Arous/hivemind/wiki/Final-Design)와 [ADR-0006](https://github.com/Arous/hivemind/wiki/ADR-0006-Hindsight-Only)다.


기준일: **2026-09-09** · 상태: **Q16 융합·Q17 재구축 채택, 역할·검색 계약 설계 중** · 구현·설치·실제 추출·모델 호출 없음.

기존 문서의 “구현하면서 Hindsight와 비교 후 선택”은 핵심 선택을 뒤로 미룬 것이었다. 이번 검토는 엔진을 지금 선택할 근거와 공개 기능으로 실행 가능한 삭제 절차를 제시한다. 추천과 채택은 구분한다.

## Q16·Q17 사용자 결정

- **Q16: Hindsight 융합을 채택한다.** 사용자는 제외 추천 대신 세계 사실·경험·관찰·정신모델을 활용하는 방향을 선택했다. 개념만 복제하는 직접 큐레이터를 기본 경로로 삼지 않는다. 아래 책임 분담과 검색 노출은 후속 제안이며 아직 사용자 확정으로 표시하지 않는다.
- **Q17: 공식 reset·공개 API 재게시를 채택한다.** 전용 ai-memory 인스턴스 전체 Git 이력 초기화와 일시 검색 중단을 수용한다. 현재 기억과 보존할 논리적 결정 이력은 검증된 manifest에서 재게시한다. 임의 런타임 DB/파일 편집은 금지한다. 설계 결정이며 지금 초기화를 실행하지 않는다.

## 융합 제안: 기억의 종류와 책임

네 개념은 평면적인 네 종류의 페이지가 아니다. 세계 사실·경험은 출처 기반 추출 기억이고 관찰은 통합된 추론, 정신모델은 특정 질문에 대해 유지하는 종합 설명이다. 세계 사실이라는 이름도 내용이 참임을 보증하지 않으며, 개인·전역 기억 허용을 뜻하지 않는다.

| 개념 | 프로젝트에서의 의미·예 | 제안 소유권·사용 |
| --- | --- | --- |
| 세계 사실(world) | 프로젝트 외부 대상에 관한 주장. 예: 저장소가 Python 3.12를 요구함 | Hindsight가 추출·보관. 출처·시점·적용 조건을 검증한 주장만 현재 지식으로 승격 |
| 경험(experience) | 기억 bank의 에이전트가 수행·관측한 사건. 예: 특정 commit에서 빌드하고 실패함 | Hindsight가 추출·보관. 실제 actor·device·session·실행 결과를 보존. 사람의 발언을 에이전트 경험으로 오인하지 않음 |
| 관찰(observation) | 여러 기억을 통합해 도출한 패턴. 예: 특정 의존성 조합에서 빌드 실패가 반복됨 | Hindsight가 통합. 모델 추론임을 유지하고 사용자 결정과 충돌하면 보류 |
| 정신모델(mental model) | 정해진 주제·질문에 대해 근거로 유지하는 설명. 예: 이 프로젝트의 빌드·배포 전략 | Hindsight에서 생성·갱신할 합성물. companion 검증 후 ai-memory에 현재 설명 게시 |

고정 소스의 [분류](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-docs/docs/developer/retain.md#L58)·[정신모델](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-docs/docs/developer/mental-models.mdx)와 공식 [retain](https://hindsight.vectorize.io/developer/retain)·[observations](https://hindsight.vectorize.io/developer/observations)·[mental models API](https://hindsight.vectorize.io/developer/api/mental-models)를 2026-09-09 재확인했다. world/experience는 bank 주체의 관점 구분이다. 정신모델은 반복 사용할 명명된 합성물이며 일회성 reflect 응답 자체와 구분한다. 기존 일화적·의미적·절차적 분류는 기억의 용도이므로 이 네 개념과 일대일 대응시키지 않는다.

### Q18 제안: Hindsight는 추출·통합, ai-memory는 검증된 현재 지식

1. 기기는 허용 프로젝트의 정제 근거와 실제 발화자·작업 주체·시각·적용 조건을 보낸다. companion이 scope와 삭제 목록을 확인한다.
2. companion이 정제 근거를 Hindsight retain으로 전달한다. 별도 LLM extract를 먼저 실행하지 않는다. document ID와 출처 대응은 companion이 소유한다.
3. Hindsight가 world/experience를 추출하고 observations를 통합하며, 필요한 주제의 mental model을 갱신한다. 생성 페이지를 새 원문으로 retain하여 근거를 부풀리지 않는다.
4. companion은 결과의 근거·삭제 여부·적용 조건·현재 revision과 명시적 사용자 결정을 검증한다. 의미적 대조가 필요할 때만 제한된 추가 모델 판단을 사용하며 추론으로 사용자 결정을 취소하지 않는다.
5. 검증된 변경을 companion만 ai-memory 공개 API로 게시하고 read-back 후 활성화한다. Hindsight의 정신모델 최신본이 자동으로 ai-memory 현재 정본을 대체하지 않는다.

Hindsight에는 추출·추론 상태, ai-memory에는 채택한 현재 설명, companion에는 정제 근거·출처 대응·승격·삭제·비용 원장을 둔다. 분산 트랜잭션을 가정하지 않는다. Hindsight 완료와 ai-memory 게시 완료를 별도 상태로 추적하고 부분 실패 시 기존 현재 지식을 유지하며 재시도한다.

### 후속 검색 제안: 현재 지식 우선, 필요할 때만 근거·경험 탐색

작업 시작의 기본 recall은 ai-memory의 검증된 현재 지식을 반환한다. 이유·유사 실패·과거 경험 요청에는 같은 중앙 창구가 Hindsight를 추가 검색하고, 결과에 세계 사실/경험/관찰/정신모델 및 미승격 상태를 표시한다. 두 결과를 출처·상태 없이 한 문단으로 합치지 않는다. Hindsight의 추론이나 일회성 reflect를 확정 지침으로 반환하지 않는다.

검색은 project_id로 고정하고 삭제·repository/branch 조건을 반환 직전에 확인한다. Hindsight 장애·비용 상한 도달 시 새 합성은 대기시키되 ai-memory 현재 지식 검색을 유지한다. 프로젝트별 bank와 actor 관점, 파생물의 조건 상속, LLM gateway 비용 통제와 삭제 후 bank 재구축 상세는 이 역할 결정에 이어 구체화한다.

### 삭제 범위의 추가 사항

Q17의 reset은 ai-memory에만 적용된다. Hindsight의 원본 document·추출 기억·관찰·정신모델 history·Knowledge Pages·진행 중 작업과 백업도 별도 삭제 대상이다. 삭제 시 파생 범위를 확정할 수 없으면 해당 프로젝트의 Hindsight 탐색과 재게시를 차단한다. 공개 API 삭제와 재생성 범위·실패 복구를 상세 계약으로 닫기 전 삭제 설계를 완료로 표시하지 않는다. 기존 24시간 관리 사본·30일 백업 정책은 두 엔진에 모두 적용한다.

## 이전 제외 권고의 근거 — Q16 답변으로 대체됨

아래 비교는 비용·책임을 설명하는 조사 이력이다. 사용자는 추가 부담보다 네 기억 개념을 실제로 융합하는 가치를 선택했다. 이는 Hindsight의 품질이 실행 검증됐다는 뜻이 아니다.

## Hindsight 기능과 직접 남는 책임

검토 기준은 공식 저장소 commit `1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1`, API manifest **0.9.2**다. manifest를 정식 릴리스 태그로 간주하지 않는다. ai-memory는 기존 v2.1.1 commit `f616c764baef85eb3a9d8743ba33832726fb7260`다.

| 요구 | Hindsight가 제공하는 것 | companion에 남는 것 | 직접 큐레이터와 비교 |
| --- | --- | --- | --- |
| 근거 추출 | content에서 사실·entity·시각 추출, document_id | 원문 수집·프로젝트 확인·정제·손실 기록·원출처 대응 | 직접 큐레이터의 구조화 추출 한 단계와 역할 중복 |
| 현재 지식 갱신 | source facts를 묶은 observation 통합·중복 정리 | 사용자 정정 우선순위·적용 조건·승격 판정·revision 경합 | 통합 도움은 있지만 제품 정책의 대체재 아님 |
| 검색 | 의미·키워드·시간·관계 검색 및 출처 ID | 프로젝트 인증·active·삭제·fork/branch 조건 검사 | 고급 근거 검색이 필요할 때 가치. 현재 ai-memory와 이중 검색 계층 |
| 읽기 페이지 | Knowledge Pages 생성·증분 갱신 | ai-memory 공개 쓰기·read-back·삭제 전파 | 같은 현재 지식을 두 저장소에 반영해야 함 |
| 삭제 | document 삭제·관측 재도출, page 삭제 API | 삭제 원장·모든 파생물·이력·백업·오프라인 재유입 차단 | mental-model history 등 추가 삭제 표면 발생 |
| 비용 | 단계별 모델·token 제한·통합 스위치 | 초기/월간 금액 상한·예약·정산·이미 예약된 비동기 작업 통제 | 직접 호출보다 비용 계산과 중단 경로가 복잡 |
| 운영 | API/worker, PostgreSQL 기반 | ai-memory와 companion 운영은 여전히 필요 | 추가 서비스·DB·백업·업그레이드 필요 |

### 이 판단을 바꾸는 핵심 사실

- 공개 retain 입력은 content 중심이며 이미 검증한 임의 facts 배열의 직접 삽입 계약은 확인되지 않았다. companion이 추출한 후보를 보내면 재추출·재해석이 추가된다. chunks 모드는 추출 없이 저장할 수 있지만 entity/시간 추출의 이점을 줄인다. [Python retain](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-clients/python/hindsight_client/hindsight_client.py#L346) · [MemoryItem](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-clients/python/hindsight_client_api/models/memory_item.py#L30)
- observation과 출처를 다루지만 “사용자 확정 결정이 모델 추정보다 우선”이라는 강제 승인 계약을 제공한다고 확인하지 못했다. prompt의 지시는 쓰기 권한·revision 검증을 대신하지 않는다. [관측](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-docs/docs/developer/observations.mdx)
- Knowledge Pages의 stale 판단은 삭제를 감지하지 않는다. clear 후 full refresh를 요청할 수 있어도 이전 본문은 mental-model history에 남을 수 있다. page delete/recreate 또는 더 넓은 재생성이 필요하다. [삭제 감지](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-docs/docs/developer/api/knowledge-pages.mdx#L91) · [history](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-docs/docs/developer/api/mental-models.mdx#L655)
- retain 이후 통합·중복 대조·페이지 합성 등 여러 호출이 발생할 수 있다. recall의 budget은 검색 노력 수준이며 월간 금액 상한이 아니다. 자동 통합을 끌 수 있지만 비용 원장과 호출 제한이 사라지는 것은 아니다. [설정](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-docs/docs/developer/configuration.md#L2074)
- Ubuntu에서 API/worker와 PostgreSQL 기반 운영이 필요하다. embedded 개발 모드를 운영 대안으로 단정하지 않는다. [설치](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-docs/docs/developer/installation.md)

이전 직접 큐레이터의 extract/reconcile 제안은 Q16에 따라 기본 경로에서 제외했다. 추출·관찰·정신모델 기능은 Hindsight를 활용하고 companion은 제품 정책과 게시 검증에 집중하는 안을 제시한다.

## ai-memory 권한·페이지 계약 — 구현 경로 확인

아래는 기존 제품의 공개 HTTP 계약이다. companion은 중앙 자격증명으로만 호출하고 클라이언트에 raw endpoint·자격증명을 노출하지 않는다. workspace/project/path는 등록 정보를 검증해 서버에서 구성한다.

| 동작 | 공개 경로 | 주요 입출력 |
| --- | --- | --- |
| 목록 | GET /api/v1/workspaces/{workspace}/projects/{project}/pages | pages의 path·메타데이터 |
| 본문 | GET /api/v1/workspaces/{workspace}/projects/{project}/pages/{path} | body·frontmatter·metadata·links |
| 쓰기 | POST /admin/write-page | workspace, project, path, body; 선택 title/kind/tier/tags/pinned → page_id, path, checkpoint |
| 삭제 | POST /admin/delete-page | workspace, project, path → deleted, path, checkpoint 정보 |
| 프로젝트 정리 | POST /admin/purge-project | workspace, project, confirm, compact. Git 전체 이력 삭제 아님 |
| 백업 | POST /admin/backup | gzip tarball. 삭제 정리용 복원 입력과 구분 |

[읽기 라우터](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-web/src/routes/api.rs#L28) · [write](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-mcp/src/admin.rs#L6423) · [delete](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-mcp/src/admin.rs#L6584)

권한·검색을 이제 “제품에서 될지 모르므로 나중에 확인”이라고 남기지 않는다. 위 호출을 감싸는 허용 목록·active/삭제/조건 필터를 구현하고 우회·실패 사례를 테스트한다. body read와 응답 직전에도 동일 검증한다. 임의 metadata 보존과 CAS는 제공되지 않으므로 logical ID·revision/hash는 companion 원장이 관리한다. HTTP cache TTL을 current 검증으로 사용하지 않고 내부 호출은 재검증/캐시 우회를 사용한다.

## Git 이력 삭제 — 실제 지원과 불가능한 경로

Git 비활성화 설정은 현재 구현에서 확인되지 않았다. Wiki 생성 시 GitAdapter가 초기화된다. 설계 문서에 나온 optional auto_git_commit 문구를 실제 설정으로 사용하지 않는다. [Wiki 생성](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-wiki/src/wiki.rs#L137)

| 방법 | 가능한 것 | 해결하지 못하는 것 |
| --- | --- | --- |
| delete-page | 활성 파일·DB 페이지 제거 | Git에 남은 이전 내용 |
| purge-project + compact | 프로젝트 DB·파일 정리 | Git objects·commit message·이전 backup |
| backup/restore | DB-only 상태·wiki의 복구 | 예전 Git·삭제된 내용도 복구되어 삭제용 재구축이 아님 |
| reindex | Markdown에서 페이지·검색 재생성 | Git 유지, DB-only 상태 복원 불가 |
| 공식 reset --confirm | 정지한 서버의 wiki/·db/·raw/ 전체 초기화. wiki/.git도 제거 | 선택 프로젝트만의 초기화, config/log/models·외부 backup 정리 |

[공식 reset](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-cli/src/commands/reset.rs#L19) · [제거 대상](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/crates/ai-memory-cli/src/commands/data_purge.rs#L10) · [운영 문서](https://github.com/akitaonrails/ai-memory/blob/f616c764baef85eb3a9d8743ba33832726fb7260/docs/lifecycle-ops.md#L656)

## 전체 재구축 삭제안 — Q17 채택

Q17에서 공식 운영 CLI를 사용하는 유지보수 경로를 공개 HTTP 쓰기 경로와 함께 허용했다. 사용자의 기존 “공개 쓰기 API 사용, 런타임 직접 편집 금지” 경계를 조용히 넓히지 않는다. 이는 삭제 실행 승인이 아니라 **설계 정책 결정**이다.

1. **즉시 차단:** 현재 사용자 forget 요청을 검증하고 중앙/별도 삭제 원장 내구성을 확인한다. 이후 query/read에서 대상과 파생물을 제외한다. 공개 delete-page로 활성 파일을 제거한다.
2. **남길 데이터 확정:** 전용 hivemind ai-memory instance의 writer를 멈추고 등록 프로젝트 전체 페이지를 공개 API로 읽는다. active와 보존할 명시적 역사 페이지를 삭제 목록과 대조해 임시 재게시 manifest를 만든다. scope·logical revision·body hash·metadata·출처를 포함하고 안전한 두 사본으로 검증한다. 누락/불일치이면 reset하지 않는다.
3. **논리 이력 보존:** 계속 보존해야 하는 결정의 과거는 Git commit에만 두지 않고 명시적인 논리 revision/history 페이지로 유지한다. 원래 Git commit 그래프·DB row ID·access counter 등은 재구축 보존 대상이 아니며 이를 사용자에게 명시한다.
4. **정지와 공식 초기화:** 수집 신규 접수·게시·검색을 유지보수 상태로 바꾸고 ai-memory를 정지한 뒤 공식 reset을 실행한다. 전용 instance 전체 wiki/.git·db·raw가 초기화되므로 다른 용도의 ai-memory 데이터와 같은 instance를 쓰지 않는다.
5. **공개 재게시:** 기존 설정으로 서버를 다시 시작하고 manifest의 삭제되지 않은 페이지를 공개 write-page로 재게시한다. 인증 상태·scope·새 page_id와 logical ID 대응을 다시 설정한다. raw session 저장 등 DB-only 정보를 업무의 유일한 원본으로 쓰지 않는다.
6. **검증 후 재개:** 전체 목록·본문 hash·scope·적용 조건·삭제 대상 부재를 확인한다. 재게시 실패 시 유지보수 상태에서 manifest로 재시도한다. 삭제 전 backup을 그대로 restore하여 서비스부터 열지 않는다. 완료 후 안전한 임시 사본을 정리하고 수집·검색을 재개한다.
7. **백업·잔여 사본:** 기존 backup은 최대 30일 보존 후 만료하며 복구에는 최신 삭제 목록을 먼저 적용한다. reset 밖의 logs·migration archive·외부 사본은 별도 inventory에 포함한다. 처음부터 로그에 원문을 남기지 않으며 탐지한 잔존 내용은 삭제 완료 판정에서 제외하지 않는다.

ai-memory는 현재 기억 페이지의 기준 저장소로 유지한다. 재게시 manifest는 전체 리셋 동안만 쓰는 복구 산출물이며 상시 두 번째 현재 지식 정본을 추가하지 않는다. 정제 근거·승격 상태·삭제 원장은 원래대로 companion 소유다.

**대가:** 전용 instance의 모든 프로젝트에 일시적 검색 중단이 발생하고 원래 Git 커밋 이력은 재생성되지 않는다. 현재 지식과 명시적으로 보존한 결정 이력은 재게시된다. 재구축 시간을 포함하여 24시간 관리 데이터 삭제·1일 복구 목표를 검증한다. 디스크 물리 잔류의 포렌식 복구 불가능성을 보장하는 절차는 아니다.

## 이 결정 이후의 구현 준비 작업

승인한 엔진 하나를 기준으로 언어·프로세스·입출력 schema·DB 제약·job 전이·provider 호출·페이지/이력 경로·설정 예시·에러와 재시도·설치/백업/재구축 순서를 작성한다. 엔진 사용 여부나 삭제 모델을 구현자에게 선택시키지 않는다. 실제 주소·비밀값·측정 예산은 배포 입력값으로 남길 수 있다. 이 문서의 source 확인은 실행 검증이 아니다.

## 지속적 기억과 개발 자동화 관점의 비교

사용자가 지속적으로 갱신·영속화되는 기억을 기반으로 새 요구사항의 개발·검토 자동화를 구축하려는 최종 목적을 명시했다. ai-memory 자체의 자동 개선도 실제 지식 본문을 갱신하므로 저장 전용 도구로 제한해 비교하지 않는다. [단독·통합 장단점 분석](https://github.com/Arous/hivemind/wiki/Standalone-vs-Hindsight)을 추가했다. Q16 이력은 유지하고 Q18 역할 계약은 결정 전이다. 자동화 구현·merge·배포는 이번 작업 범위가 아니다.

## Hindsight 단독까지 확장한 비교

사용자가 Hindsight를 유일한 기억 엔진으로 사용하는 구성도 비교하도록 요청했다. [세 구성 비교](https://github.com/Arous/hivemind/wiki/Three-Way-Memory-Comparison)는 ai-memory 유지 전제를 풀고 영속화·기억 진화·현재본 승인·운영·자동화 적합성을 비교한다. Hindsight 단독도 유효한 후보이며 기존 두 구성만의 권고는 이 확장 비교와 함께 읽는다. 현재는 분석이며 ai-memory 채택·Q16을 임의 변경하지 않는다.
