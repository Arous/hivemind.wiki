# Hindsight 단독 검증 계획

2026-09-09 · **모든 런타임 시험 미실행**. 엔진 선택은 끝났고 Hindsight를 기준으로 검증한다. [현재 설계](https://github.com/Arous/hivemind/wiki/Final-Design).

| 영역 | 반드시 확인할 것 |
| --- | --- |
| 다중 agent | Claude→Codex→OpenCode 기억 공유, 실제 hook/plugin 실행, 첫 자동 조회·추가 조회 구별 |
| 실제 근거 | tool output/exit code 보존, tail 잘림·중단·손실 표기, assistant 성공 주장과 구별 |
| 범위 | 여러 Ubuntu·같은 basename 다른 repo·등록 upstream/fork·branch·과거 alias·혼합 세션 |
| 중복/단절 | ACK 유실·재전송·오래된 pending·복제 원문·디스크 한도·재연결 시 삭제 우선 |
| fork·branch 공유(Q21) | 다른 fork·branch의 관련 기억이 기본 검색·합성에서 배제되지 않음, 출처·검증 commit 보존, 다른 분기 성공을 현재 성공으로 오인하지 않음, 충돌 자동 덮어쓰기 없음 |
| 현재본(Q19) | 후보/채택 분리, 원자적 revision 교체, 늦은 정정/삭제 epoch, hash/근거 일치 |
| 삭제(Q20) | 협력적 취소 이후 실제 worker 종료, operation payload/export·bank history·snapshot·미러·offline·backup |
| 복구 | Hindsight+companion checkpoint, 최신 삭제 원장 먼저, 과거 backup 검색 격리, old generation 재사용 금지 |
| 비용 | 내부 추출·통합·정신모델·reflect/embedding 우회 없이 예약·정산·상한·실패 재시도 |

## 품질·가용성 목표

- 자동 승격 정확도 ≥95%, 한국어 top-5 적중률 ≥90%. 분모·표본·판정자를 남기고 모델 confidence로 대체하지 않는다.
- 필수 사례의 타 프로젝트 유출·삭제 재유입·과거 결정 회귀 각각 0건.
- 정상 연결·예산 내 완료 세션부터 현재본 반영까지 10분 목표. 보류는 사유를 표시하고 성공으로 계산하지 않는다.
- 연결된 관리 사본 삭제 24시간, backup 최대30일, 매일 백업·RPO24시간·RTO1일.
- 승격 coverage·보류율·잘린 근거도 보고한다. 전부 보류해 정확도만 통과시키지 않는다.

G0는 비공개 데이터 없는 fixture, G1은 승인 범위·예산을 설정한 소규모 실데이터, G2는 품질, G3는 장애·삭제·복구, G4는 대량 처리·운영 입력 완성이다. Q19/Q20 정책은 사용자 확정이다. 구현 후 이 정책의 준수 여부를 검증하며 현재 실행 검증은 하지 않는다.

장기 개발 자동화는 요구사항 완료율, 동일 실패 재발, 리뷰 결함, 작업당 비용·시간을 평가한다. 기억 수나 설명 길이를 성능 개선으로 간주하지 않는다. 작성자의 자기 보고만으로 성공 경험을 채택하지 않는다. [이전 ai-memory/융합 시험 조사](https://github.com/Arous/hivemind/wiki/Validation-Pre-Hindsight-Only)는 이력이다.
