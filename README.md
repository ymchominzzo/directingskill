# directingskill

연출·효과 어휘와 선언 강제 스킬 팩. 엔진이 아니라 어휘다.
밤티 제거가 아니라 의도 추가용. 시나리오(scenarioskill)의 감정선을 받아
샷·카메라·전환으로 번역하고, 동작 판정은 Choreo가 한다.

## 구조
- shot-grammar: 샷 스케일, 앵글, 구도
- camera-move: 카메라 무브
- transitions: 컷·매치컷·J/L컷
- story-beats: 스토리 비트별 연출 패턴
- effects-timing: 속도 램핑, 임팩트 프레임, 블러
- directing-intent: 컷 목적·강조·리듬 선언 강제
- composition: 구도 어휘와 축선 운용
- storyboard-ledger: 콘티 템플릿과 연속성 장부
- post-timing: 프레임 솎기·임팩트 프레임·공통 그레이드 절차

## 연결점
- scenarioskill: 비트·감정선이 상류 입력. 비트마다 purpose/emphasis/rhythm 선언.
- affectskill: 감정 강도가 샷 스케일·카메라 거리 결정 입력.
- Choreo: 렌즈 프리셋=화각, axis lint=180도 축선, timing=프레임 솎기,
  composition lint=스케일 비율·좌우 반전, palette lint=색 편차 검출.
- 판정 결과는 공통 `verdict/1` 스키마:
  `{schema, tool, passed, lint:[{rule, ok, severity, detail, line?}], errors, warnings}`.
  severity는 SARIF 2.1.0 `error|warning|note|none`만 (`warn` 금지).

정직한 상한: 생성 모델이 지시를 따르는 확률은 보장 못 한다.
검출→재생성 루프가 상한. 연출 의도 창작은 사람 몫이다.

## License

PolyForm Noncommercial License 1.0.0. Noncommercial use only.
Commercial use is permitted only with a K-Prompt purchase receipt and prior written permission from the copyright holder.
상업 이용은 k-prompt 구매 영수증이 있고 저작권자 서면 허가를 받은 경우에만 가능하다. See [LICENSE](LICENSE).
