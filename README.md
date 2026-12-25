# directingskill

> ## #0 WORLD_LOCK (최상위 불변 원칙 — 모든 연출 규칙에 우선)
>
> **[#73372] 캐릭터 전체씬에서의 "공간시간위치흐름과 캐릭터 외형및소품변화흐름까지"고정.**
> **[#73383] 대신 외형변화는 설계치(의도된상처등인지 아니면 트랜스폼인지 묻고정한뒤).**
>
> 1. **공간 · 시간 · 위치 · 흐름 고정** — 지속 개체 `N`(hero, z1~zN, props/scars, blade)은 컷을 넘어
>    같은 3D 공간 `(x,y,z)` · 시간 `t` · 위치·방향/축 · 상처·환경 흉터, 그리고 **나가는 동작 벡터(outgoing motion vector)**를
>    전체 씬 내내 유지한다. 텔레포트·리셋·컷마다 새 월드 다시 그리기 금지.
> 2. **캐릭터 외형 및 소품 변화 흐름 고정** — 외형과 소품은 **단조 변화 흐름**으로만 이어진다
>    (입은 옷의 마모·찢김, 먼지·젖음, 상처·흉터, 칼집→발도→피 묻은 칼날, 셔터 찌그러짐→칼자국).
>    **계획되지 않은 외형·소품 드리프트는 금지.**
> 3. **설계된 외형 변화만 허용 — 생성 전에 묻고 고정** — 외형·소품 변화는 `제안 → 선택`으로 먼저 묻고 잠근다:
>    `cumulative_damage`(의도된 상처·먼지·찢어짐·젖음·발도/혈흔 등 단조 누적 변화) 또는
>    `intentional_transform`(의도된 변신·각성·복장 교체 등 설계된 트랜스폼). 선언되지 않은 변화는 전부 드리프트로 본다.
>    선택 필드 `appearance_prop_flow: {"mode": "cumulative_damage"|"intentional_transform", ...}`.
> 4. **연출·카메라만 바뀐다** — 컷별 변경은 **같은 잠긴 월드를 어떻게 찍을지**(카메라 위치·렌즈·앵글·컷 타이밍)뿐이다.
> 5. **단독 T2V 금지(다중 컷 액션 시퀀스 기본값)** — 마스터 개체/환경 앵커 프레임 + **I2V 체이닝**(직전 샷 끝 프레임 또는 잠긴 월드 앵커)을 요구한다.
>    선택 필드 `entity_lock` · `anchor_frame` · `prev_end_frame`.
> 6. **VFX_PHYSICAL_BINDING (효과 물리 결속 — No Wallpaper · No Stamp)** — 효과를 화면에 아무렇게나 쳐바르지 않는다.
>    [#73434] 그리고 효과말인데 피 아무렇게나 쳐바르는 경향있음 / [#73439] 소량의문제가아니라 물리적 공간을 그냥 벽지처럼 생각해서 벽이아니라 허공을 벽삼아붙어버림 / [#73444] 팔에도 번져나오는게아니라 도장처럼 쾅찍히고.
>    - **No Wallpaper (3D 표면 부착)** — 모든 혈흔·먼지·그을음·파편·불꽃 흔적은 실제 3D 매질(피부·칼날·셔터·바닥 등)의 표면 좌표에 고정. 카메라가 움직여도 그 물체와 함께 움직여야 하며, **허공·렌즈 전면 2D 벽지형 부착 금지**. 선택 필드 `vfx_surface_binding` · `surface_anchor`.
>    - **No Stamp (물리 전파)** — 빈 표면에 도장처럼 쾅 찍히는 즉발 생성 금지. 반드시 **접촉점·파손점 → 궤적/비산 → 번짐/젖음/흡수** 순서로 연속 생성(팔에도 번져 나오지 도장처럼 찍히지 않는다).
>    - **Causal Placement (인과 위치·분위기어 금지)** — 원인 타격 없는 `bloody` / `gore` / `blood-soaked` / `splattered` 분위기어 단독 사용 금지. 쓸 때는 **원인 → 부착 표면(surface) → 전파 방식**을 함께 명시하고, 다음 컷에서는 `cumulative_damage` 설계치 안에서 같은 표면·위치만 유지.
>    - **강체 인과 (rigid-prop causality)** — 금속 셔터·콘크리트 벽·유리·문 같은 강체 소품은 천처럼 출렁이거나 접촉 전에 반응하지 않는다. **접촉 이벤트 → 국소 함몰·칼자국·균열**(영구 잔류)만 허용, 접촉 전 리플·판 전체 휘어짐 금지. `clip_gate_check`의 `prop_deform_without_contact` 경고가 짝.
>    - **긍정 전용 재질 제약 (positive-only)** — 원치 않는 AI 임팩트 버스트·스플래시를 막으려 금지 효과를 부정문으로 이름 붙이지 않는다(`"no burst"`, `"no shockwave"`, `"no anime splash"` → 오히려 트리거). 실제 물리적 후과만 긍정문으로: `"bare practical camera footage; faint dust and rain spray only"`. `clip_gate_check`의 `negative_vfx_trigger`가 짝.
>
> ## #0.5 ACTION_SPEED_NATURAL (자연 동작 배속 — 2026-12-25 개정)
>
> - **자연 생성 재생 속도는 `1.0–1.35×`(기본 `1.25–1.30×`)**. `1.35×` 초과는 비·옷자락·배경·주인공부터 좀비까지 함께 빨라지는 **전역 빨리감기(global fast-forward)** 로 읽힌다 — 명시적 `intentional_fast_forward: true` 또는 `speed_ramp_effect: true` 표기 비트만.
> - **인접 컷 속도 연속성**: 연속 컷 배속 차이는 **`≤ 0.25×`**(명시적 램프/완화 또는 의도적 대비 표기 제외) — `1.5× → 2.43×` 같은 속도 절벽 금지.
> - **체감 속도 ≠ 전역 빨리감기**: 타격감·속도감은 균일 `setpts` 로 전원을 함께 빠르게 하는 게 아니라 **코어 트림(앞뒤 죽은 구간 제거) · 컷 타이밍 · 임팩트 히트스톱/셰이크 · 휩 전환 · 디제틱 사운드 트랜지언트**로 만든다.
> - `1.0×` 이하는 **명시적 의도 슬로 모션 비트**(`intentional_slowmo: true`)뿐이다.
>
> ## #0.1 CHARACTER_ID_LOCK (신원·연출 하드 차단 — 2026-12-25)
>
> - **캐스트 정본 매니페스트 `cast-manifest/1`** — `cast_1`…`cast_N`(`anchor_path`·`hair_color_hint`·`eye_color_hint`·`outfit_lock`·`style_ref`·선택 `anchor_signature`). 모든 캐릭터 컷은 등록된 `cast_id`를 선언한다(`missing_cast_id`/`unregistered_cast_id` 하드 차단). 캐릭터는 산문이 아니라 **cast_id로** 고정한다.
> - **오버랩 체인 `max_overlap_chain = 2`** — `overlap:*` 시드는 **최대 2연속**까지만. 다음 컷은 반드시 정본 앵커(`still:`/`anchor:`/`cast_id`)로 리셋한다. 3연속부터 `overlap_chain_too_deep` 하드 차단 — 시드 드리프트가 눈덩이처럼 쌓이는 것을 막는다.
> - **앵커 대조 하드 차단** — 컷(이미지/클립 `in_s`·mid·tail)을 캐스트 앵커와 비교해 팔레트·화풍(엣지/라인)·피부톤·피부 커버리지·컷 내부 start↔tail 드리프트가 임계 미달이면 `identity_drift_blocked` / `style_drift_blocked`. 화풍·얼굴이 컷마다 흔들리면 통과하지 못한다.
> - **샷 앵글 다양성 하드 차단** — 컷마다 `angle`·`framing`·`shot_purpose`·`camera_intent`를 선언한다. 정면 bust/MCU/CU 2연속(`repeated_front_bust_angle`), 동일 (angle, framing) 3연속, static 말하는 컷 2연속(`static_talking_head_loop`)은 하드 차단(자세한 규칙: `shot-grammar/SKILL.md`).
> - **VFX 3필드 시나리오 계약 하드 차단** — VFX 토큰이 있으면 `vfx_purpose`(서사 목적)+`vfx_source`(물리 발생원)+`vfx_target`(영향 대상/공간) 필수. 수학·가중치가 아니라 시나리오 계약이다(`effects-timing/SKILL.md`).
> - **시각 프롬프트 언어 규칙** — Never put raw Korean lyrics or character display names in visual generation prompts — Veo hallucinates floating gibberish text. 가사는 `hangul_visemes`의 **영어 입모양 묘사만**(비정박 `syllable_timings` + 속도 태그), 캐릭터는 `cast_id` + 외형 묘사만.

연출·효과 어휘와 선언 강제 스킬 팩. 엔진이 아니라 어휘다.
밤티 제거가 아니라 의도 추가용. 시나리오(scenarioskill)의 감정선을 받아
샷·카메라·전환으로 번역하고, 동작 판정은 Choreo가 한다.

## 구조
- shot-grammar: 샷 스케일, 앵글, 구도 — **#0.1 CHARACTER_ID_LOCK 앵글 다양성 하드 차단**(정면 bust/CU 반복·동일 앵글 3연속 금지)
- camera-move: 카메라 무브
- transitions: 컷·매치컷·J/L컷
- story-beats: 스토리 비트별 연출 패턴
- effects-timing: 속도 램핑, 임팩트 프레임, 블러, VFX 렌더 프로파일·물리 축·충격 접지 변형 — **VFX 3필드 시나리오 계약**(purpose+source+target) 하드 차단
- directing-intent: 컷 목적·강조·리듬 선언 강제
- composition: 구도 어휘와 축선 운용
- storyboard-ledger: 콘티 템플릿과 연속성 장부
- post-timing: 프레임 솎기·임팩트 프레임·공통 그레이드 절차
- timeline-spec: 시간축 명세 어휘 (5축·키프레임·스피드 램프·전환 열거형·개체별 시간율 entity_time)
- action-blocking: 실사 액션 블로킹 — 진영(ally/enemy) 분리·인물 위치/방향 고정·임의 이동 차단·3D 사선 배치·근접/원거리 거리·사격 off-hand 고정·과장 트리거 차단·물리 인과 3박자 (2026-12-19)
- post-edit-beat-trim: 하네스 원칙 1 — Flow 8초 클립을 통짜로 잇지 않고 1.5~3.5초 유효 비트(`beat_window: [start_s, end_s]`)만 트림·배속·임팩트 프레임 후편집 (2026-12-20)
- i2v-anchor: 하네스 원칙 3 — 텍스트 단독(T2V) 차단, `stillgen` 시작 프레임(`start_frame`) + 캐릭터 레퍼런스(`character_refs`)를 Flow Frames/Ingredients(I2V)로 고정 (2026-12-20)
- live-action-cinema: 실사 영화 룩 전용 opt-in 프리셋 — 24fps+180° 셔터·모션 블러·렌즈 브리딩, 초점 거리+카메라 위치·공간 관계(24/35/50/85/100mm+), 대기 원근·의상 무게·머리카락 관성·무게중심·카메라 질량. 2.5D 일러스트/애니메이션 혼용 금지 (`stillgen live_action` 자매 프리셋: 렌즈·광학결함·질감·색상표) (2026-12-21)
- 레퍼런스 정렬 규칙 (Ref 1·2 실측, 2026-12-24): effects-timing·post-timing·shot-grammar·transitions에 배분 — VFX는 상태 전환 비트의 계측기(중반 격투는 현장 물리), 팔레트 전환 1–2회·흑백 잉크 2–7f 하드 리턴, 눈/칼날 CU 파워 계기판·고정 와이드·실루엣 크기 반전, 소리 진공(전 0.4–1.3s·후 0.25s)·근접 고역(~4.7kHz) 위협, 0.5s 리듬 격자·임팩트 길이 감쇠(0.29s→0.083s), 엔딩 훅만 감쇠 없이 컷
- VFX 렌더 프로파일·물리 축·충격 접지 변형 (2026-12-25, effects-timing): `render_style_profile` 4모드(`cel`·`realistic_volumetric`·`ink_wash`·`additive_glow` — 셀 규칙을 전역 기본값으로 하드코딩 금지), 물리 우선 축 `spread_dir`(확산 방향)·`dissipation`(발산)·`absorption`(흡수) + 기본 VFX 레이어에서 만화 텍스트 스탬프 제거, 재질별 `deformation_scale`·`impact_overlap_deformation`(1~3프레임: 국소 압축 → 부피 보존 팽창 → 전파·영구 잔류, 과장 상한 `realistic`/`stylized`/`cel`) — choreo `deformation_guide.py` 짝

## 연결점
- scenarioskill: 비트·감정선이 상류 입력. 비트마다 purpose/emphasis/rhythm 선언.
- affectskill: 감정 강도가 샷 스케일·카메라 거리 결정 입력.
- Choreo: 렌즈 프리셋=화각, axis lint=180도 축선, timing=프레임 솎기,
  composition lint=스케일 비율·좌우 반전, palette lint=색 편차 검출,
  action_blocking=`validate_blocking`(레인·facing·faction·contact 0.5~1.0m·
  causation 3박자·off-hand)·`lint_action_text`(프롬프트 산문 스캔)·
  `compile_blocking`, `timeline_compile` 구간 산문 린트.
- Canvaslint: `blocking_prompt_*` 산문 린트(선택 `blocking:` 선언이 movements·
  off-hand를 넘겨주면 통과). `beat_window:` 줄과 `start_frame:`·`character_refs:`·
  `generation_mode:` I2V 앵커 줄 검사(`beat_window_*`, `i2v_*`; 라벨이 없으면 기존
  이미지 선언은 그대로 통과, `require_i2v=True`면 앵커 누락이 오류).
- film-pipeline-mcp: `prepare_shot(start_frame=..., character_refs=..., beat_window=...,
  require_i2v=False)` 검증·`stage_passed.i2v_anchor`, `post_edit_concat(clips,
  output, execute=)`(= `trim_beat_clips`) 후편집 트림·배속·연결 ffmpeg 도구, `clip_gate_check`
  생성 전 클립 카드 린트(종료 정지 문구·규칙 밀도·피격 반동·시작 이미지 앵커·이음매·립싱크 검수)
  + **지시 하드 게이트**(`options={'directing_gates': true}` / `check_sequence_directing_gates`: `missing_shot_purpose`·`repeated_front_bust_angle`·`static_talking_head_loop`·`vfx_purpose_gate`·`raw_hangul_in_visual_prompt`·`character_name_label_risk`·`uniform_viseme_timing`) + **`identity_gate_check`**(#0.1 CHARACTER_ID_LOCK: 오버랩 체인 max 2·cast-manifest 등록·앵커 대조 `identity_drift_blocked`/`style_drift_blocked`).
- stillgen `live_action`(실사 영화 질감 프리셋, opt-in): 장비 결상 효과·광학 결함·피부 질감·에셋 4역할(얼굴/전신/장면/색상표)·독립 팔레트 4색. `live-action-cinema`의 셔터·모션·초점 거리·물리 블록과 같은 경계(`opt_in=True`, `project_style: live_action`)를 쓴다.
- 판정 결과는 공통 `verdict/1` 스키마:
  `{schema, tool, passed, lint:[{rule, ok, severity, detail, line?}], errors, warnings}`.
  severity는 SARIF 2.1.0 `error|warning|note|none`만 (`warn` 금지).

정직한 상한: 생성 모델이 지시를 따르는 확률은 보장 못 한다.
검출→재생성 루프가 상한. 연출 의도 창작은 사람 몫이다.
「한 치」(Kling 4.5, 28.2s) 실전 관찰(히트스톱 ~0.4s·임팩트 7+프레임·결과 선행 7프레임 컷)은 단일 작품 사례이며 보편 검증이 아니다.

## 추적·컴파일·검수 경계 (2026-12-18 보강)

- 샷마다 `trace_id`의 `shot:<slug>`를 부여해 비트와 연결한다. 검출 후 재생성은 자동 루프가 아니라 사람/에이전트 결정이며, framecheck 프록시가 못 재는 구간은 사람 눈 검수다.
- 공통: `trace/1` ID(`beat:>shot:>dsl:>frame:>check:`)로 단계 연결, `line`은 힌트일 뿐이다. 재현 메타데이터에는 모델·시드와 함께 스킬 팩 커밋 해시(`skill_packs: repo@<40자리 hex>`)를 기록하고 canvaslint가 검사한다.
- 선언→프롬프트 번역은 choreo `prompt_compile` 층이 맡고, 번역 손실은 `unsupported`로 기록한다. 생성 후 검수는 framecheck 프록시(팔레트·OCR·해상도·색상 마스크 접촉/관통/대형 점유)까지이며, 못 재는 구간은 `human_review`로 표시해 사람 눈이 메운다. 검출→재생성은 자동 루프가 아니라 결정 단계다.

## License

PolyForm Noncommercial License 1.0.0. Noncommercial use only.
Commercial use is permitted only with a K-Prompt purchase receipt and prior written permission from the copyright holder.
상업 이용은 k-prompt 구매 영수증이 있고 저작권자 서면 허가를 받은 경우에만 가능하다. See [LICENSE](LICENSE).
