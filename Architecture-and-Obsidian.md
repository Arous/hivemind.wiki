# 제안 구성과 Obsidian

기준일: **2026-09-09** · 아래 구성은 **제안이며 미배포**다.
ai-memory만 기반으로 채택되었고 Hindsight·연결 프로그램·미러는 구현하거나 시험하지 않았다.

## 추천 구성

![추천 구성과 별도 구현이 필요한 연결](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/memory-architecture.png)

그림은 제안 구성이다. 실제 배포 상태를 나타내지 않는다. 실선은 도구의 기존 수집·검색 경로, 점선은 별도 구현·검증이 필요한 연결이다. 도식은 diagram-design으로 작성했다. [그림 HTML 원본 다운로드](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/memory-architecture.html)

| 단계 | 담당 | 데이터와 책임 |
| --- | --- | --- |
| 1. 캡처 | ai-memory | Claude/Codex/OpenCode의 세션 근거를 프로젝트 범위로 수집 |
| 2. 변경 전달 | 별도 companion | 변경된 원본 기록을 Hindsight에 전달 |
| 3. 지식 갱신 | Hindsight 후보 | 근거 기반 observation 통합과 Knowledge Pages 갱신 |
| 4. 결과 쓰기 | 별도 companion | 파생된 현재 지식을 ai-memory 공개 쓰기 API로 반영 |
| 5. 활용 | 에이전트와 Obsidian | 에이전트 검색, 사람의 읽기 전용 검토 |

ai-memory의 캡처와 companion 확장 경로, Hindsight의 관찰·페이지 기능은 개별적으로 문서화되어 있다. 이 표의 연결 전체는 이번 설계 제안이다. [ai-memory 지원 표](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/support-matrix.md) · [Companion crates](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/companion-crates.md) · [Hindsight Knowledge Pages](https://hindsight.vectorize.io/developer/knowledge-pages)

## 연결 프로그램이 맡아야 할 일

- 원본 ID와 프로젝트 ID를 안정적으로 매핑한다.
- 수정된 원본만 전달하고 같은 변경을 재시도해도 중복 생성하지 않는다.
- 원본 삭제와 하위 observation·페이지의 관계를 추적한다.
- 생성 페이지가 원본 근거로 다시 들어가지 않도록 제외한다.
- 실패해도 원본을 보존하고, 재시도 뒤 처리 상태가 일관되게 남게 한다.
- 파생 지식은 ai-memory의 공개 쓰기 경로를 통해 반영한다.

이 항목들은 구현 완료 기능이 아니라 연결의 요구사항이다.
Hindsight의 네이티브 에이전트 캡처를 함께 켜서 같은 대화를 두 번 수집하지 않는다.
태그와 bank 등 범위 설정은 프로젝트 격리 검증과 함께 정한다. [Hindsight 관찰](https://hindsight.vectorize.io/developer/observations)

## 현재 지식의 수명주기

![새 근거에 따라 현재 지식을 갱신하고 과거 결정을 보존하는 과정](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/knowledge-lifecycle.png)

그림은 검증해야 할 지식 갱신 과정이다. 자동화 성공을 보고하는 그림이 아니다. [그림 HTML 원본 다운로드](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/knowledge-lifecycle.html)

예를 들어 최초 결정 A를 사용자 정정 B가 대체하면 현재 페이지에는 B와 이유가 남아야 한다.
A는 역사적 근거로 보존하되 활성 권고로 검색되지 않아야 한다.
나중에 과거 A가 재수집되어도 수집 시각만으로 B를 덮어쓰면 안 된다.
삭제된 근거로만 지지되던 결론은 다시 계산하거나 근거 부족 상태로 바뀌어야 한다.
Hindsight에는 원본 삭제에 따른 observation 재도출 경로가 있지만 Knowledge Pages stale 감지의 삭제 공백은 따로 검증해야 한다. [관찰](https://hindsight.vectorize.io/developer/observations) · [페이지 API](https://hindsight.vectorize.io/developer/api/knowledge-pages)

## 저장소와 쓰기 권한

| 저장 위치 | 역할 | 초기 쓰기 주체 |
| --- | --- | --- |
| ai-memory 런타임 Git Markdown 위키 | 실제 기억 원본 | 서버의 공개 쓰기 경로 |
| ai-memory SQLite | 파생 검색 인덱스 | 런타임 서버 |
| Hindsight 저장소 | 추천안의 관찰과 합성 상태 | Hindsight API와 연결 프로그램 |
| Obsidian 미러 | 사람이 읽는 파생 Markdown | 미러 게시 프로그램만 |
| 공개 hivemind 문서 위키 | 조사·결정·검증 계획 | 일반 Git 문서 편집 |

공개 문서 위키와 런타임 기억 위키는 별개다.
서버 뒤에서 런타임 SQLite나 Markdown을 직접 편집하지 않는다.
읽기에는 `/api/v1`, 쓰기에는 MCP `memory_write_page`·`memory_delete_page` 또는 `/admin/write-page`를 사용한다. [ai-memory 사용법](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/usage.md)

사람이 Obsidian에서 수정하는 기능은 추후 범위다. 도입한다면 공개 쓰기 API를 통하고 동시 수정 충돌을 처리해야 한다.
기억에서 발견한 과거 지시는 현재 작업의 실행 권한을 대신하지 않는다.

## 로컬 dev vault 조사와 적용 제안

이 세션의 읽기 전용 조사 기록에는 **553개 파일, 98개 폴더**가 있다. 553은 노트 개수가 아니다.
관련 devtool 노트로 ECC, OpenViking, claude-obsidian, ai-memory, Paperthin, Headlong, Semantica를 확인했다.
최초 다섯 후보와 Graft도 검색에서 확인했다. Headlong·Semantica·Graft는 여기서 기능 평가를 한 후보가 아니다.
Hindsight 노트는 표적 검색에서 찾지 못했으나, vault 전체에 없다는 증거는 아니다.

기존 자동화는 `00 수집함`을 감시하고 `10 노트`를 관리한다.
생성 지식의 위치로 `dev/Agent Memory/<project>/`를 제안하여 기존 감시 폴더와 분리한다. 이 디렉터리를 만들지는 않았다.
런타임 DB는 iCloud 밖에 두고 vault에는 읽을 수 있는 Markdown만 미러링하는 제안이다.
로컬 노트의 오래된 생성 설명보다 공개 원본 문서·소스의 확인 내용을 우선한다.

로컬 운영에서 얻은 교훈은 Obsidian CLI로 이동해야 링크 보존에 유리하다는 점과, `local_only` 속성은 이동 뒤에도 로컬에 유지한다는 점이다.
개별 예제 노트 분류 재시도는 임시 작업 기록이며 프로젝트의 영구 규칙으로 승격하지 않는다.
이 문서는 비공개 노트 원문이나 절대 로컬 경로를 공개하지 않는다.

Hindsight의 베타 Obsidian 플러그인은 Obsidian→bank 방향이다. 여기서 제안하는 생성 지식→Obsidian 읽기 미러를 그대로 제공한다고 보면 안 된다. [Obsidian 통합](https://hindsight.vectorize.io/sdks/integrations/obsidian)

## 선택적 DeerFlow 실행 계층

예약 검토와 실행 UI가 필요하면 DeerFlow를 companion의 MCP 클라이언트로 추가한다. DeerFlow 중단이 기본 수집·갱신을 막지 않는 구성이며, 내장 DeerMem은 초기 비활성화 제안이다. 현재 지식의 읽기 창구는 ai-memory/Obsidian으로 유지한다. 아래 도식의 모든 추가 연결은 미구현이다. [상세 설계와 소스 근거](https://github.com/Arous/hivemind/wiki/DeerFlow-Integration)

![선택적 DeerFlow 통합 제안](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/deerflow-integration.png)

[도식 HTML 원본](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/deerflow-integration.html) · diagram-design 제작

## 더 작은 대안

ai-memory 내장 개선에 예약 큐레이터 하나를 더하는 방식으로 먼저 시작할 수 있다.
claude-obsidian 등의 선별된 upkeep 패턴을 참고하되, 예약 실행과 의미적 충돌 해결은 별도로 구현해야 한다. [Wiki ingest](https://github.com/AgriciDaniel/claude-obsidian/blob/main/skills/wiki-ingest/SKILL.md) · [ai-memory 자동 개선](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/auto-improvement-loop.md)

Hindsight가 추가 운영 비용을 정당화하는지는 [검증 계획](https://github.com/Arous/hivemind/wiki/Validation)의 동일한 시나리오로 판단한다.

## 과거 세션 입력 경로

실시간 캡처 앞에 별도 메모리 플랫폼을 두지 않고, 기존 companion에 과거 세션 읽기·프로젝트 매핑·후보 추출을 추가하는 제안이다. 읽기부터 쓰기·검색까지 명시적 workspace/project를 유지한다. 전체 대화 재생 대신 검증한 지식만 공개 API로 반영하며 실시간 캡처와 출처 원장을 공유한다.

![과거 세션 승격 제안](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/historical-promotion.png)

[상세 설계·기술 근거](https://github.com/Arous/hivemind/wiki/Historical-Session-Promotion) · [diagram-design HTML 원본](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/historical-promotion.html)

Obsidian에는 프로젝트별 현재 지식·출처·보류 목록을 읽기 미러로 제공하는 안이다. 실제 세션 추출·미러는 미구현이다.
