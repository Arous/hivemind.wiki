# 프로젝트 기억을 축적하고 갱신하는 위키

기준일: **2026-09-09** · 상태: **조사 문서 게시, 메모리 런타임 미설치·미시험**

이 위키는 Claude Code, Codex, OpenCode를 오가면서 프로젝트의 중요한 맥락을 유지하고, 새 근거에 맞추어 현재 지식을 갱신하기 위한 조사와 결정을 기록한다.
사용자가 **ai-memory를 기반으로 채택**했다. 이는 도구 선택이며 설치 완료를 뜻하지 않는다.
**Hindsight는 지식 갱신을 보완하는 추천안**이고, 채택·연동·운영 검증은 아직 하지 않았다.

## 현재 결정

| 항목 | 상태 | 의미 |
| --- | --- | --- |
| ai-memory | 기반 채택 | 세 에이전트의 캡처와 공통 검색 진입점으로 사용하려는 결정 |
| Hindsight | 추천, 미검증 | 관찰 통합과 현재 지식 페이지 갱신을 보완할 후보 |
| ai-memory–Hindsight 연결 | 별도 구현 필요 | 공식 연결을 확인하지 못했으며 구현하지 않음 |
| ECC Continuous Learning v2 | 선택적 후보 | 반복되는 작업 절차 학습이 필요할 때 검토 |
| 과거 세션 승격 | 프로젝트 한정 요구 확정 | 출처 검증 후 장기기억으로 선별 승격. 구현 전 |
| DeerFlow | 조건부 후보, 미검증 | 예약 검토·실행 이력 UI. 기억 기반 교체는 추천하지 않음 |
| Obsidian | 읽기 전용 미러 제안 | 사람이 현재 지식과 근거를 검토하는 창구 |
| 운영 요구 | 일부 확정 | 1인·여러 Ubuntu·중앙 서버 공유, 정제 발췌 외부 전송, 자동 반영·삭제 원칙 확정. 비용 금액과 운영 세부는 후속 |

ai-memory는 Git Markdown 위키를 원본으로 두고 SQLite를 파생 인덱스로 쓰며, Claude/Codex/OpenCode의 네이티브 캡처와 MCP를 제공한다. 평가 기준은 2026-09-08에 릴리스된 v2.1.1이다. [릴리스](https://github.com/akitaonrails/ai-memory/releases/tag/v2.1.1) · [지원 표](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/support-matrix.md)

Hindsight의 Knowledge Pages는 관련 관찰이 바뀌면 현재 설명을 증분 갱신하는 기능이다. 이 기능이 ai-memory와 자동으로 연결되는 것은 아니며, 두 시스템 사이의 연결은 제안 단계다. [Knowledge Pages](https://hindsight.vectorize.io/developer/knowledge-pages)

## 해결하려는 문제

대화가 저장되어도 현재 결정이 무엇인지, 왜 그렇게 결정했는지, 과거 결정을 무엇이 대체했는지 찾기 어려울 수 있다.
세션마다 같은 설명을 반복하지 않으려면 기록량보다 유효한 지식의 선택과 갱신이 중요하다.
작업 중의 임시 계획은 남기되, 프로젝트 전체에 적용할 제약과 혼동하지 않아야 한다.
사람이 읽을 수 있어야 잘못된 자동 요약과 오래된 결론도 발견할 수 있다.

이 문서에서 말하는 개선은 **에이전트가 사용하는 외부 기억의 개선**이다.
모델 가중치를 학습하거나 모델 자체의 능력이 자동 향상된다고 주장하지 않는다.

## 목표 흐름

1. 작업과 대화에서 근거를 수집한다.
2. 일회성 정보와 오래 유지할 정보를 구분한다.
3. 새 근거로 현재 지식을 합성하고 이전 결론의 대체 관계를 남긴다.
4. 다음 작업에서 프로젝트 범위에 맞는 기억을 검색해 사용한다.
5. 사람이 현재 설명과 원문 근거를 검토한다.

이 흐름 전체가 이미 동작한다고 검증한 것은 아니다.
문서·소스 조사로 확인한 개별 기능과, 별도로 만들어야 할 연결을 각 페이지에서 구분한다.

## 최종 설계 진행

[최종 설계 검토 초안](https://github.com/Arous/hivemind/wiki/Final-Design)에서 전체 문서 검토와 설계 인터뷰를 진행 중이다. 아직 최종 합의 전이며 구현하지 않았다. [용어집](https://github.com/Arous/hivemind/wiki/CONTEXT).

## 페이지 안내

| 페이지 | 읽을 내용 |
| --- | --- |
| [요구사항과 결정](https://github.com/Arous/hivemind/wiki/Requirements-and-Decisions) | 기억 계층, 채택 이유, 미결정 조건 |
| [기반 도구](https://github.com/Arous/hivemind/wiki/Baseline-Tools) | 최초 다섯 후보와 ai-memory의 정확한 범위 |
| [지식 진화 후보](https://github.com/Arous/hivemind/wiki/Evolution-Tools) | Hindsight, ECC, 대안과 얕게 조사한 후보 |
| [구성과 Obsidian](https://github.com/Arous/hivemind/wiki/Architecture-and-Obsidian) | 제안 연결, 데이터 경계, 읽기 미러 |
| [DeerFlow 통합 검토](https://github.com/Arous/hivemind/wiki/DeerFlow-Integration) | 소스 분석, 내장 메모리 한계, 최소 MCP 통합안 |
| [과거 세션 승격](https://github.com/Arous/hivemind/wiki/Historical-Session-Promotion) | 프로젝트 격리, 기술 비교, 추출·검증·반영 설계 |
| [검증 계획](https://github.com/Arous/hivemind/wiki/Validation) | 정정·삭제·격리·한국어 검색 검증 조건 |
| [조사 기록](https://github.com/Arous/hivemind/wiki/Research-Log) | 조사 범위, 별 수, 정정 사항, 유지 규칙 |

## 읽을 때의 기준

- “지원”은 문서나 소스에 구현이 있다는 뜻이며, 이 환경의 실행 성공을 뜻하지 않는다.
- “추천”은 요구사항에 대한 판단이며, 사용자 채택을 대신하지 않는다.
- 별 수는 조사 시점의 인기도 지표이며, 품질 점수나 검증 결과가 아니다.
- 공개 문서 위키와 ai-memory가 운영할 런타임 기억 위키는 별개의 저장소다.
- 이번 작업으로 조사 문서와 도식을 게시했다. 메모리 엔진 설치·연동은 수행하지 않았다.
