# 엔진과 삭제 방식 — 설계 결정을 위한 검토

기준일: **2026-09-09** · 상태: **조사 완료, Q16·Q17 사용자 결정 대기** · 구현·설치·실제 추출·모델 호출 없음.

기존 문서의 “구현하면서 Hindsight와 비교 후 선택”은 핵심 선택을 뒤로 미룬 것이었다. 이번 검토는 엔진을 지금 선택할 근거와 공개 기능으로 실행 가능한 삭제 절차를 제시한다. 추천과 채택은 구분한다.

## 결론과 남은 두 결정

1. **Q16 권고: 첫 버전에서 Hindsight를 사용하지 않는다.** 중앙 companion의 직접 LLM 큐레이터가 후보를 추출·대조하고 ai-memory가 기억 페이지 저장·검색을 담당한다. 기능·운영 책임 비교에 따른 권고이며 품질 벤치마크 결과는 아니다.
2. **Q17 권고: ai-memory의 공식 운영 CLI reset과 공개 API 재게시를 삭제 유지보수 절차로 허용한다.** 조회 차단은 즉시, 관리 데이터와 Git 이력 제거는 전체 재구축으로 수행한다. 임의 SQLite/Markdown/Git 편집은 계속 금지한다. 전체 저장소의 Git 커밋 이력이 초기화되고 일시적인 검색 중단이 생긴다는 비용을 사용자에게 확인한다.

이 두 결정이 승인되면 상세 schema·서비스·API 계약을 선택한 한 경로에 맞춰 완성한다. 미확정 상태에서 설치·reset·추출을 수행하지 않는다.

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

따라서 Hindsight의 기능 부재를 주장하는 것이 아니다. **ai-memory 유지 + 중앙 승격 통제**라는 이미 정한 구성에서 Hindsight가 제거해 주는 자체 구현보다 추가하는 동기화·삭제·운영 책임이 크다는 설계 판단이다. 초기의 Knowledge Pages 중심 추천은 이 책임 분담을 확정하기 전 판단이었다. 고급 검색이나 대규모 관측 통합의 필요가 실제로 드러나면 새 결정으로 재검토한다. 자동 운영 전에 두 엔진을 모두 구현해 비교하는 작업은 권고안에서 제거한다.

## 직접 큐레이터의 구체적인 역할 — Q16 승인 전 제안

“작은 큐레이터”는 별도 상용 제품명이 아니다. 기존 설계에서 반드시 필요한 중앙 companion 안의 두 제한된 LLM 작업이다.

| 작업 | 입력 | 출력 | 모델이 할 수 없는 일 |
| --- | --- | --- | --- |
| extract | 정제된 원문 구간, 허용 evidence ID·발췌 위치, 프로젝트/적용 조건 | claim, kind, evidence refs, 적용 조건, 주장 유형, 손실/불확실성 | project 변경, 없는 근거 인용, 파일/도구 실행, 현재 지식 쓰기 |
| reconcile | 같은 주제·조건의 후보와 현재/과거 논리 revision, 명시적 사용자 정정 | 신규/중복/대체/보류 제안과 대상 revision·이유 | 모델 추정만으로 사용자 결정 취소, 물리 삭제, active 직접 전환 |

고정 schema·허용 ID를 서버가 확인하며 서버 정책이 자동 반영/보류를 결정한다. 구조 검증으로 내용의 참을 증명했다고 하지 않고 Q15의 독립 표본 검증으로 자동 반영 가능한 변경 유형을 정한다. LLM 결과가 잘못되거나 형식 검증에 실패하면 보류/제한 재시도한다. 미결정 대상에는 임의 source ID·scope·시각을 생성하지 않는다.

모델은 도구를 호출하지 않고 응답만 반환한다. 초기에는 별도 agent loop·스케줄러 플랫폼·Hindsight DB를 추가하지 않는다. 각 호출 전 최대 출력과 입력 비용을 예약하고 응답 usage로 정산한다. 재시도 역시 별도 비용 예약이 필요하다. 모델명·제공자와 실제 예산 금액은 정해진 호출 계약을 구현한 뒤 허용된 소규모 시험 전에 설정하며 엔진의 유무와 혼동하지 않는다.

검색은 ai-memory의 공개 검색과 페이지를 사용하고 active/applicability 필터는 companion이 담당한다. 이 선택이 한국어 90% 목표를 이미 달성한다는 뜻은 아니다. 목표 미달 시 검색·모델·근거 구성을 수정하며 바로 두 번째 플랫폼을 추가하지 않는다.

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

## 전체 재구축 삭제안 — Q17 승인 전 제안

공식 운영 CLI를 사용하는 유지보수 경로를 공개 HTTP 쓰기 경로와 함께 허용하는 제안이다. 사용자의 기존 “공개 쓰기 API 사용, 런타임 직접 편집 금지” 경계를 조용히 넓히지 않는다. 이는 삭제 실행 승인이 아니라 **설계 정책 결정**이다.

1. **즉시 차단:** 현재 사용자 forget 요청을 검증하고 중앙/별도 삭제 원장 내구성을 확인한다. 이후 query/read에서 대상과 파생물을 제외한다. 공개 delete-page로 활성 파일을 제거한다.
2. **남길 데이터 확정:** 전용 hivemind ai-memory instance의 writer를 멈추고 등록 프로젝트 전체 페이지를 공개 API로 읽는다. active와 보존할 명시적 역사 페이지를 삭제 목록과 대조해 임시 재게시 manifest를 만든다. scope·logical revision·body hash·metadata·출처를 포함하고 안전한 두 사본으로 검증한다. 누락/불일치이면 reset하지 않는다.
3. **논리 이력 보존:** 계속 보존해야 하는 결정의 과거는 Git commit에만 두지 않고 명시적인 논리 revision/history 페이지로 유지한다. 원래 Git commit 그래프·DB row ID·access counter 등은 재구축 보존 대상이 아니며 이를 사용자에게 명시한다.
4. **정지와 공식 초기화:** 수집 신규 접수·게시·검색을 유지보수 상태로 바꾸고 ai-memory를 정지한 뒤 공식 reset을 실행한다. 전용 instance 전체 wiki/.git·db·raw가 초기화되므로 다른 용도의 ai-memory 데이터와 같은 instance를 쓰지 않는다.
5. **공개 재게시:** 기존 설정으로 서버를 다시 시작하고 manifest의 삭제되지 않은 페이지를 공개 write-page로 재게시한다. 인증 상태·scope·새 page_id와 logical ID 대응을 다시 설정한다. raw session 저장 등 DB-only 정보를 업무의 유일한 원본으로 쓰지 않는다.
6. **검증 후 재개:** 전체 목록·본문 hash·scope·적용 조건·삭제 대상 부재를 확인한다. 재게시 실패 시 유지보수 상태에서 manifest로 재시도한다. 삭제 전 backup을 그대로 restore하여 서비스부터 열지 않는다. 완료 후 안전한 임시 사본을 정리하고 수집·검색을 재개한다.
7. **백업·잔여 사본:** 기존 backup은 최대 30일 보존 후 만료하며 복구에는 최신 삭제 목록을 먼저 적용한다. reset 밖의 logs·migration archive·외부 사본은 별도 inventory에 포함한다. 처음부터 로그에 원문을 남기지 않으며 탐지한 잔존 내용은 삭제 완료 판정에서 제외하지 않는다.

ai-memory는 현재 기억 페이지의 기준 저장소로 유지한다. 재게시 manifest는 전체 리셋 동안만 쓰는 복구 산출물이며 상시 두 번째 현재 지식 정본을 추가하지 않는다. 정제 근거·승격 상태·삭제 원장은 원래대로 companion 소유다.

**대가:** 전용 instance의 모든 프로젝트에 일시적 검색 중단이 발생하고 원래 Git 커밋 이력은 재생성되지 않는다. 현재 지식과 명시적으로 보존한 결정 이력은 재게시된다. 재구축 시간을 포함하여 24시간 관리 데이터 삭제·1일 복구 목표를 검증한다. 디스크 물리 잔류의 포렌식 복구 불가능성을 보장하는 절차는 아니다.

Q17을 수용하지 않으면 현재 v2.1.1에서 HTTP API만으로 Git 이력 완전 삭제를 달성할 수 없다. 그 경우 Git 이력 잔존을 허용하도록 정책을 바꾸거나 ai-memory 기반/업스트림 기능을 바꾸는 설계 결정을 해야 한다. “검증에서 알아서 해결”로 남기지 않는다.

## 이 결정 이후의 구현 준비 작업

승인한 엔진 하나를 기준으로 언어·프로세스·입출력 schema·DB 제약·job 전이·provider 호출·페이지/이력 경로·설정 예시·에러와 재시도·설치/백업/재구축 순서를 작성한다. 엔진 사용 여부나 삭제 모델을 구현자에게 선택시키지 않는다. 실제 주소·비밀값·측정 예산은 배포 입력값으로 남길 수 있다. 이 문서의 source 확인은 실행 검증이 아니다.
