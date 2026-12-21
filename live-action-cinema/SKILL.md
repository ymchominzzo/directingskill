# live-action-cinema — 실사 영화 룩 전용 연출 프리셋 (Live-Action Cinema, opt-in)

**실사(live-action) 프로젝트 전용, opt-in 프리셋이다.** 〈그래도 안녕〉·《경계》 같은
2.5D 일러스트/애니메이션 프로젝트에 섞지 않는다 — 모션 블러·필름 그레인·모공·
과노출은 깔끔한 선과 그림체를 지저분하게 만든다.

역할 분담: 이 스킬은 **24fps+180° 셔터·모션 블러·렌즈 브리딩·초점 거리 공간 관계·
물리 무게감**을 맡고, **렌즈·광학 결함·피부 질감·독립 색상표**는 `stillgen`
`live_action` 프리셋이 맡는다. 두 레포가 같은 원문 프리셋 블록을 소유한다.

## 0. 적용 경계 (opt-in 선언)

```yaml
preset: live-action-cinema      # opt-in 실사 전용
project_style: live_action      # 2.5d_illustration | anime | animation | illustration 에서는 금지
opt_in: true
```

- `project_style`이 `live_action`이 아니거나 `opt_in`이 없으면 이 프리셋을 쓰지
  않는다. `stillgen live_action`의 `validate_live_action`이 같은 경계를
  `live_action_scope`·`live_action_opt_in` 오류로 검사한다.
- 실사 컷(지하철 1v1, 좀비 4컷 등)에서만 켠다. 2.5D 프로젝트에서 실사 질감이
  필요한 부분은 `stillgen` 스타일 프로필(`fill`)·`apply_style`처럼 **명시적
  프로필**로 다루고, 이 프리셋을 기본값처럼 끼워 넣지 않는다.

## 1. 24fps + 180° 셔터 각도 & 광학 운동

- 기본값은 **24fps + 180° 셔터 각도**(노출 1/48초). 움직임 방향을 따라 자연스러운
  모션 블러가 생기고, 정지 컷처럼 날카로운 디지털 에지가 남지 않는다.
- 셔터 각도 참고(가정값):

  | 셔터 각도 | 노출 | 화면 |
  |---|---|---|
  | 90° | 짧음 | 타격·빠른 동작의 순간을 또렷하게 동결 |
  | 180° | 1/48s @24fps | 영화 표준, 자연스러운 모션 블러 |
  | 270~360° | 길음 | 꿈결 같은 스미어·잔상 |

- **미세한 렌즈 브리딩**: 포커스 풀·랙 포커스 때 초점면과 화각이 아주 약간
  숨 쉬듯 변한다. 과장된 줌·화각 널뛰기는 금지.
- **물리 법칙에 부합하는 빛의 반사와 감쇠**: 광원에서 멀어질수록 밝기가 떨어지고,
  광택면의 하이라이트는 각도에 따라 흐르며, 그림자는 반사광으로 완전히 죽지 않고
  부드럽게 롤오프한다. 발광하는 것처럼 보이는 평평한 표면 금지.

프롬프트 예: "24fps, 180° shutter angle — natural motion blur trailing every movement;
subtle lens breathing during the focus pull; light falls off with distance and reflects
off wet asphalt only at grazing angles."

## 2. 초점 거리(Focal Length) + 카메라 위치·공간 관계

**숫자만 던지지 않는다.** 초점 거리 옆에 "카메라가 어디에 서서, 화면이 어떤 공간
관계를 보여 주는지"를 반드시 한 문장으로 붙인다.

| 초점 거리 | 카메라 위치·공간 관계 | 화면 관계 |
|---|---|---|
| 24mm | 피사체 코앞까지 바짝 붙어 광각으로 벽·바닥·배경이 멀리 뻗어 나감 | 가까운 것은 크게, 먼 것은 작게 — 원근 강화·공간 확장 |
| 35mm | 인물에서 1~2걸음 거리, 인물과 주변 환경을 함께 담음 | 일상적 서사 — 맥락과 인물을 함께 |
| 50mm | 눈높이에서 자연스러운 거리, 인물 미디엄 샷 | 자연스러운 균형, 왜곡 최소 |
| 85mm | 피사체에서 물러서서 얼굴·상반신을 프레임에 채움, 배경은 부드럽게 날아감 | 감정 부각·배경 분리 |
| 100mm+ | 카메라가 멀리 떨어져 망원으로 당김, 배경이 인물 뒤에 커다랗게 붙음 | 공간 압축감 강화 |

예: "35mm lens, camera at shoulder height about 1.5 m in front of her, slightly left of
the axis; she fills the left third while the alley recedes to the right background."

- `stillgen live_action` 프리셋 블록의 `50mm 초점 거리, T2.8 조리개`는 위 표의 50mm
  행과 대응한다.
- 화각·무브 선택은 `camera-move`, 축선·여백·스케일 리듬은 `composition`,
  `shot-grammar`와 함께 본다.

## 3. 현실 물리 법칙

- **대기 원근**: 멀리 있는 건물일수록 거리에 따라 대비와 채도가 낮아지고, 공기
  원근으로 밝고 차갑게 물러난다. 배경을 전경과 같은 대비·채도로 그리지 않는다.
- **의상 무게감**: 천의 두께와 주름, 중력 방향이 보여야 한다. 무거운 코트는 종이처럼
  펄럭이지 않고, 걸을 때 옷자락이 한 박자 늦게 따라온다.
- **머리카락 관성**: 고개를 돌리면 머리카락이 반 박자 늦게 따라오고, 멈추면 다시
  가라앉는다. 얼굴과 한 덩어리로 같이 회전하지 않는다.
- **보행 시 무게중심 이동**: 체중이 지지 다리 위로 실리고 골반이 좌우로 움직이며
  뒤꿈치→앞꿈치로 딛는다. 미끄러지듯 부유하는 보행 금지.
- **카메라 질량 유지**: 카메라도 질량을 가진 몸이다. 무브의 시작·정지에 약간의
  관성 이징이 있고, 핸드헬드라면 호흡·어깨 흔들림이 실린다. 벽·문을 통과하거나
  공중에 뜬 유령처럼 공간을 부유하지 않는다.

프롬프트 예: "distant buildings lose contrast and saturation with distance; the coat
hangs with real weight and its hem trails a beat behind his stride; his centre of mass
shifts over each supporting leg; the camera itself has mass — it eases in and out of the
move and never floats weightlessly through space."

## 4. 재사용 가능한 실사 영화 룩 프리셋 블록

원문 프리셋 블록(정지 질감 부분은 `stillgen live_action`, 셔터·모션·공간 관계·물리
무게감은 이 스킬이 나눠 쓴다):

> ARRI Alexa Mini LF에 Cooke Panchro/i Classic 영화 렌즈를 조합해 촬영한 것을
> 모사한다. 50mm 초점 거리, T2.8 조리개, 1/8 Black Pro-Mist 블랙 소프트 필터,
> 24fps, 180° 셔터 각도, Kodak Vision3 필름 색감. 부드러운 하이라이트 롤오프,
> 자연스러운 하이라이트 확산, 섬세하고 유기적인 필름 그레인, 실제 대기 원근,
> 절제된 디지털 선명도, 자연스러운 피부 질감, 물리 법칙에 부합하는 빛의 반사와
> 모션 블러, 실제 촬영 시스템의 미세한 광학 결함을 보존한다.

이 스킬 쪽 추가 블록(연출·운동):

> 24fps + 180° shutter angle — natural motion blur, subtle lens breathing on focus
> pulls, light reflection and falloff obeying physical law; atmospheric perspective on
> distant buildings; fabrics with weight, hair with inertia, walking with centre-of-mass
> shift; the camera has mass and never floats like a weightless ghost.

## 5. 연결과 린트

| 레포 | 기능 |
|---|---|
| `directingskill live-action-cinema` | 이 어휘 (셔터·모션·초점 거리·물리) |
| `stillgen live_action` | `compile_live_action_preset(opt_in=True)` — 장비 결상 효과·광학 결함·피부·색상표 블록, `validate_live_action` — `live_action_preset`·`live_action_opt_in`·`live_action_scope`·`live_action_asset_roles`·`live_action_palette_slots`·`live_action_palette_hex`·`live_action_equipment_known` |
| `directingskill action-blocking` | 실사 액션의 진영 분리·동선·물리 인과 3박자 — 실사 액션 컷에 함께 적용 |
| `timeline-spec` / `effects-timing` / `post-timing` | `speed_ramp`·`entity_time`·임팩트 프레임·후편집 트림과 층 분리 |
| `i2v-anchor` | 시작 프레임(`stillgen`) + 캐릭터 레퍼런스 고정 |

- 이 스킬은 어휘·선언 층이다. 전용 자동 린트는 아직 없고, `stillgen live_action`
  선언 검증과 프롬프트 산문 검수가 상한이다.

## 한계

- 생성 모델이 셔터·초점 거리·무게감을 지킬지는 보장하지 않는다. 선언을 프롬프트
  문구로 옮기는 것까지다.
- 셔터 각도·초점 거리 표·밝기 감쇠는 원문 방법론과 촬영 교과서 기준의 **가정값**이며
  우리 생성 결과로 보정된 값이 아니다.
- 초점 거리 숫자만으로 화면의 공간 관계가 결정되지 않는다 — 카메라 위치·피사체
  거리·배경 거리 문장이 함께 있어야 이 프리셋이 의미가 있다.
