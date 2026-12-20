# timeline-spec — 시간축 명세 어휘

영상 시간축 위 선언 어휘. 엔진이 아니라 어휘다. 컴파일·판정은 choreo
`prompt_compile.timeline_compile`, 검수는 framecheck `video_check` 몫.
구조는 서소영 서재의 VideoSpec 계열 글에서 차용(원문 복제 아님,
수치 주장 인용 금지): https://seosoyoung.eiaserinnys.me/posts/

## 5축 선언 (구간마다)

구간(segment)은 `t_start`–`t_end`(초)와 아래 5축을 선언한다.

- Subject: 누가/무엇이, 정체성 고정 조건
- Scene: 장소·조명·소품 상태
- Motion: 피사체 움직임 (카메라 움직임과 분리 선언)
- Spatial: 화면 내 위치·깊이·축선 쪽(screen_side)
- Camera: 수치로 선언 — 앵글, 높이, 렌즈 mm, 초점 거리, 이동 종류·속도

수치 없는 형용사 단독 선언 금지("웅장하게", "역동적으로"만으로는
선언이 아니다). 형용사는 수치·물리 증거와 함께만 쓴다.

## 키프레임·램프·전환

- 구간 키프레임: 구간 경계마다 5축 상태 스냅샷. 경계에서 무엇이
  바뀌는지(state_diff: 소품·감정·조명·위치)를 명시한다. 상태 diff는
  스켈레톤 추출·재배열(stillgen)과 다른 층이다.
- 스피드 램프: `speed_ramp: [{t, rate}]` 배속 곡선. rate>0, t 오름차순.
  전역 배속 전용이다 — 개체별 정지·가속·탈색은 아래 `entity_time`에서만 선언한다.
- 전환 열거형: hard_cut | match_cut | action_cut | j_cut | l_cut |
  dissolve | whip_pan | neutral_insert. 축선 횡단은 neutral_insert
  또는 axis_cross 선언 없이는 금지.

## 개체별 시간율 (`entity_time`, 2026-12-19)

전역 배속(`speed_ramp`)과 다른 층. 구간마다 개체별 시간율과 색을 선언한다.
효과 이름이 아니라 개체별 상태 선언이다.

```yaml
entity_time:
  - entity: protagonist
    rate: 1.0
    color: full
  - entity: others          # 와일드카드: 명시 안 된 개체 전부 (구간당 최대 1개)
    rate: 0.0
    color: desaturated
  - entity: cup
    rate: 0.0
    color: desaturated
    release_on_contact: protagonist   # 접촉 중에만 rate 1.0
```

- 형태: 구간(segment)마다 `entity_time: [{entity, rate, color, release_on_contact?}]`.
  같은 구간에 알 수 없는 필드는 컴파일 손실(`dropped`)로 기록된다.
- `rate`: **0.0 이상의 실수**. `rate=0.0`(완전 정지)은 `entity_time` 안에서만 허용한다.
  전역 `speed_ramp`는 기존대로 `rate > 0`만 허용(0 이하는 린트 오류 유지).
  **1.0 초과도 허용**한다 — 개체별 가속과 상대 배속 차이(예: 전투신 주인공 1.5,
  주변 적 0.8~1.0). 음수는 금지(린트 오류). 개체별 `rate` 수치는 모델이 직접 제어하지
  못하므로 컴파일에서 구간으로 양자화해 물리 동작 증거로 번역하고, 원값과 구간을
  `unsupported`(`loss: quantized`)에 남긴다.
- `color`: `full` | `desaturated`. `desaturated`는 회색(탈색) 유지.
- `others`: 와일드카드 — 명시하지 않은 개체 전부. 구간당 하나만, 명시 개체와 중복 금지.
- `release_on_contact: <entity>` — 그 개체에 접촉하고 있는 동안에만 `rate: 1.0`, 손을 떼면
  멈춘 자리에서 다시 `rate: 0.0`. 같은 `entity_time`에 선언된 상대 개체 이름이어야 하고
  (`others` 불가, 자기 자신 불가), 해당 항목의 `rate`는 0.0이어야 한다. 접촉 시작·종료
  시각은 `state_diff`에 기록한다:

  ```yaml
  state_diff:
    contacts:
      - entity: cup
        with: protagonist
        contact_start_s: 3.2
        contact_end_s: 6.4
  ```

  `contact_start_s`/`contact_end_s`(또는 `start_s`/`end_s`)는 숫자이고, 구간
  `t_start`–`t_end` 안에서 `start < end`여야 한다. 기록이 없거나 구간 밖이면 린트 오류.
- **해제 구간 경계**: `rate: 0.0` 또는 `color: desaturated`가 하나라도 있는 구간(동결 구간)의
  다음 구간은 **한 구간 경계에서** 전 개체 `rate: 1.0`, `color: full` 복귀를 선언해야 한다.
  예: `entity_time: [{entity: others, rate: 1.0, color: full}]`. 동결 구간에 `others`가
  있었다면 해제 구간에도 `others`가 있어야 전 개체 복귀가 된다(개별 명시 복귀도 가능).
  해제 구간은 동결 구간의 `t_end`에서 시작해야 한다. 동결 구간이 마지막이면 린트 오류.
- 동결이 아닌 구간에서 `rate`가 개체마다 다르면(예: 1.5 vs 0.8) 상대 배속 차이를
  물리 동작 증거로 번역해 선언한다(빠른 쪽 잔상·느린 쪽 반응 지연).

### 추상어 금지 — 물리 증거 번역 가이드

"시간정지"·"시간 정지"·"time stop" 같은 추상어 **단독 선언은 금지**한다(린트 오류).
어떤 개체가 어떤 상태인지 + 화면에서 보이는 물리 증거로 번역한다. 컴파일 문장은
구간마다 반복 선언한다: "X만 컬러로 움직이고 나머지는 회색으로 완전히 정지".

| 추상 선언 | 금지 | 물리 증거로 번역 |
|---|---|---|
| 시간정지 | "시간정지" | "protagonist만 컬러로 움직이고 나머지는 회색으로 완전히 정지 — 공중에 떠 있던 물방울이 그대로 멈춰 있음, 머리카락과 옷자락이 흔들리지 않고 멈춰 있음, 입을 벌린 표정이 그대로 유지됨" |
| 동결 해제 | "시간 재개" | "모든 개체가 컬러로 돌아오고 멈춰 있던 물방울·옷자락·사람들이 원래 속도로 한꺼번에 다시 움직이기 시작함" |
| 개체 가속 | "주인공이 더 빠름" | "protagonist는 1.5× 빠른 속도로 움직이고 others는 눈에 띄게 느린 0.8× 속도로 반응함 — 빠른 쪽 팔다리 궤적에는 잔상이 길게 끌리고, 느린 쪽 동작은 여러 프레임에 걸쳐 천천히 이어짐" |

- 동결 개체는 자세·표정·위치가 불변. 카메라 이동에 따른 시차만 허용.
- 구간에 선택 `evidence: [문장, ...]`가 있으면 기본 물리 증거 표를 대신한다.
- 컴파일·린트: choreo `timeline_compile`. 검수: Framecheck `video_check`
  (`freeze_proxy` — 동결 구간 비주인공 영역 차분 `freeze_diff`·채도 분리 `color_isolation`·
  동결 물건 이동·해제 첫 프레임 연속성, `speed_contrast_proxy` — 가속 구간 모션 에너지).

## 액션 블로킹 (`blocking`, 2026-12-19)

구간 5축 산문(subject·scene·motion·spatial)은 `timeline_compile`에서 action-blocking
산문 린트를 받는다(인물 교차·근접 거리 누락·과장 트리거·원인 없는 넘어짐·사격 off-hand).
timeline 최상위에 `blocking: {layout, cast, actions, movements}`를 선언하면
choreo `action_blocking.validate_blocking`이 레인·facing·진영(ally/enemy)·
contact 0.5~1.0m·causation 3박자·off-hand 고정을 검사하고 `compile_blocking`이
영어 프롬프트 조각을 낸다. 선언된 movements·off-hand는 산문 린트를 통과시킨다.
어휘·규칙표는 `action-blocking` 스킬 참고.

## 유효 비트 구간 (`beat_window`, 2026-12-20)

하네스 원칙 1(8초 통짜를 잇지 않고 1.5~3.5초 유효 비트만 후편집 트림)의 구간 어휘다.
구간(클립)마다 잘라 쓸 구간을 초 단위로 선언한다(`post-edit-beat-trim` 스킬 참고).

```yaml
beat_window: [1.5, 3.5]   # 구간(클립) 시작 기준 [start_s, end_s], 구간 t_start–t_end 시간축
```

- 구간 안(`t_start`–`t_end`)에 있어야 하고 `0 <= start_s < end_s`.
- 길이(가정값): **1.5~3.5초** 권장 유효 비트, 1.0~4.0초 밴드 밖은 경고, 0.5~8.0초
  하드 범위 밖은 오류. 1.5초 미만 구간은 구간 전체가 비트다.
- 선언이 없으면 choreo `timeline_compile`이 기본 2.5초로 `recommended_beat_window`를
  산출한다 — 접촉 창(`state_diff.contacts`) → 블로킹 이동(`blocking.movements`) →
  가장 느린 `speed_ramp` 지점 → 구간 중앙 순으로 기준점을 잡고, 결과
  `recommended_beat_windows[]`와 `timeline_json.events[].recommended_beat_window`에
  `start_s`/`end_s`/`duration_s`/`clip_start_s`/`clip_end_s`/`source`/`anchor_source`/
  `in_recommended_band`를 노출한다. `clip_start_s`/`clip_end_s`는 film-pipeline-mcp
  `post_edit_concat`의 클립 트림 구간으로 그대로 넘긴다.
- 린트: `beat_window_format`, `beat_window_range`, `beat_window_bounds`,
  `beat_window_length`(choreo `timeline_compile` · Canvaslint 동일 이름).
- 생성 앵커(`start_frame` + `character_refs` I2V 고정)는 `i2v-anchor` 스킬.

## 단계 분리 (용어 강도)
- explore 단계: 어휘 느슨하게. 후보를 넓히는 구간이라 강고정 금지.
- execute 단계: 5축 전부 고정. 누락은 린트 오류.

## 한계 (충돌 반영)

- 이 명세는 캡션 수준 선언이다. 생성 모델이 이해·준수한다는 보장
  없음. 선언과 손실 기록까지가 천장이며 검출→재생성 결정은 사람 몫.
- 프리미티브 평면 열거로 choreo DSL의 인과·부착 전파를 대체하지
  않는다. 시간축 명세는 DSL 위 선언이다.
- 타임라인 JSON(자막·타이틀·박자 합성)은 합성용이다. three.js
  프리비즈(물리·동선 확정)와 역할이 다르며 섞지 않는다.
- 동적 링커(call/include/pick)는 pins·bindings 없이는 재현이 깨져
  이 어휘에 넣지 않는다(P1).
