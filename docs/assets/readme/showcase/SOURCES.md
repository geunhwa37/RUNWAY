# 화면 출처

- 메인: `RunWay-presentation.pptx` 1쪽의 원본 배경·워드마크·배치를 사용했습니다. 텍스트는 동일 문구로 옮겼습니다.
- 서비스 소개 사이트 원본: `frontend/landing/index.html`. 검정·민트 트랙 로고, 소개 흐름, 팀 포지션을 확인했습니다. 배포 주소는 현재 DNS 접속이 되지 않았습니다.
- 주요 기능: 기존 실제 앱·PPT 화면의 비율을 보존해 흰 배경에 배치했습니다. 추가 카피·장식·새 기기 프레임은 제거했습니다.
- 워치: PPT 원본 이미지 자체의 베젤을 사용하며 별도 베젤을 덧씌우지 않습니다. 폰 세로 470에 워치 지름 240으로 배치했습니다.
- `pace-comparison.png`: PPT의 `ppt/media/image25.png` 원본 추출.

## v141 디자인 참고 · dev 대조

- 디자인: 사용자 제공 `RUNWAY_발표_v141.pptx`의 청회색 바탕·검정·민트 포인트를 화면 주변에만 작게 적용했습니다. 별도 카피·기기 렌더·인포그래픽은 넣지 않았습니다.
- 실제 앱 촬영으로 확인된 자료: 목표 설정·준비도·러닝 시작·러닝 분석은 기존 저장소 캡처를 사용합니다. 새 실행 캡처로 표기하지 않습니다.
- 코스·그룹·워치 자료는 저장소 발표자료의 화면이며 `RecommendedCoursesScreen`, `GroupRunProgressScreen`, `PaceCoachingPage`, `RunwayTheme` 등 dev 구현과 대응 기능을 대조했습니다. 전체 화면의 픽셀 일치나 최신 기기 실행 검증을 뜻하지 않습니다.
- 앱 화면은 원본 비율을 보존하고 바깥쪽 옅은 배경·얇은 민트 선·약한 그림자만 추가했습니다.
- 워치는 원본 화면의 베젤만 사용합니다. 실행 화면·측정값을 새로 생성하지 않았습니다.

## 화면·핵심 기술 보강

- `route-process.svg`: 추천 개수 대신 도로망 정제·후보 생성·조건 평가·중복 제거를 설명하는 SVG.
- `group-pace-process.svg`: 개인별 예상 심박과 공통 후보를 비교하는 현재 AI10 정책의 설명도. 특정 실행 수치·성능을 생성하지 않음.
- 심박 예측·보폭 보정 그림은 기존 최종 발표자료에서 발췌한 원본 이미지 사용.
- 기존 Route가 고도를 반환하는 듯한 설명은 제거. 코스 경사는 백엔드에서 계산하는 서비스 계약을 따름.

## GitLab 화면 기준 확인

- 주요 기능의 목표 설정·러닝 지도는 GitLab 원본 `goal-setting.gif`·`map-3d.gif`를 직접 표시해 애니메이션을 유지합니다.

- 화면 원본 9개는 GitLab dev `00d6daaebc4be96e698227355d8d33c1a5544681`의 `docs/assets/readme/`와 바이트가 일치함을 확인했습니다.
- `docs/design/watch-handoff/screens/`는 해당 README에 숫자가 목업이고 계약 대조가 안 된 디자인 핸드오프라고 명시돼 있어, 실제 실행 캡처로 추가하지 않습니다.
- 신규 실제 기기 캡처를 생성한 것은 아닙니다. 워치의 최신 구현은 `wear/app/src/main/java/com/runway/watch/ui/`를 기준으로 확인합니다.

## 기능별 폰 목업 구성

- 주요 기능은 출발 전·달리는 중·그룹런·러닝 후 네 묶음으로 선별했습니다. PPT의 민트 포인트와 기능 소개 흐름을 참고했습니다.
- `prepare.gif`: GitLab 원본 `goal-setting.gif` + 발표자료 `pace-plan.png`.
- `coaching-live.gif`: GitLab 원본 `map-3d.gif` + 발표자료 `watch-coaching.png`. 워치의 원래 베젤을 그대로 사용합니다.
- `together.svg`: GitLab에 보관된 발표자료 원본 `group-run.png`.
- `records-live.gif`: 실제 앱 캡처 `run-analysis.png` + 최종 발표자료 29쪽의 `ppt/media/image53.gif`(경로 재생·기록 공유).
- 화면 내용은 새로 그리지 않고 원본을 비율 유지해 폰 프레임 안에 배치했습니다. 애니메이션은 원본에서 8초 분량을 반복 재생합니다.
