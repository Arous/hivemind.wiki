# Hindsight 단독의 명시적 삭제·재구축

2026-09-09 · **Q20 제안·미채택·미실행**. 단독 엔진은 확정됐으나 삭제의 운영 절충은 결정 전이다. Q17은 ai-memory 전용이므로 재사용하지 않는다.

## 추천 경로

일반 정정은 현재본과 근거 갱신으로 처리한다. **명시적 forget에만 영향 프로젝트 bank를 제거하고 살아남은 정제 근거로 새 generation을 재구축**한다. 다른 프로젝트의 기억을 지우지 않는다. 복잡한 파생 관계별 부분 삭제보다 구현 범위를 줄이지만 재추출 비용과 해당 프로젝트 경험 검색 중단을 수용해야 한다.

## 확인한 공개 경로

기준 pin `1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1`. 공통 prefix는 `/v1/default/banks/{bank_id}`다.

| 경로 | 확인한 역할과 한계 |
| --- | --- |
| GET /operations, GET /operations/{id} | 비동기 상태 조회. 목록 페이지네이션 완주 필요 |
| DELETE /operations/{id} | 취소 요청. 협력적 취소이며 cancelled 표시가 worker 완전 종료 증거가 아님 |
| DELETE /operations/{id}/delete | terminal operation 기록과 연결된 export archive 정리 경로 |
| DELETE /documents/{id} | 원본/facts 정리와 영향 관찰 무효화. 정신모델 본문·history·operation payload 전체 삭제 보장 아님 |
| DELETE bank root | bank·기억·관찰 이력·정신모델/이력·작업 등의 SQL 삭제/cascade. export blob 전체 삭제 보장은 별개 |

[취소](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-api-slim/hindsight_api/api/http.py#L7535) · [terminal 삭제](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-api-slim/hindsight_api/api/http.py#L7602) · [bank 삭제 구현](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-api-slim/hindsight_api/engine/memory_engine.py#L10141) · [취소의 협력적 동작](https://github.com/vectorize-io/hindsight/blob/1081a2ea4f68d686b3a7b6c4a571b0b0378c65e1/hindsight-docs/docs/developer/api/operations.mdx#L179).

## 제안 절차

1. 중앙과 별도 사본에 내용 없는 tombstone을 내구성 있게 기록하고 project deletion_epoch를 올린다. 원장 쓰기와 old-generation 경로 차단을 묶는다. 관련 snapshot·검색·늦은 후보·재수집을 즉시 차단한다.
2. 생존 정제 근거의 목록·hash·삭제 제외 결과를 확인한다. 관련 프로젝트의 신규 엔진 작업을 중지하고 old bank operations를 전부 열거해 취소 요청한다. cancelled만으로 종료를 판정하지 않는다.
3. 최종 제거 전에 실제 worker의 쓰기가 멈추도록 운영상 drain/정지한다. 공개 per-bank drain API는 확인하지 못했다. 필요하면 공유 Hindsight worker를 잠시 멈추므로 **다른 프로젝트의 합성·엔진 검색에도 일시 영향**이 있다. companion의 유효한 현재본 읽기는 유지할 수 있다.
4. 파일 참조를 잃기 전에 terminal export operation을 공개 경로로 정리한다. old bank를 공개 삭제하고 부재를 확인한다. 추적한 파일·로그·candidate·정제 근거·채택본 중 삭제 대상도 정리한다. 첫 버전은 정제 text만 ingest하고 첨부 업로드·임의 document export는 기본 경로에서 제외하는 제안이다.
5. 한 번 폐기한 bank ID는 재사용하지 않는다. 고정 설정으로 새 generation을 만들고 살아남은 정제 근거만 retain한다. 이전 observations·정신모델·오래된 backup을 그대로 import하지 않는다. fact ID가 달라지므로 대응을 다시 만든다.
6. 추출·통합·근거 연결·삭제 부재·적용 조건을 검증한 뒤 현재 라우팅을 새 generation으로 바꾼다. 실패하면 rebuilding을 반환하고 이전 bank로 fallback하지 않는다. 새 삭제가 도착하면 현재 epoch에 맞춰 계획을 다시 검사한다.
7. 연결된 미러·기기를 정리하고 offline 기기는 삭제 원장을 먼저 받은 뒤 replay한다. backup은 최대30일 만료하며 복구 환경은 삭제 원장을 적용하기 전 검색을 열지 않는다.

삭제 완료와 재구축 완료는 별도 상태다. 관리 사본에서의 제거는 24시간 목표 안에 처리하되 재추출은 예산 상한을 우회하지 않는다. 예산 부족이나 재추출 실패는 새 경험 검색 복구를 지연시킬 수 있어 별도 표시한다. RTO1일·현재본 가용성 목표와 양립할 용량/예산을 배포 전에 검증한다.

이는 논리적 데이터 제거·사본 보존 정책이며 DB 페이지/WAL의 포렌식 복구 불가능성을 보장하는 secure erase가 아니다. raw backend 자격증명을 native client에 주면 old bank를 재생성할 수 있으므로 중앙 경유·접근 제한은 필수다. 등록된 삭제 대상의 본문을 tombstone에 남기지 않는다.

## 수용할 절충

Q20은 프로젝트 단위 재추출 비용, 영향 프로젝트의 경험 검색 중단, 필요할 때 공유 worker 정지로 인한 다른 프로젝트 합성의 일시 중단을 허용할지에 관한 설계 결정이다. 거부 시 선택 삭제의 원본·관찰·history·operation·파일 전체 관계 추적과 동시성 정리를 설계해야 한다. 실행 승인이 아니다.
