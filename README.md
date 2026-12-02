<div align="center">

<img src="docs/assets/readme/showcase/hero.svg" alt="RUNWAY · 모든 러너를 위한 나만의 페이스메이커" width="900" />

# RUNWAY

**개인 맞춤 코스 추천과 실시간 페이스 코칭을 제공하는 모바일·워치 러닝 서비스**

**2026.10.06 – 2026.11.18** &nbsp; | &nbsp; **팀 런닝맨**

[서비스 소개 사이트](https://k15e105.p.ssafy.io/) · [소개 영상](#서비스-소개-영상) · [발표자료](docs/assets/readme/RunWay-presentation.pptx) · [프로젝트 노션](https://app.notion.com/p/SSAFY-3f166eca321580ab8c14c8af648be759)

</div>

---

## 목차

[프로젝트 소개](#프로젝트-소개) · [팀 구성](#팀-구성) · [기술 스택](#기술-스택) · [시스템 아키텍처](#시스템-아키텍처) · [주요 기능](#주요-기능) · [핵심 기술](#핵심-기술) · [프로젝트 산출물](#프로젝트-산출물)

## 프로젝트 소개

**RUNWAY는 코스와 러너의 몸 상태를 함께 고려해, 출발 전 페이스 계획부터 러닝 중 코칭·운동 후 분석까지 연결합니다.**

목표 거리와 선호 환경에 맞는 코스를 고르고, 경사와 예상 심박을 반영한 구간별 페이스를 확인합니다. 달리는 동안에는 Galaxy Watch의 측정값으로 안내 페이스를 조정하고, 개인별 보폭에 맞춘 진동 박자와 음성으로 전달합니다. 그룹런에서는 함께 달릴 공동 페이스와 멤버들의 진행 상태를 확인할 수 있습니다.

| 출발 전 | 달리는 중 | 러닝 후 |
| :---: | :---: | :---: |
| 코스 추천 · 구간별 페이스 계획 | 심박 예측 · 음성·진동 코칭 · 그룹런 | 경로·페이스·심박 분석 · 기록 공유 |

## 팀 구성

| 이름 | 포지션 |
| --- | --- |
| 김강민 | 팀장 · Backend |
| 이근화 | Infra |
| 박은서 | Frontend · AI |
| 안성윤 | AI |
| 구도연 | AI |
| 김서현 | Backend |
| 강현 | Backend |

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Mobile | React Native · TypeScript · Naver Map · Health Connect |
| Watch | Kotlin · Wear OS · Health Services · Wearable Data Layer |
| Backend | Java 21 · Spring Boot · Spring Security · JPA · Flyway |
| Data | PostgreSQL · PostGIS · Redis |
| AI · Route | Python · FastAPI · PyTorch · GRU · ODE · MPC · A* |
| Infra | AWS EC2 · Docker Compose · Nginx · Jenkins |

## 시스템 아키텍처

<img src="docs/assets/readme/architecture.svg" alt="워치·폰·서버·AI·Route 서비스와 저장소 구성" width="900" />

워치는 측정과 박자 안내, 휴대폰은 화면·GPS·데이터 중계를 담당합니다. Spring Boot가 세션·기록과 코칭 전달을 관리하고, 내부 FastAPI 서비스에서 심박·페이스 추론과 코스 생성을 처리합니다.

## 주요 기능

### 01. 코스 추천 · 구간별 페이스 플랜

<img src="docs/assets/readme/showcase/course.svg" alt="코스 조건·추천 코스·구간별 페이스 플랜 원본 화면" width="900" />

### 02. 운동 준비도 · 개인 러닝

<img src="docs/assets/readme/showcase/readiness.svg" alt="목표 설정과 운동 준비도 원본 화면" width="900" />

### 03. 개인 러닝 · 워치 코칭

<img src="docs/assets/readme/showcase/coaching.svg" alt="실제 앱의 러닝 시작 화면과 워치 코칭 화면" width="900" />

### 04. 공동 페이스로 함께 달리는 그룹런

<img src="docs/assets/readme/showcase/group.svg" alt="공동 페이스·지도·참가자가 보이는 그룹런 원본 화면" width="900" />

### 05. 러닝 분석 · 기록 공유

<img src="docs/assets/readme/showcase/analysis.svg" alt="실제 앱에서 촬영한 러닝 분석 화면" width="900" />

<details>
<summary><strong>실제 동작 더 보기</strong></summary>

| 목표 조절 | 러닝 지도 |
| :---: | :---: |
| <img src="docs/assets/readme/goal-setting.gif" alt="목표 조절 동작" width="210" /> | <img src="docs/assets/readme/map-3d.gif" alt="러닝 지도 동작" width="210" /> |

</details>

## 핵심 기술

### 도로망·A* 기반 코스 생성과 선호 조건 반영

- 실제 도로망에서 순환·왕복·편도 후보 코스를 생성하고 거리·경사·도로 환경 등의 특성 계산
- 통행·경로 품질 검사와 겹침 제거를 거쳐 사용자 선호 조건에 맞는 코스 3개 선정
- 코스 형상·고도와 추천 이유를 함께 제공해 페이스 계획과 지도 표시로 연결

[코스 추천 기술 가이드](ai/route_service/ROUTE_TECHNICAL_GUIDE.md)

### GRU·ODE·MPC 기반 심박 예측과 페이스 결정

- 코스 경사와 개인 러닝 이력을 반영해 출발 전 구간별 페이스 계획 수립
- GRU로 30초·60초·120초 뒤 심박을 예측하고, 개인별 심박 반응을 반영해 보정
- 러닝 중 후보 페이스의 예상 심박을 비교해 안내 페이스를 결정하고 새 측정값으로 반복 갱신

[AI 서비스](ai/service/README.md) · [GRU 심박 예측](ai/workspace/doyeon/gru/README.md)

### 베이지안 개인 보폭 모델을 활용한 BPM 코칭

- 여러 러너의 속도–보폭 관계를 학습하고 개인 러닝 기록으로 보폭 모델 보정
- 같은 페이스에서도 사람마다 다른 케이던스를 계산해 개인별 목표 BPM으로 변환
- 실제 측정값과 유효한 코칭 결과를 워치의 로컬 진동 박자로 연결

[개인 보폭·BPM 모델](ai/bpm/README.md)

### Wearable Data Layer · 배치 업로드 · SSE 실시간 연동

- 워치의 측정값을 배치로 모아 휴대폰에 전달하고, 폰에서 보관 후 서버에 업로드
- 배치 ID·내용 해시로 재전송을 구분하고 저장 상태를 확인해 기록 중복 방지
- 서버 코칭을 SSE로 수신해 워치에 전달하고, 유효 기간과 실제 적용 결과를 확인

[워치·휴대폰·서버 연동](docs/design/watch-mobile-server-integration.md)

### 서비스별 CI/CD · 상태 확인과 배포 복구

- 모바일·워치·백엔드·AI·Route 빌드를 Jenkins 파이프라인으로 구성
- Docker Compose·Nginx로 서비스와 내부 통신을 관리하고 배포 후 기동 상태 검사
- AI 모델·데이터 교체와 배포 실패 시 이전 이미지 복구 절차 운영

[인프라·배포 문서](infra/README.md)

<details>
<summary><strong>발표 당시 검증 결과</strong></summary>

- 학습에 사용하지 않은 러너의 기록으로 평가한 **2분 뒤 심박 예측 평균 오차 2.4%(MAPE)**
- 만족도 설문 **21명 응답 · 18명 4점 이상 · 평균 4.3/5점**

발표자료·최종 발표 대본 기준입니다. 실험 평가와 사용자 설문은 각각 다른 검증 결과입니다.

</details>

## 프로젝트 산출물

<details>
<summary><strong>최종 발표자료 · 시연</strong></summary>

[최종 발표 PPTX · 80쪽](docs/assets/readme/RunWay-presentation.pptx) · [최종 발표 대본](https://app.notion.com/p/41966eca32158040a9b0d977218f5514) · [최종 시연 시나리오](https://app.notion.com/p/41b66eca321580ed976ed11696c2b9db)

</details>

[요구사항 정의서](docs/design/requirements.md) · [노션 본문](https://app.notion.com/p/3fe66eca3215807d8fefccf41b36baab)

[API 명세](docs/design/api/README.md) · [ERD](docs/design/db/erd.md)

[워치·폰 연동 설계](docs/design/watch-mobile-server-integration.md) · [기술 결정 기록](docs/adr/README.md)

<details>
<summary><strong>파트별 실행 · 배포 문서</strong></summary>

[모바일](frontend/README.md) · [워치](wear/README.md) · [백엔드](backend/README.md) · [AI](ai/service/README.md) · [Route](ai/route_service/README.md) · [인프라](infra/README.md)

AI 모델 가중치와 코스 생성용 외부 데이터는 각 실행 문서에 따라 별도로 준비합니다.

</details>

<details>
<summary><strong>디렉터리 구조</strong></summary>

```text
RUNWAY/
├── frontend/          # React Native 모바일 앱
├── wear/              # Wear OS 워치 앱
├── backend/           # Spring Boot 서비스 서버
├── ai/service/        # 심박 예측 · 페이스 코칭
├── ai/route_service/  # 도로망 기반 코스 생성
├── ai/bpm/            # 개인 보폭 · 진동 BPM 모델
├── ai/workspace/      # 모델 연구 · 평가 · 인계 자료
├── infra/             # 빌드 · 배포 · 운영
└── docs/              # 요구사항 · API · ERD · 발표자료
```

</details>

## 서비스 소개 영상

<p class="video-fallback" align="center"><a href="docs/assets/readme/runway-film.mp4"><img src="docs/assets/readme/runway-film-preview.gif" alt="RUNWAY 40초 소개 영상 미리보기 · 클릭하면 전체 영상 재생" width="640" /><br /><strong>▶ 전체 소개 영상 보기</strong></a></p>
