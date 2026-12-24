# i2v-anchor — 시작 프레임 + 캐릭터 레퍼런스 I2V 고정 (Mandatory I2V Anchor)

하네스 고정 원칙 3 (2026-12-20): **텍스트 단독(T2V) 생성을 기본 비권장/차단**한다.
반드시 `stillgen` 시작 프레임 이미지(`start_frame`) + 캐릭터 레퍼런스
(`character_refs`)를 먼저 확보해 Flow `Frames`/`Ingredients`(I2V)로 고정한 뒤 생성한다.

근거: 레퍼런스 영상 4편 분석(2026-12-20). 49589는 실제 스턴트맨 합 맞추는 영상(PIP)을
모션 레퍼런스로 물리고 하단에 사전 샷 썸네일 5장을 박았고, 49592·49594도 캐릭터·구도
이미지를 먼저 박고 돌린 티가 났다. 반면 우리 좀비 4컷은 텍스트 프롬프트만으로 공간·
의상·무기를 매 컷 새로 그리게 해 S01·S02 의상 앵커 표류와 2D 앞/뒤 분리가 생겼다.

## 1. 선언 어휘

```yaml
start_frame: frames/s01_start.png      # stillgen 시작 프레임 (Flow Frames/Ingredients 첫 프레임)
character_refs: ["sheet-minsu.png", "sheet-taeho.png", "sheet-sujin.png"]
generation_mode: i2v                   # i2v | frames | ingredients (t2v는 차단)
beat_window: [1.5, 3.5]                # 함께 선언 — 유효 비트 트림 (post-edit-beat-trim)
clip_duration: 8                       # 선택: 클립 길이 상한
```

- **`start_frame`** — `stillgen`으로 렌더한 시작 프레임 이미지 경로/URL, 또는
  `{"ref": "...", "prompt": "..."}` 같은 JSON 객체(`ref`/`image`/`path`/`url`/`prompt`/
  `id`/`file` 중 비어 있지 않은 값 하나 이상). 빈 값·목록·형식 오류는 오류다.
- **`character_refs`** — 캐릭터 시트/아이덴티티 레퍼런스 1개 이상. JSON 목록(문자열 또는
  `{"ref": "..."}` 객체) 또는 쉼표 목록. 빈 목록·빈 항목·사용 가능한 참조 0개는 오류다.
  `characterskill`/`stillgen`의 `character_lock`(invariants·references·forbidden_changes)과
  같은 레퍼런스를 쓴다.
- **`generation_mode`** — `i2v` · `frames` · `ingredients` · `image_to_video` 등.
  `t2v` · `text_to_video` · `text_only` 같은 **텍스트 단독 모드는 오류**
  (`i2v_t2v_blocked`)다. 모르는 값은 경고.

## 2. 생성 절차 (기본 순서)

1. **시작 프레임 먼저**: `stillframe` DSL로 구도·의상·조명을 선언 → `stillgen` 컴파일 →
   `Canvaslint` 통과 → 이미지 1장 렌더. 그 결과가 `start_frame`이다.
2. **캐릭터 레퍼런스 확보**: 캐릭터 시트·의상 앵커를 `character_refs`로 고정한다.
   컷마다 새로 그리지 않는다 — 컷 간 의상·무기 표류를 막는 유일한 앵커다.
3. **Flow Frames/Ingredients에 물리기**: `start_frame`은 첫 프레임(Frames), `character_refs`는
   Ingredients(캐릭터 레퍼런스)로 넣고, 프롬프트는 움직임·카메라·시간 변화만 지시한다.
   공간·의상·무기·조명을 텍스트로 다시 설명하지 않는다.
4. **유효 비트 함께 선언**: `beat_window: [start_s, end_s]` (1.5~3.5초)를 같이 적는다
   (`post-edit-beat-trim`). 8초 생성물은 재료다.
5. **검수**: `Canvaslint` `i2v_*` · `beat_window_*` 규칙. 영상 파이프라인에서는
   `require_i2v=True`로 앵커 누락을 오류로 올린다.

### 시작 이미지 앵커·클립 카드 (「한 치」 Kling 4.5, 28.2s 실전 관찰)

- 허리띠·띠·옷자락·무기 그립은 시작 이미지에서 추적해 `start_frame_anchors_checked`로 잠근다 — 텍스트 프롬프트로 고칠 수 없다.
- 종료 문구 `"뻗은 채"`는 마지막 ~1초를 정지로 굳힌다 — 동작 도중에 끊는 문장으로 쓴다.
- 3초 클립 카드에는 스킬 문서 전체가 아니라 구체 규칙 1줄만 넣는다(2줄 초과 경고).
- `film-pipeline-mcp clip_gate_check`가 생성 전 0원으로 이 항목들을 린트한다.

## 3. 린트 규칙 (`Canvaslint`, `prepare_shot` 동일 이름)

| 규칙 | 기본 심각도 | 검사 |
|---|---|---|
| `i2v_t2v_blocked` | error | `generation_mode`가 T2V 단독(`t2v`, `text_to_video`, `text_only` 등) |
| `i2v_start_frame_empty` / `i2v_start_frame_format` | error | `start_frame`가 빈 값이거나 형식 오류 |
| `i2v_character_refs_empty` / `i2v_character_refs_format` | error | `character_refs`가 빈 목록·빈 항목·형식 오류 |
| `i2v_start_frame_missing` | warning (`require_i2v=True`면 error) | I2V 문맥에서 `start_frame` 누락 |
| `i2v_character_refs_missing` | warning (`require_i2v=True`면 error) | I2V 문맥에서 `character_refs` 누락 |
| `beat_window_missing` | warning | I2V 앵커가 있는데 `beat_window`가 없음 |
| `generation_mode_unknown` | warning | `generation_mode`가 알려진 값이 아님 |

- **문맥 발화**: `start_frame`·`character_refs`·`beat_window`·`generation_mode` 중 하나라도
  선언된 영상 클립 선언에서만 규칙이 발화한다. 라벨이 하나도 없는 기존 이미지 선언
  텍스트는 그대로 통과한다.
- `require_i2v=True`(CLI `--require-i2v`, `prepare_shot(require_i2v=True)`)면 앵커 누락이
  오류가 되어 `passed=false` / `stage_passed.i2v_anchor=false`다.

## 4. 도구 배선

| 레포 | 기능 |
|---|---|
| `directingskill i2v-anchor` | 이 어휘 |
| `Canvaslint` | `beat_window:` · `start_frame:` · `character_refs:` · `generation_mode:` 줄 검사, 결과 `i2v_anchor` 요약(`complete`, `in_scope`, `required`) |
| `film-pipeline-mcp` | `prepare_shot(..., start_frame=..., character_refs=..., beat_window=..., require_i2v=False)` — 검증·`flow.start_frame`/`flow.character_refs`/`flow.beat_window` 노출·`stage_passed.i2v_anchor` |

## 5. 멀티패널 레퍼런스 콜라주 첫 프레임 잠금 (Multi-Panel Collage Lock)

캐릭터·적·환경·무기를 한 장의 멀티패널 콜라주로 묶어 `start_frame`에 넣으면, 모델이
그리드 전체를 0프레임으로 보여주는 누출이 생긴다. 두 단계로 막는다.

### 방법 1 — 패널 1 풀프레임 잠금 (Panel-1 Full-Frame Lock)

- 원하는 오프닝 프레임을 **패널 1(좌상단)**에 둔다.
- **나머지 패널(2..N) 전부**를 캐릭터·적·환경·무기/소품의 **디자인 레퍼런스 전용**으로
  빠짐없이 번호 인덱싱한다(각 패널이 무엇인지 프롬프트에서 명시).
- 프롬프트에 그대로 명시한다: **"첫 프레임은 1번 패널만 풀프레임으로 채운다. 확대(zoom)하지 않는다."**

### 방법 2 — `0.00–0.04s` 희생 샷 폴백 (Sacrificial Shot Fallback)

콜라주가 그래도 0프레임에 새어 나오면:

- Shot 1(`0.00–0.04s`)은 **그리드만** 보여주는 샷으로 두고, Shot 2(`0.04s–...`)를 실제 오프닝 샷으로 둔다.
- 후편집에서 앞머리를 `post_edit_concat`(`start_s=0.04`)으로 잘라낸다 — 앞부분을 통째로
  버리면 1~2초를 잃는다.

증거: Kling 4.5 Preview 드래프트에서 보고됨(3/4 성공). Flow/Veo 재현성은 아직 미검증(`[가설]`).

## 한계

- 선언·검사 층이다. 모델이 시작 프레임과 캐릭터 레퍼런스를 실제로 얼마나 지킬지는
  보장하지 않는다. 생성 후 검수(Framecheck·사람 눈)가 상한을 잡는다.
- `start_frame` 파일 존재·해상도·팔레트 검사는 Canvaslint(선언 린트) 범위 밖이며,
  시작 프레임 자체의 품질은 Stillframe/stillgen·프레임 검수 몫이다.
