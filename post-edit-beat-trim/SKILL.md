# post-edit-beat-trim — 유효 비트 트림 & 후편집 (Beat Trim & Post-Cut)

하네스 고정 원칙 1 (2026-12-20): Flow 8초 클립을 통짜(8초×N)로 이어 붙이지 않는다.
실제 액션·연출이 가장 깨끗한 **1.5~3.5초 유효 비트 구간만 트림**해서 연결한다.
서브클립 트리밍·스피드 램프·임팩트 프레임 같은 후편집 단계를 기본으로 둔다.

근거: 레퍼런스 영상 4편 분석(2026-12-20). 레퍼런스 컷 길이는 49593(만화 배틀)
평균 1.07초(42컷), 49592(손오공) 2.81초(31컷), 49589 4.29초(1생성 안 5샷 분할),
49594 4.81초(액션 컷은 1.5~3초)였다. 반면 우리는 8초 고정 클립 하나에 3인 무술
콤보를 우겨 넣어, 4초를 넘기면 집중력이 무너진 뒷부분(분신술·아군 오사)까지 영상에
실렸다. AI 생성은 **재료**만 만들고, 리듬은 편집이 만든다.

## 1. 유효 비트 구간 선언 — `beat_window`

클립(타임라인 구간)마다 잘라 쓸 구간을 초 단위 `[start_s, end_s]`로 선언한다.

```yaml
beat_window: [1.5, 3.5]     # 클립(구간) 시작 기준 [start_s, end_s] — 구간 t_start~t_end와 같은 시간축
```

- 좌표는 타임라인 구간(`t_start`–`t_end`)과 같은 시간축이고, 구간(클립) 안에 있어야
  한다. 8초 Flow 클립 하나가 한 구간이면 0~8초 안의 `[start_s, end_s]`다.
- 길이 밴드(가정값):
  - **1.5~3.5초** — 유효 비트 권장 구간(이상).
  - 1.0~4.0초 — 권장 밴드. 밖이면 경고.
  - 0.5~8.0초 — 하드 범위. 밖이면 오류(트림할 비트가 아님).
- `start_s < 0` 또는 `end_s <= start_s`는 오류. 선택 `clip_duration`(또는 `duration`)을
  선언하면 창이 그 길이를 넘을 때 오류다.
- 1.5초 미만의 짧은 구간은 구간 전체를 비트로 본다(트림할 것이 없음).

## 2. 후편집 절차 (기본 단계)

1. **생성**: 8초 클립은 통짜 완성본이 아니라 재료로 취급한다. `beat_window`는 생성
   전에 의도로 선언하거나(choreo `timeline_compile`이 `recommended_beat_window`를
   산출), 생성 후 눈으로 고른 구간으로 확정한다.
2. **트림**: 각 클립을 `[start_s, end_s]`로 자른다.
3. **배속(선택)**: 스피드 램프·슬로우모(0.5×)·스피드업(1.2~1.5×)은 편집 배속이다.
   생성 단계의 개체별 시간율(`timeline-spec`의 `entity_time`, `speed_ramp`)과 층이
   다르다 — 생성 때 넣은 `rate`는 프롬프트로만 번역되지만, 편집 배속은 프레임에
   100% 확실히 들어간다.
4. **임팩트 프레임**: 접촉·타격 순간에 정지 프레임(1~2f) 또는 흑백/화이트 플래시
   프레임을 박는다(`post-timing` 참고). 컷 길이는 1.5~3.5초, 타격 컷은 1초 안팎도 된다.
5. **그레이드·연결**: 컷 간 색 편차는 공통 LUT로 눌러주고(팔레트 편차로 재생성 후보가
   된 컷은 그레이드로 덮지 않는다), 트림한 비트들을 순서대로 이어 붙인다.
6. **검수**: 컷 안에 잘린 이음매(점프 컷)·경계 프레임 연속성, 전체 길이를 확인한다.
   - **결과 선행 컷**: "after contact" 프롬프트여도 잉크·스파크가 접촉 전에 먼저 터질 수 있다 — 「한 치」(Kling 4.5, 28.2s) 실전 관찰에서 7프레임 컷. 편집·블라인드 신선한 눈 검수에서 접촉 전 프레임을 잘라낸다.
   - **립싱크·연기 검수 (대사 컷)**: 1문장 클로즈업 데모 밖 Kling 실전 실패 모드 — ① 대사 종료 후 입이 계속 움직임 ② 컷 전환 시 얼굴 변형 ③ 상대 배우와 시선 불일치. **전속도 컷별 입 모양**을 본다(슬로우·1문장 단독 데모로 판정 금지). `film-pipeline-mcp clip_gate_check`는 `has_dialogue: true` 카드에 `post_dialogue_mouth_closed`·`eyeline_matched`·`full_speed_cut_review` 비차단 체크리스트를 띄운다.

## 3. 도구 배선

| 레포 | 기능 |
|---|---|
| `directingskill timeline-spec` | 구간 선택 필드 `beat_window: [start_s, end_s]` 어휘 |
| `choreo prompt_compile.timeline_compile` | 선언 검증(`beat_window_format`/`_range`/`_bounds`/`_length`) + 미선언 시 `recommended_beat_window` 자동 산출(기본 2.5초, 접촉 창→블로킹 이동→가장 느린 `speed_ramp` 지점→구간 중앙 기준). 결과 `recommended_beat_windows[]`에 `start_s`, `end_s`, `duration_s`, `clip_start_s`, `clip_end_s`, `source`, `anchor_source`, `in_recommended_band` |
| `Canvaslint` | `beat_window:` 줄 검사 — `beat_window_format`, `beat_window_range`, `beat_window_bounds`, `beat_window_length`, `beat_window_missing`(I2V 문맥에서 선언 없음 경고) |
| `film-pipeline-mcp` | `prepare_shot(beat_window=[start_s, end_s])` 검증·`i2v_anchor.beat_window` 노출, `post_edit_concat(clips=[{input, start_s, end_s, speed?}], output, execute=False)`(= `trim_beat_clips`)로 트림·선택 배속·연결 ffmpeg 커맨드 생성 및 실행 |

`post_edit_concat`은 각 클립에 `{input, start_s, end_s, speed?}`를 받아 ffmpeg
`trim/atrim → setpts/atempo → concat` 필터를 만들고, `execute=False`면 커맨드만
돌려준다. `prepare_shot`은 기본 컴팩트 응답이라 `stages.timeline`이 빠지므로,
`stages.timeline.recommended_beat_windows[].clip_start_s/clip_end_s`가 필요하면
`prepare_shot(full=True)`로 호출한다(컴팩트 기본 응답에서는 `i2v_anchor.beat_window`
또는 `flow.beat_window`의 `start_s`/`end_s`를 쓴다). 그 `clip_start_s`/`clip_end_s`(또는
`start_s`/`end_s`)를 그대로 넘기면 choreo가 산출한 유효 비트가 편집에 바로 연결된다.

ffmpeg 단건 예(한 클립 트림 + 1.5× 배속):

```sh
ffmpeg -y -i clip01.mp4 -filter_complex \
  "[0:v]trim=start=1.5:end=3.5,setpts=(PTS-STARTPTS)/1.5[v0]; \
   [0:a]atrim=start=1.5:end=3.5,asetpts=PTS-STARTPTS,atempo=1.5[a0]" \
  -map "[v0]" -map "[a0]" -c:v libx264 -crf 18 -c:a aac beat01.mp4
```

## 한계

- 길이 밴드(1.5~3.5초 등)는 레퍼런스 4편 분석에서 나온 **가정값**이다. 작품·리듬에
  따라 조정하되 `beat_window`에는 실제 숫자를 남긴다.
- 어디가 "가장 깨끗한 비트"인지는 사람 눈(또는 검수 프레임)이 정한다. 도구는 선언된
  구간의 형식·길이 검사와 자동 후보(기준점 기반) 산출까지만 한다.
- 트림은 원본에 없는 포즈를 만들지 못한다. 생성 클립 안에 비트가 없으면 다시 뽑는다.
