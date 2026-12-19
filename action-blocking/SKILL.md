# action-blocking — 실사 액션 블로킹 어휘 (인물 고정·진영 분리·물리 인과)

실사(photorealistic live-action) 액션 프롬프트에서 인물이 임의로 이동·교차하거나,
아군과 적군이 뒤섞이거나, 근접·원거리 거리와 물리 인과가 사라지거나, 몸통에 불꽃이
튀는 스케일 붕괴가 나는 것을 막는 선언 어휘다. 엔진이 아니라 어휘다.
근거: 〈좀비 대량 학살전〉 4컷 실사 실패 포스트모템(`work/zombie_action/postmortem_lessons.md`,
2026-12-19). 린트·컴파일은 choreo `action_blocking` (`validate_blocking` /
`lint_action_text` / `compile_blocking`) · choreo `prompt_compile.timeline_compile` ·
Canvaslint `blocking_prompt_*` · film-pipeline-mcp `prepare_shot(blocking=...)` 몫이다.

## 1. 진영(faction) 분리 — 아군과 적군을 먼저 나눈다

- cast 항목마다 `faction: "ally" | "enemy"`를 선언한다(옵셔널, 기존 선언은 하위 호환).
  `ally` = 주연·아군, `enemy` = 좀비·적군.
- **faction이 선언되면 `ally → ally` 공격·사격·타격 타깃팅은 린트 오류**
  (`blocking_friendly_fire`). 주연이 다른 주연을 향해 facing 하거나(`facing: "inward"`
  또는 다른 ally id) 등 뒤로 쏘는 사선(`line: "behind_self"`)도 같은 오류다.
- 기존 결투 씬(`enemy` vs `enemy`, 또는 faction 미선언)은 깨지지 않는다. faction이
  선언된 cast에서만 검사한다.
- **진영 간 외형·실루엣 분리**: 아군과 적군이 한 씬에 있으면 두 진영 각각
  `silhouette`(의상·명도·자세)를 선언하고, 두 진영이 같은 실루엣 문자열이나 같은
  `colors`를 쓰면 `blocking_faction_contrast` 오류다. 실루엣 선언이 한쪽에 없으면
  경고다.
  - 아군: 밝은 셔츠·작업조끼·후드(연회색 정장 셔츠, 네이비 작업조끼, 차콜 후드티).
  - 적군: **어두운 회색·검정 누더기 실루엣** — 현대 평상복 좀비가 아군과 겹쳐
    분신술·복제로 보이는 것을 막는다.
- 컴파일은 `faction contrast (locked): allies — …; enemies — …; the two factions
  never share an outfit, colour or silhouette` 문장을 내보낸다.

## 2. 인물 위치·방향 고정 (인물 고정)

- 각 주연(ally)은 레인 `lane: left|center|right` 또는 좌표 `at: [x, z]`(m)와
  `facing`(시선·공격 방향)을 **고정 선언**한다. 하나라도 없으면 `blocking_figure_lock` 오류.
- `facing`은 `outward`(바깥쪽 적을 향함) · `left/right/front/back` · `angle:<deg>` ·
  적 id 중 하나다. 아군을 향하는 `inward`·다른 ally id는 `blocking_friendly_fire`.
- 적군(enemy)은 `zone: foreground_left|foreground_center|foreground_right|midground_left|
  midground_center|midground_right|background` 또는 `at: [x, z]`.
- 같은 레인에 두 주연이 서고 `at` 분리나 `lane_change` 이동 선언이 없으면
  `blocking_lane_collision` 오류다.

## 3. 도구가 넘겨주지 않은 임의 이동 차단

- `weaving past each other`, `dart behind`, `steps over`, `crosses behind`,
  `slides between`, `vaults over`, `passing each other` 같은 교차·돌발 이동은
  **`movements` 선언이 넘겨준 것만 허용**한다. 선언이 없으면 산문 린트
  `blocking_prompt_weave`(실행 단계 error) · 구조 린트 `blocking_move_unannounced` 오류다.
- movement 항목은 `{actor, kind, from?, to?, t_start, t_end, path}` — 경로와 시각이
  없으면 오류다. `lane_change`는 `from`/`to` 레인이 필요하다.
- 기본값은 **각자 레인 유지**다. 3인 교차가 꼭 필요하면 한 동작에 하나씩 이동 선언으로
  넘겨준다(도구가 허락하지 않은 이동은 모델이 즉흥으로 벌린다).

```yaml
movements:
  - {actor: sujin, kind: lane_change, from: right, to: center, t_start: 2.6, t_end: 4.0, path: "behind taeho"}
```

## 4. 3D 입체 사선 배치 (2D 앞뒤 평면 분할 금지)

- `front=아군, back=좀비` 식의 2D 앞뒤 평면 분할은 `blocking_layout_plane_split` 오류,
  산문 `front=… / back=…`, `front row … back row`는 `blocking_prompt_depth_plane` 경고다.
- 표준은 `layout: diagonal_3q` — **3/4 사선 깊이**다. 전경·중경 좌우 사방에서 적이
  실제로 덤벼들어 닿고, 후경에서 추가 적이 쏟아진다. layout 미선언·비사선 값은
  `blocking_layout_missing` 경고다.
- 컴파일 문장: "three-quarter diagonal staging — each survivor holds their own lane
  facing outward …; enemies press in from the foreground left and right and the
  midground left and right, and more pour in from the background; never a flat
  front-row/back-row split".

## 5. 근접 vs 원거리 교전 거리 분리 · 아군 오사 방지

- 크라브마가·칼·발차기·주먹 등 근접 동작은 **적과 팔 닿는 거리(0.5~1.0 m) 접촉이
  선언된 상태에서만** 허용한다. `actions`에서 `range: "melee"`(또는 근접 동사)면
  `contact: {part, distance_m}`이 필수이고 `distance_m`이 0.5~1.0m 밖이면
  `blocking_melee_range` 오류다. 산문은 접촉 거리 선언이 없으면
  `blocking_prompt_melee_range` 경고.
- 사격은 **확보된 사선 너머 적에게만**: `range: "ranged"`, `target`은 enemy여야 하고
  `line`(예: "over sujin's shoulder")을 선언한다. target이 없거나 아군이면
  `blocking_friendly_fire`. `line: behind_self` 같은 등 뒤 사선도 오류다.
- 대상이 cast에 없으면 `blocking_target_unknown` 오류다.

## 6. 사격 시 비무기 손(off-hand) 위치 고정 — 허공 잡기 금지

- 권총·총기 사격 구간에서는 반드시 **`two-handed pistol grip`** 또는
  **`off-hand tucked at chest` / `off-hand tucked at hip guard`**로 비무기 손의 위치를
  명시한다. 총기를 든 cast는 `off_hand`(또는 `grip`)를 미리 선언하고, 사격 action도
  `off_hand`를 넘긴다. 없으면 `blocking_offhand_unpinned` 오류 · 산문
  `blocking_prompt_offhand` 오류다.
- **잡기(`wrist twist`/`grapple`)와 사격을 접촉 대상 없이 한 문장에 섞지 않는다.**
  "twists a zombie's wrist krav maga style, elbows it and fires a point-blank shot"처럼
  한 동작으로 뭉치면 대상이 접촉하지 않았을 때 왼손을 허공에 내민 채 오른손 권총을
  자기 손 뒤에 대고 쏘는 자세가 나온다. 잡기는 **대상 id + 0.5~1.0m 접촉**이 있는
  별도 동작으로, 사격은 off-hand를 고정한 별도 문장으로 나눈다.
- `grabs at air/nothing` 같은 허공 잡기는 오류다.

## 7. 과장 트리거 단어 차단

- 실사 액션에서 스케일 붕괴·몸통 불꽃을 만드는 트리거 단어를 쓰지 않는다:
  `sparks`, `orange sparks`, `spinning brass casing`, `bright muzzle flash`,
  `muzzle flash floods the frame`, `rolling blast`, `colossal arc`.
- 대체 어휘: 권총은 **`compact 9mm pistol` + `brief crisp muzzle pop`**, 타격 이펙트는
  **`black liquid splash`**만 쓴다.
- 린트: 구조 `blocking_exaggeration_trigger`(warning) · 산문 `blocking_prompt_exaggeration`
  (warning). 컴파일은 트리거 단어를 `unsupported`에 `dropped`로 남기고 다시 쓰지 않는다.

## 8. 물리 인과 3박자 (원인 없는 넘어짐 금지)

- `shove flat`, `shove … back`, `hurled backward`, `flung backward`, `drops low`,
  `ragdoll`, `knocked flat`처럼 **결과만** 쓰지 않는다. 반드시
  **[접촉 부위 → 힘 전달 방향 → 붕괴/회피 자세]** 3박자를 연결한다.
  예: "boot **sole → chest**, force **backward** — collapses **flat on its back**".
- `actions`에서 넘어짐·밀림·낮춤 동사(또는 `effect: shove_flat|hurled_backward|drops_low`)
  에는 `causation: {contact_part, force_dir, collapse}`가 필요하다(`contact.part`가 있으면
  contact_part로 인정). 빠진 박자가 있으면 `blocking_physics_causation` 오류다.
- 산문은 문장마다 세 박자를 확인해 없으면 `blocking_prompt_physics_causation` 오류다.

## 선언 예시

```json
{
  "layout": "diagonal_3q",
  "cast": [
    {"id": "minsu", "faction": "ally", "lane": "left", "at": [-1.6, 0.2], "facing": "outward",
     "weapon": "pistol", "off_hand": "off-hand tucked at chest",
     "silhouette": "light-gray dress shirt, charcoal slacks"},
    {"id": "taeho", "faction": "ally", "lane": "center", "facing": "outward",
     "weapon": "greatsword", "silhouette": "faded navy work vest, beige pants"},
    {"id": "sujin", "faction": "ally", "lane": "right", "facing": "outward",
     "weapon": "twin_swords", "silhouette": "charcoal hoodie, white sneakers"},
    {"id": "zombie_fl", "faction": "enemy", "zone": "foreground_left",
     "silhouette": "dark gray ragged silhouette"},
    {"id": "zombie_mr", "faction": "enemy", "zone": "midground_right",
     "silhouette": "black tattered silhouette"}
  ],
  "actions": [
    {"actor": "taeho", "verb": "kick", "target": "zombie_fl", "range": "melee",
     "contact": {"part": "sole -> chest", "distance_m": 0.8},
     "causation": {"contact_part": "sole -> chest", "force_dir": "backward",
                   "collapse": "flat on back"}},
    {"actor": "minsu", "verb": "shoot", "target": "zombie_mr", "range": "ranged",
     "off_hand": "off-hand tucked at chest", "line": "over sujin's shoulder"}
  ],
  "movements": [
    {"actor": "sujin", "kind": "lane_change", "from": "right", "to": "center",
     "t_start": 2.6, "t_end": 4.0, "path": "behind taeho"}
  ]
}
```

타임라인 명세(`timeline-spec`)에는 `timeline.blocking` 또는 구간마다 두고,
`prepare_shot(timeline=..., blocking=...)`로 넘긴다. `compile_blocking`은 cast 잠금·
3D 사선·진영 대비·이동·action 문장과 고정 어휘 문장을 영어 프롬프트 조각으로 내보낸다.

## 린트 규칙 요약

| 규칙 (구조 선언 = choreo `validate_blocking`) | 심각도 | 검사 |
|---|---|---|
| `blocking_figure_lock` | error | cast 위치(lane/at, enemy는 zone/at) · facing 누락 |
| `blocking_lane_collision` | error | 같은 레인 두 주연 + 분리·이동 선언 없음 |
| `blocking_layout_missing` | warning | layout 미선언/비사선 (3/4 사선 권장) |
| `blocking_layout_plane_split` | error | 2D 앞뒤 평면 분할 layout |
| `blocking_move_unannounced` | error | movements에 없는 교차·돌발 이동, 경로·시각 누락 |
| `blocking_melee_range` | error | 근접 contact 거리 0.5~1.0m 밖/누락 |
| `blocking_target_unknown` | error | action 대상이 cast에 없음 |
| `blocking_friendly_fire` | error | ally→ally 타깃팅 · 아군을 향한 facing · 등 뒤 사선 · 대상 없는 사격 |
| `blocking_faction_contrast` | error/warning | 진영 실루엣·색 대비 없음(경고) / 겹침(오류) |
| `blocking_offhand_unpinned` | error | 총기 사격 off-hand 미고정 · 잡기+사격 혼합 · 허공 잡기 |
| `blocking_exaggeration_trigger` | warning | 과장 트리거 단어 |
| `blocking_physics_causation` | error | 3박자 [접촉 부위 → 힘 방향 → 붕괴/회피 자세] 누락 |

| 규칙 (프롬프트 산문 = choreo `lint_action_text`, Canvaslint) | 심각도 |
|---|---|
| `blocking_prompt_weave` | error (choreo) / error (Canvaslint) — movements 선언이 덮으면 통과 |
| `blocking_prompt_depth_plane` | warning |
| `blocking_prompt_melee_range` | warning |
| `blocking_prompt_friendly_fire` | warning |
| `blocking_prompt_exaggeration` | warning |
| `blocking_prompt_physics_causation` | error |
| `blocking_prompt_offhand` | error |

## 한계

- 선언·검사 층이다. 생성 모델이 레인·거리·진영을 지킬지는 보장하지 않는다.
- 판정은 패턴·필드 검사이며, 픽셀에서 인물 수·교차를 세지 않는다(그쪽은 Framecheck 몫).
- 0.5~1.0m 접촉 거리·3/4 사선·실루엣 대비 기준은 포스트모템에서 나온 가정값이다.
