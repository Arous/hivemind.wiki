# Hindsight 단독 구성과 선택적 읽기 미러

2026-09-09 · 엔진 채택·구체 계약 설계 중·미배포.

![단독 구성](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/memory-architecture.png)

[HTML 원본](https://raw.githubusercontent.com/wiki/Arous/hivemind/assets/memory-architecture.html) · diagram-design. 채택본 저장은 Q19 확정 결정이며 미구현이다.

각 Ubuntu의 수집기/에이전트는 SSH로 중앙의 제한된 창구에 접근한다. 중앙 companion이 정제 근거·job·삭제·비용·검증을 관리하며 Hindsight 공개 API를 호출한다. Hindsight가 세계 사실·경험·관찰·정신모델을 보존·갱신한다. 에이전트에 raw backend 자격증명을 주지 않는다.

검증된 현재본은 companion의 기존 SQLite에 본문·근거·revision snapshot으로 둔다(Q19 확정). Hindsight generated 페이지와 채택 상태를 구별한다. 추가 semantic engine이나 ai-memory는 없다. 상세 권한·상태·쓰기/검색 계약은 [현재 설계](https://github.com/Arous/hivemind/wiki/Final-Design)를 따른다.

Obsidian은 선택적 읽기 미러다. Hindsight Markdown export는 파생 페이지를 내보내며 검증된 현재본과 같은 상태라고 가정하지 않는다. 미러를 만들 경우 선택한 상태를 표시하고 삭제·재생성·생성물 재입력 방지를 포함한다. 사람이 미러 파일을 고쳐 현재 지식을 바꾸는 기능은 첫 버전 범위가 아니다.

[기존 융합·Mac·DeerFlow 구성 조사](https://github.com/Arous/hivemind/wiki/Architecture-and-Obsidian-Pre-Hindsight-Only)는 이력이다. 과거 도식은 현재 배포 지시로 사용하지 않는다.
