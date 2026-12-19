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
- 전환 열거형: hard_cut | match_cut | action_cut | j_cut | l_cut |
  dissolve | whip_pan | neutral_insert. 축선 횡단은 neutral_insert
  또는 axis_cross 선언 없이는 금지.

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
