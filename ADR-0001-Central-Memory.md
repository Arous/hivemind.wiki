# ADR-0001: 여러 Ubuntu에서 중앙 기억 공유

상태: **accepted — 설계 결정, 미구현** · 결정일: 2026-09-09 · 근거: 최종 설계 인터뷰 Q5·Q6 사용자 답변.

본인 소유 여러 Ubuntu의 프로젝트 기억은 중앙 Ubuntu 한 곳에서 저장·갱신한다. 기기별로 정본을 만들고 병합하는 대신 중앙 정본을 선택하여 현재 결정의 충돌과 삭제 전파 책임을 한곳에 모은다. 그 대가로 중앙 서버에 연결되지 않은 동안 공유 기억을 검색할 수 없다. 각 기기의 작업과 수집은 계속하고 전송 대기 자료를 재연결 시 보낸다. 팀 사용과 오프라인 검색 복제본은 첫 버전에 포함하지 않는다.

[최종 설계](https://github.com/Arous/hivemind/wiki/Final-Design) · [요구사항](https://github.com/Arous/hivemind/wiki/Requirements-and-Decisions)
