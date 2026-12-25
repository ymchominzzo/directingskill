# Shot Grammar

## #0 WORLD_LOCK · #0.5 ACTION_SPEED_FLOOR (최상위 불변 원칙)

[#73372] 캐릭터 전체씬에서의 "공간시간위치흐름과 캐릭터 외형및소품변화흐름까지"고정. [#73383] 대신 외형변화는 설계치(의도된상처등인지 아니면 트랜스폼인지 묻고정한뒤).

- 샷 스케일·앵글·구도 변경은 **같은 잠긴 월드를 어떻게 찍을지**의 선택일 뿐이다. 지속 개체 `N`의 `(x,y,z)`·시간 `t`·방향/축·나가는 동작 벡터·외형/소품 단조 변화 흐름을 컷마다 다시 그리지 않는다. 계획 없는 외형·소품 드리프트 금지 — 외형 변화는 `cumulative_damage`(의도된 상처·먼지·찢김·발도/혈흔) 또는 `intentional_transform`(변신·각성·복장 교체)으로 생성 전에 묻고 잠근다(`appearance_prop_flow`).
- 다중 컷 액션 시퀀스의 단독 T2V 금지 — 마스터 앵커 + I2V 체이닝(`entity_lock`·`anchor_frame`·`prev_end_frame`).
- 자연 생성 재생 배속 **1.0–1.35×**(기본 **1.25–1.30×**). 1.35× 초과는 전역 빨리감기 경고(`intentional_fast_forward: true`/`speed_ramp_effect: true` 명시 시만), 연속 컷 배속 차이 **≤ 0.25×**(속도 절벽 금지), 1.0× 이하는 `intentional_slowmo: true` 명시 비트만. 체감 속도는 코어 트림·컷 타이밍·히트스톱/셰이크·휩 전환·디제틱 트랜지언트로 — 비·천·배경까지 균일 `setpts` 로 빠르게 하지 않는다.

## 샷 스케일 = 심리적 거리
ELS(환경 지배, 고립) → LS(전신+맥락) → MLS/카우보이(허벅지) → MS(허리, 대화 기본) → MCU(가슴, TV 드라마) → CU(얼굴, 감정) → ECU(눈·손, 최대 긴장)
인서트: 소품 클로즈업. OTS: 어깨 너머. 투샷, POV.

규칙: 관절에서 자르지 마라(절단처럼 보임). 눈을 상단 1/3선에. 인접 샷 스케일 비율 1.3배 이상(Choreo composition lint).

## 앵글 = 권력
- 아이레벨: 중립·동등
- 로우: 지배·위협·영웅
- 하이: 취약·관찰당함
- 더치: 불안정. 한 번은 효과, 계속이면 신뢰 붕괴
- 버즈아이: 지리·추상 패턴
- 웜즈아이: 극단 로우

## 구도
3분할은 기본값이지 법칙 아님. 정중앙 대칭은 격식·대치·힘.
리드룸: 시선·이동 방향에 여백. 반대로 조이면 불안·갇힘.
전경/중경/배경 층으로 깊이. 프레임 인 프레임. 리딩 라인.
180도 축선: 두 인물 사이 선 한쪽 유지, 좌우 관계 고정. 횡단은 트래킹으로 넘거나 중립 샷으로 리셋, 의도적 위반은 혼란 연출일 때만. Choreo axis lint.
30도 규칙: 같은 피사체 연속 샷은 카메라 30도 이상 이동.

## 레퍼런스 정렬 규칙 (Ref 1·2 실측, 2026-12-24)

- **눈/칼날 반사 CU = 파워 레벨 계기판.** 같은 프레이밍·같은 착색(청록 림라이트·푸른 홍채, 칼날에 비친 눈동자)으로 반복해 "출력 상태"를 도장 찍듯 읽힌다. 힘이 오를 때만 발광을 켠다.
- **거대함 = 작은 인물 + 고정 와이드.** 스케일은 넓고 고정(또는 느린 이동)인 원경으로만 보여준다. 관객 대리 리액션 컷(반응자·제자·심판 한 컷)을 타격 사이에 끼워 속도를 끊는다.
- **실루엣 크기 반전 = 역전 서술.** 위협이 화면을 채우다가 작은 검은 실루엣으로 줄어드는(또는 그 반대) 컷으로 힘 관계 역전을 보여준다.
- **반응 앵커 위치.** 국면 전환 직후엔 반드시 얼굴 CU/눈 ECU. 효과는 감정의 앞에만 온다: 사건 → 얼굴.

## #0.1 CHARACTER_ID_LOCK · 앵글 다양성 하드 차단 (2026-12-25)

> `[#등장인물1,2,3,4의 개념이 없어서 흔들리네… 고정동작도 굉장히 우습고 카메라 앵글도 연출은 1도 없고]` → **차단게이트 무조건.** 전부 `clip_gate` 하드 `error`(fail-closed, 경고 아님).

- **컷마다 `angle` · `framing` · `shot_purpose` · `camera_intent` 4필드를 선언한다.** `shot_purpose`(왜 이 컷이 존재하는가)·`camera_intent`(카메라가 무엇을 왜 하는가) 중 하나라도 비면 **`missing_shot_purpose` 하드 차단**.
- **정면 반복 금지 — `repeated_front_bust_angle`**: `(angle, framing)`이 같은 연속 컷이 **정면(front/eye-level/front-facing) × bust·medium-closeup·closeup이면 2연속부터**, 어떤 타입이든 **동일 (angle, framing) 3연속이면** 하드 차단. 30도 규칙(같은 피사체 연속 샷은 카메라 30° 이상 이동)을 게이트로 강제한다. 앵글·샷 스케일을 바꾸거나 해당 컷에 자기 `shot_purpose`를 주어 리듬을 끊는다.
- **고정 토킹헤드 루프 금지 — `static_talking_head_loop`**: 말·노래하는 캐릭터 컷이 `motion_intent: static/none`으로 **2연속**이면 하드 차단. 카메라/몸 동작을 넣거나, 진짜 연출된 홀드면 **`intentional_hold: true` + `hold_reason`**을 명시.
- **캐스트 정본 고정 — `#0.1 CHARACTER_ID_LOCK`**: `cast-manifest/1`의 `cast_1`…`cast_N`(`anchor_path`·`hair_color_hint`·`eye_color_hint`·`outfit_lock`·`style_ref`)으로 등록하고 컷은 `cast_id`를 선언한다(`missing_cast_id`/`unregistered_cast_id` 하드 차단). `overlap:*` 시드 체인은 **`max_overlap_chain = 2`** — 3연속부터 `overlap_chain_too_deep`. 앵커 대조에서 팔레트·화풍·피부톤·커버리지·컷 내부 드리프트가 임계 미달이면 `identity_drift_blocked` / `style_drift_blocked`.
- **시각 프롬프트에 한글 가사·캐릭터 표시 이름 금지 — `raw_hangul_in_visual_prompt` / `character_name_label_risk`**: Never put raw Korean lyrics or character display names in visual generation prompts — Veo hallucinates floating gibberish text. 가사는 `hangul_visemes`의 영어 입모양 묘사만, 캐릭터는 `cast_id` + 외형 묘사만. (립싱크는 정박 균등분할 금지 — `syllable_timings` + 속도 태그, `uniform_viseme_timing` 하드 차단.)
- **짝 도구**: `film-pipeline-mcp` `clip_gate_check(..., options={'directing_gates': true})` / `clip_gate.check_sequence_directing_gates(cuts)` · `identity_gate_check` · CLI `python3 clip_gate.py sequence cut_plan.json` · `python3 identity_gate.py chain --cuts cut_plan.json`.

출처: infinitecreation.io/tutorial-shot-types, domer.io cinematography essentials, toneproduction.net 180-degree rule
