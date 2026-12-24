# Transitions

핵심 질문: 무엇이 관객을 컷 너머로 데려가는가. 소리·움직임·형태·의미 중 하나가 이어지면 컷이 숨고, 없으면 다리를 찾거나 의도적으로 드러내라.

- hard cut: 기본. 아무것도 없음
- cut on action: 움직임 중간(1/3 지점)에서 컷, 동작이 이음새를 숨김
- J-cut: 다음 샷 소리가 먼저. 새 장소·화자 진입, 기대감
- L-cut: 이전 샷 소리가 남음. 반응에 머무르기, 감정 잔류. 대화 규칙: L로 나가고 J로 들어감. 오프셋 8-20프레임
- match cut: 형태·색·움직임·의미 공유. 뼈→우주선. 시간·공간 도약
- jump cut: 같은 구도 시간 삭제. 불안·압축
- cutaway/insert: 반응·소품으로 빠지기
- cross-cutting: 동시 두 장면 교차, 수렴 긴장
- eyeline match: 시선→본 것. POV는 look→see→react 삼단
- dissolve/fade/wipe: 시간 경과·장 전환 신호. 남용하면 밤티

Choreo 연결: 콘티 장부 shot 목록이 전환 선언 자리. continuity lint가 상태 점프 검출.
이음매 연속성: 다음 컷 `start_frame_ref`는 이전 컷의 실제 마지막 프레임(`end_frame_ref`)을 쓴다 — 의도적 컷은 `override_reason` 기록(`film-pipeline-mcp clip_gate_check`).

출처: dfirentals.com J/L/match cut guide, datafield.dev chapter 28, studentfilmmakers.com
