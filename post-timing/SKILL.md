# post-timing — 과장 타이밍 후처리 절차

애니메이션 타이밍은 의도적 불균일이다. AI 보간은 홀드 프레임을
결손으로 읽어 지우므로, 생성 단계에서 과장 타이밍을 기대하지 않고
후처리로 재구성한다.

## 절차

0. **유효 비트 트림 먼저** — 생성 클립(8초)을 통짜로 쓰지 않고 `beat_window: [start_s,
   end_s]`(1.5~3.5초 권장) 구간만 잘라낸다. 절차·도구는 `post-edit-beat-trim` 스킬,
   자동 산출은 choreo `timeline_compile.recommended_beat_window`, 트림·배속·연결
   실행은 film-pipeline-mcp `post_edit_concat`. 생성은 반드시 `i2v-anchor`(start_frame +
   character_refs I2V 고정)로 한다.
1. 네이티브 프레임레이트로 뽑는다. 보간으로 부드럽게 만들지 않는다.
2. Choreo `timing` 선언으로 스케줄을 확정한다: 예비
   (anticipation_ms), 타격(strike_frames 1~2f), 회복(recovery_ms),
   임팩트 홀드(impact_hold_frames).
3. `engine.retime_frames(n, cadence=2|3, impact_frames=[...],
   impact_hold=N)` 계획대로 프레임을 솎는다. 3s=8fps 긴장,
   2s=12fps 기본, 1s=24fps는 타격 구간만.
4. 임팩트 프레임은 정지 삽입으로 박는다. 접촉 시각은 Choreo 접촉
   lint가 계산한 값을 쓴다. 밀도 기본값(액션 10초 1회)은 가정값이며,
   레퍼런스 밀도 예외(「한 치」 Kling 4.5, 28.2s 실전 관찰: 7+프레임)와
   결과 선행(접촉 전 잉크·스파크) 컷은 `effects-timing`·`post-edit-beat-trim` 참고.
5. 색은 공통 그레이드(LUT)로 컷 간 편차를 눌러준다. 팔레트 편차
   검출에서 재생성 후보가 된 컷은 그레이드로 덮지 말고 재생성한다.

## 상한

- 스미어 프레임의 형태 창작, 원화가 개인의 타이밍 감각(어디서
  얼마나 과장할지)은 규칙으로 복제되지 않는다.
- 솎기는 원본에 없는 포즈를 만들지 못한다. 예비·타격 포즈가
  생성 결과에 없으면 타이밍 재구성도 없다.
