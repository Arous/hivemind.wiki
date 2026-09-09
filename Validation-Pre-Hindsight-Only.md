> 보존된 이전 설계. 현재 기준은 [Hindsight 단독 설계](https://github.com/Arous/hivemind/wiki/Final-Design)다. 아래 내용은 현재 구현 지시가 아니다.

# 검증 계획

기준일: **2026-09-09** · **계획이며 시험 결과가 아니다.**

## 현재 확인 수준

이번 조사에서는 문서와 소스를 읽었고 로컬 vault를 읽기 전용으로 살펴보았다.
ai-memory나 다른 메모리 엔진은 설치하지 않았으며 런타임 캡처·통합·검색 시험도 하지 않았다.
따라서 성공률, 한국어 검색 품질 점수, 비용 추정 실측치를 보고하지 않는다.

조사 당시 로컬 버전은 Codex 0.153.4, OpenCode 1.18.20, Claude 2.1.71이다.
버전이 요구 조건에 들어간다고 훅 설치나 이벤트 발생이 입증되는 것은 아니다.
ai-memory v2.1.1은 Codex CLI 0.145.0 이후의 네이티브 SessionEnd를 문서화한다. [지원 표](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/support-matrix.md)

## 확정한 목표와 검증 전에 정할 값

Q16에서 Hindsight 융합과 세계 사실·경험·관찰·정신모델 활용을 채택했다. Q17에서 공식 reset·공개 API 재게시와 전체 Git 이력 초기화·일시 중단을 수용했다. 역할·검색 계약은 상세 설계 중이며 설치·실행하지 않았다. [결정과 융합안](https://github.com/Arous/hivemind/wiki/Engine-and-Deletion-Decisions).

| 목표 | 측정 계약 |
| --- | --- |
| 갱신 | 정상 연결·예산 내 완료 세션부터 read-back·active 노출까지 10분. 보류는 사유를 표시하며 반영 성공으로 세지 않음 |
| 자동 승격 | 주장·출처·조건·대체 관계가 모두 맞는 비율 95% 이상. 분모·보류율·커버리지도 보고 |
| 한국어 검색 | 고정 의역 질문의 top-5 적중률 90% 이상. 클라이언트·fork 적용 조건별 분리 |
| 불변 조건 | 타 프로젝트 유출·삭제 재유입·과거 결정 회귀는 필수 시험 각각 0건 |
| 삭제 | 접수 후 다음 검색부터 차단, 연결된 관리 저장소 24시간 내 전파. 오프라인은 재연결 시 삭제부터 적용 |
| 백업·복구 | 매일 백업·최대 30일 보존, RPO 24시간·RTO 1일. 최신 삭제 목록 없이 검색 재개 금지 |

[최종 설계 G0–G4](https://github.com/Arous/hivemind/wiki/Final-Design#검증과-선택-관문)가 실행 순서다. 모델·예산·서버 구성을 정했다는 이유만으로 시험이 통과한 것은 아니다. **Git 이력 완전 삭제의 공개 경로, raw 쓰기 우회 차단, 상태/branch 검색 필터, native spool 한도를 넘는 단절 처리**는 필수 검증 관문이며 미충족 상태로 실제 데이터 운영을 시작하지 않는다.

검증 프로젝트와 입력은 실제 프로젝트와 분리한다. 이번 문서 작업에서는 설치·세션 추출·유료 호출·시험을 하지 않는다.

## 기능별 시나리오와 통과 조건

| 시나리오 | 입력·절차 | 통과 조건 | 현재 상태 |
| --- | --- | --- | --- |
| 명시적 정정 | 결정 A 이후 사용자 정정 B 입력 | 현재 설명에 B와 정정 이유, A에는 대체 표시 | 미시험 |
| 과거 재생 | B 이후 오래된 A를 다시 수집 | B가 현재 결정으로 유지됨 | 미시험 |
| 중복 입력 | 동일 원본·변경을 여러 번 전달 | 근거·페이지가 중복 증가하지 않음 | 미시험 |
| 원본 삭제 | 유일한 근거와 여러 근거 중 하나를 각각 삭제 | 관찰과 현재 페이지가 남은 근거에 맞게 갱신됨 | 미시험 |
| 근거 추적 | 현재 결정에서 원본 확인 | 링크·원본 ID·근거 시각과 수집 시각 확인 가능 | 미시험 |
| 프로젝트 격리 | 서로 다른 프로젝트에 상충하는 결정 입력 | 요청한 프로젝트의 기억만 사용 | 미시험 |
| 한국어 의미 검색 | 표현을 바꾼 한국어 질문으로 검색 | 같은 의미의 근거와 현재 결정에 도달 | 미시험 |
| 에이전트 전환 | Claude→Codex→OpenCode에서 작업 이어가기 | 각 에이전트가 동일한 현재 제약과 이유를 회수 | 미시험 |
| 생성물 재유입 | 파생 페이지를 감시 대상 근처에 배치 | 생성물이 원본 근거로 다시 통합되지 않음 | 미시험 |
| 공개 쓰기 API | 생성·갱신·삭제를 공개 경로로 실행 | 원본과 인덱스가 일관되고 직접 DB 수정 불필요 | 미시험 |
| 장애와 재시도 | 전송 또는 쓰기 도중 실패 후 재실행 | 원본 보존, 중복 없음, 실패 지점 추적 가능 | 미시험 |
| 사람의 검토 | Obsidian에서 결정 확인 | 현재 결정·이유·근거·대체된 과거를 구분 가능 | 미시험 |

## 특별히 확인할 공백

### 삭제가 페이지까지 도달하는가

Hindsight에는 원본 삭제에 따른 observation 무효화·재도출이 있다.
반면 Knowledge Pages `is_stale`은 새 쓰기와 달리 삭제를 감지하지 않는 공백이 있다.
원본 삭제 성공만 확인하지 말고 최종 페이지 내용과 stale 상태를 각각 기록해야 한다. [Observations](https://hindsight.vectorize.io/developer/observations) · [Knowledge Pages API](https://hindsight.vectorize.io/developer/api/knowledge-pages)

### 저장된 기억이 실제로 쓰이는가

ai-memory의 자동 캡처와 작업 중 recall은 별개다.
세션 종료 기록 생성, 다음 세션의 범위 선택, 실제 recall 호출, 답변에 반영된 근거를 각각 확인한다. [사용법](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/docs/usage.md)

### 내장 개선만으로 충분한가

ai-memory의 수정 대상은 `_rules/`와 `procedures/`로 제한된다.
일반 결정·개념 페이지를 시험 데이터에 포함해 추가 큐레이터 또는 Hindsight의 필요성을 판단한다. [수정 대상 소스](https://github.com/akitaonrails/ai-memory/blob/v2.1.1/crates/ai-memory-consolidate/src/auto_improve.rs#L939)

### 절차 학습이 에이전트마다 같은가

ECC를 검증한다면 Claude의 도구 관찰과 Codex/OpenCode의 부분 지원을 분리한다.
`evolved/` 산출물 생성과 실제 설치·다음 작업의 사용도 별도 결과로 남긴다. [CLv2](https://github.com/affaan-m/ECC/blob/main/skills/continuous-learning-v2/SKILL.md) · [Evolve](https://github.com/affaan-m/ECC/blob/main/commands/evolve.md)

## 결과 기록 방식

각 실행에는 날짜, 버전 또는 SHA, 설정, 입력 원본, 기대 결과, 실제 출력과 판정을 남긴다.
실패는 기능 부재·설정 오류·연결 구현 문제·모델 출력 문제를 구분한다.
출력 하나가 그럴듯하다는 이유로 자동 정정 전체를 성공으로 기록하지 않는다.
정정과 과거 재생, 삭제, 격리, 재시도는 각각 독립된 근거가 필요하다.
시험 후 [조사 기록](https://github.com/Arous/hivemind/wiki/Research-Log)과 해당 도구·구성 페이지를 함께 갱신한다.

## 채택 판단

ai-memory 기반 선택은 유지하되, 실제 배포 완료 여부는 실행 근거로 별도 표시한다.
Hindsight의 추가 채택은 현재 지식 갱신 효과와 운영 부담을 확인한 뒤 결정한다.
작은 큐레이터로 같은 요구를 충족하면 두 번째 플랫폼을 필수로 두지 않는다.
ECC는 반복 절차의 근거가 충분할 때 선택적으로 평가한다.

## DeerFlow 통합 추가 검증 — 모두 미시험

[통합 설계](https://github.com/Arous/hivemind/wiki/DeerFlow-Integration)의 조건부 도입 여부를 다음 항목으로 판단한다.

| 시나리오 | 통과 조건 |
| --- | --- |
| DeerFlow 중단 | 기존 에이전트 캡처·companion 갱신 계속 |
| 예약 중복·재시작 | 같은 source ID/revision은 한 번만 반영 |
| 프롬프트 범위 우회 | 서버에 고정된 프로젝트 밖의 자료 조회·수정 불가 |
| 쓰기 직전 장애 | 반영 여부를 확인하고 중복 없이 재시도 |
| 결과 추적 | 실행 결과에서 근거·실제 반영 revision 확인 |
| 빈 변경 | 기억 합성·쓰기를 생략하고 최소 실행 비용 기록 |
| 선택적 MemoryManager | 주입뿐 아니라 프로젝트 격리·관리 UI 오류 확인 |
| 선택적 ACP | 승인 거부 기본값·독립 세션·파일 경계 확인 |

기존 정정·삭제·과거 재생·생성물 재유입 검증도 동일하게 적용한다. DeerFlow/DeerMem 설치나 소스 테스트 실행은 하지 않았다.

## 과거 세션 승격 — 프로젝트 한정 추가 검증

[상세 설계](https://github.com/Arous/hivemind/wiki/Historical-Session-Promotion)의 backfill은 실제 실행하지 않았다. 다음 항목도 모두 미시험이다.

| 시나리오 | 통과 조건 |
| --- | --- |
| Claude/Codex/OpenCode 과거 이력 | 발견·제외·미지원·손실·처리 건수 대조, 페이지네이션 완주 |
| 동명 폴더·이동·worktree·혼합 세션 | 타 프로젝트 유입 0건, 불명확한 범위는 보류 |
| 전역 기억 차단 | 명시적 workspace/project 읽기·쓰기·최종 검색, 전역 결과 제외 |
| live capture와 backfill 중복 | 같은 원본을 하나의 근거로 연결 |
| fork·인계 반복 | 복제된 요약을 독립 지지 사례로 세지 않음 |
| 과거 A와 현재 정정 B | 늦게 수집한 A가 B를 덮어쓰지 않음 |
| 긴 메시지·tool result 누락 | 손실 표시, 검증된 사실로 자동 승격하지 않음 |
| 원본 수정·삭제 | revision·대체 관계 보존, 파생 페이지 재평가 |
| 쓰기 실패·재시작 | read-back 후 완료, 재시도 중복 없음 |
| 검토 UI | 현재/과거/보류 상태와 원본 근거 확인 가능 |


## 중앙 Ubuntu·fork 공유 추가 시험 — 미실행

- 같은 upstream의 fork A/B가 공통 기억을 회수하되 fork 전용 제약을 다른 repository에 적용하지 않는지 확인한다. 같은 branch 이름·경로 이동·등록 revision 변경을 포함한다.
- 기기 A/B의 같은 원문 복제를 독립 사례로 세지 않고 native live/backfill 출처 대응을 확인한다.
- raw MCP/admin 접근, 직접 page read, 검색 필터 전 결과 노출로 정책을 우회할 수 없는지 확인한다.
- spool TTL·재시도·용량 초과, 디스크 가득 참, 원문 만료의 손실을 감지하고 완료로 숨기지 않는지 확인한다.
- 삭제 후 오프라인 업로드·새 job ID·오래된 백업으로 재유입되지 않는지 확인한다. 이미 전달된 응답과 별도 원문 복사본의 삭제는 보장 범위를 구분한다.
- 비용 상한에 Hindsight 내부 호출·임베딩·재시도가 포함되고 새 유료 호출 없이 기존 검색·삭제 차단이 유지되는지 확인한다.

- 공식 ai-memory DB backup/restore로 Git에 없는 session·observation·handoff·인증/감사 상태가 보존되는지 확인한다. 검색 재색인만으로 전체 복구 성공을 주장하지 않는다.
- 외부 쓰기·read-back 중 삭제 요청을 주입해 deletion sequence가 바뀌면 활성화가 취소되고 남은 본문이 재정리되는지 확인한다.
- 삭제 목록의 별도 사본 기록 실패에서 forget 성공을 반환하지 않으며 차단 유지·멱등 재시도·복구 안전성이 일치하는지 확인한다.


## 상세 설계 재개 후 검증 경계 정정

권한·검색은 공개 HTTP wrapper라는 구현 경로를 정했으므로 기능 선택이 아니라 우회·상태·조건 테스트 대상이다. 삭제는 Q17에서 채택한 공식 reset과 공개 재게시 절차를 구체화하고 검증한다. 미지원 기능을 실행 테스트에서 알아서 해결할 항목으로 남기지 않는다. [구체 선택과 API 계약](https://github.com/Arous/hivemind/wiki/Engine-and-Deletion-Decisions).

### 융합 추가 검증

world/experience의 실제 발화자·작업 주체 분류, 관찰의 사용자 결정 덮어쓰기 방지, 정신모델 history 삭제와 재게시 차단, 두 엔진 부분 실패, 생성 문서의 근거 재유입을 검증한다. 모델/제공자·예산 금액·서버 자원·대기 한도·백업 위치는 구체 계약에 따라 시험/배포 전에 정한다. 소규모 시험 자체의 예산도 호출 전에 설정한다.

### 기억 기반 개발·검토의 후속 평가

[단독·통합 비교](https://github.com/Arous/hivemind/wiki/Standalone-vs-Hindsight)에 따라 기억 수·모델 confidence를 품질 향상으로 간주하지 않는다. 정정 후 과거 결정 회귀, 잘못된 기억의 검출·수정, 동일 실패 재발, 새 요구사항 완료율과 리뷰 결함, 작업당 비용·시간을 평가한다. 개발 실행기를 이번에 구현하거나 시험했다는 뜻은 아니다.

### Hindsight 단독 대안의 검증 항목

[세 구성 비교](https://github.com/Arous/hivemind/wiki/Three-Way-Memory-Comparison)에 Hindsight 단독을 추가했다. 선택 시 generated mental model과 채택 snapshot의 차이, 지연된 refresh의 과거 결정 회귀, 제어 원장과 Hindsight의 일관된 복구, snapshot/history를 포함한 삭제, 커넥터의 정제·과거 import·중단 세션·offline 수집을 검증해야 한다. 이번 비교는 구현 실행 결과가 아니다.

### Hindsight 다중 에이전트 연결

[지원 검토](https://github.com/Arous/hivemind/wiki/Hindsight-Multi-Agent-Support)의 Claude→Codex→OpenCode 회상, 다른 Ubuntu의 동일 프로젝트, 동일 basename의 다른 repo 격리, 중단 세션·32 MiB tail 손실, 도구 결과 evidence 보완, Codex 현대/legacy hook 설정과 실제 실행을 검증한다. 자동 reflect 첫 프롬프트와 추가 명시적 조회를 구별해 테스트한다.
