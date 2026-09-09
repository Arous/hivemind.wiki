# 요구사항과 결정

기준일: **2026-09-09** · 결정 상태: **ai-memory 기반 채택, 보완 도구 미채택**

## 사용자가 원하는 결과

Claude Code, Codex, OpenCode에서 진행한 프로젝트의 중요한 맥락이 자동으로 누적되어야 한다.
새 정보가 들어오면 현재 지식도 바뀌어야 하며, 과거 대화를 다시 읽는 부담을 줄여야 한다.
사용자는 읽기 쉬운 UI와 최소한의 수동 관리를 원한다.
초기 후보 검토 뒤 ai-memory를 기반으로 선택했고, 별 수가 높은 보완 도구와 로컬 Obsidian 활용 가능성을 추가로 조사했다.
이 결정과 이후 관련 변경은 hivemind 위키에 계속 반영하는 것이 요청 범위다.

## 추가 확정 요구: 과거 세션에서 프로젝트 기억만 승격

기존 Claude/Codex/OpenCode 세션의 중요한 정보를 선별하여 ai-memory 장기기억으로 승격하는 구조가 필요하다. 이 경로는 프로젝트 단위로 한정하며 개인 프로필·전역 규칙을 만들지 않는다. 출처가 불명확한 정보는 보류하고 현재 정정을 과거 기록으로 덮어쓰지 않는다. 구조 요구가 확정된 것이며 실제 추출·저장은 실행하지 않았다. [기술 검토와 설계](https://github.com/Arous/hivemind/wiki/Historical-Session-Promotion)

## 기억을 나누는 세 계층

| 계층 | 남길 내용 | 수명과 갱신 원칙 |
| --- | --- | --- |
| 일화적 기억 | 작업 내역, 실패, 세션 요약, 인계 | 근거로 보존하되 모든 내용을 상시 지침으로 올리지 않음 |
| 의미적 기억 | 현재 제약, 결정, 이유, 용어 | 정정과 대체 관계를 반영해 현재 설명을 유지 |
| 절차적 기억 | 반복적으로 유효했던 작업 순서 | 여러 사례의 근거를 보고 재사용 가능한 절차로 승격 |

이 계층 구분은 이번 구성의 설계 기준이다.
한 세션에서 성공한 방법을 곧바로 프로젝트 전체의 규칙으로 만들지 않는다.
AGENTS.md에는 항상 지켜야 할 짧은 불변 조건을 두고, 전체 대화나 모든 경험을 밀어 넣지 않는다.

## 현재 지식에 필요한 정보

- 출처: 어떤 문서·작업·사용자 정정이 결론을 뒷받침하는가.
- 근거 시각: 사건이나 결정이 실제로 유효했던 시점은 언제인가.
- 수집 시각: 시스템에 들어온 시점은 언제인가.
- 적용 범위: 어느 프로젝트와 작업 조건에 적용되는가.
- 대체 관계: 어떤 과거 결론을 무엇이 대체했는가.
- 불확실성: 확정 사실, 사용자 진술, 가설 중 무엇인가.

오래된 근거가 늦게 수집되었다는 이유만으로 최신 정정을 덮어써서는 안 된다.
기록의 증가 자체를 품질 개선으로 보지 않으며, 현재 결론과 그 이유를 찾을 수 있는지가 핵심이다.

## 결정 1: ai-memory를 공통 기반으로 채택

세 에이전트의 네이티브 캡처와 MCP, 명시적 프로젝트 범위, Markdown 원본이라는 조합이 기본 요구에 맞는다. [지원 표](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/support-matrix.md) · [프로젝트 표식](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/marker-file.md)

다만 캡처가 된다는 사실만으로 작업 중 항상 올바른 기억을 읽는다고 보장할 수 없다. 작업 중 MCP recall 호출은 에이전트의 도구 선택에 달려 있다. [사용법](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/usage.md)

채택은 설치와 구분한다. 이번 조사에서 ai-memory 런타임 설치나 메모리 동작 시험은 하지 않았다.

## 추천: Hindsight로 현재 지식 갱신 보완

관찰을 생성·갱신·중복 정리하고 그 관찰에서 Knowledge Pages를 갱신한다는 점이 현재 지식 유지 요구와 맞는다. [관찰](https://hindsight.vectorize.io/developer/observations) · [Knowledge Pages](https://hindsight.vectorize.io/developer/knowledge-pages)

ai-memory와의 네이티브 연결은 확인하지 못했다.
별도 연결의 개발·운영 비용, 삭제 전파, 한국어 검색을 검증하기 전까지 채택 완료로 기록하지 않는다.
두 번째 플랫폼이 반드시 필요한 것은 아니다.
운영 부담이 크면 ai-memory 내장 개선과 예약 큐레이터 하나로 시작하는 대안도 있다.
이 경우 의미적 충돌 해결은 별도 구현의 책임으로 남는다.

## 제안: 절차 학습과 지식 갱신을 분리

ECC CLv2는 프로젝트별 confidence 기반 instinct를 다루는 선택지다. 전체 ECC를 설치할 필요 없이 선택적으로 수동 설치할 수 있다. [CLv2 스킬](https://github.com/affaan-m/ECC/blob/main/skills/continuous-learning-v2/SKILL.md)

반복 작업 패턴이 충분히 생겼을 때 검토하며, 현재 지식 페이지 갱신의 필수 구성으로 두지 않는다.
ECC의 ai-memory 관련 연구 언급은 영감과 비교의 근거이지, 연동 기능의 증거가 아니다. [ai-memory의 ECC 연구](https://github.com/akitaonrails/ai-memory/blob/main/docs/research-ecc.md)

## 제안: Obsidian은 우선 읽기 창구

초기 제안은 생성된 Markdown의 읽기 전용 미러다.
서버와 사람이 같은 런타임 파일을 동시에 편집하는 구조는 별도로 설계해야 한다.
ai-memory 런타임 수정에는 공개 쓰기 경로를 사용한다. [사용법](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/usage.md)

## 조건부 제안: DeerFlow는 실행과 검토를 보완

예약 연구·실행 이력·산출물 UI가 필요할 때만 선택적으로 추가한다. 기본 기억 갱신은 독립 companion에 두고, 초기 DeerFlow 메모리는 끄는 제안이다. DeerMem의 사용자 프로필 추출을 프로젝트 지식 갱신과 동일시하지 않는다. 사용자 채택 결정이나 설치 완료가 아니다. [소스 근거와 통합안](https://github.com/Arous/hivemind/wiki/DeerFlow-Integration)

## 아직 정하지 않은 조건

| 미결정 항목 | 결정할 내용 |
| --- | --- |
| LLM | 외부 제공자 또는 로컬 모델, 요청 범위 |
| 개인정보 | 외부 전송 가능 데이터, 보존·삭제 정책 |
| 예산 | 호출 비용과 추가 런타임 운영 허용량 |
| 다중 기기 | 동기화 범위와 기기별 쓰기 권한 |
| UI 편집 | 읽기만 제공할지, 사람의 수정도 수용할지 |

구체적인 통과 조건은 [검증 계획](https://github.com/Arous/hivemind/wiki/Validation)에 기록한다.
