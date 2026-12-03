<div align="center">

<img src="docs/assets/readme/showcase/hero.svg" alt="RUNWAY · 모든 러너를 위한 나만의 페이스메이커" width="900" />

# RUNWAY

**개인 맞춤 코스 추천과 실시간 페이스 코칭을 제공하는 모바일·워치 러닝 서비스**

**2026.10.06 – 2026.11.18** &nbsp; | &nbsp; **팀 런닝맨**

[서비스 소개 사이트](https://k15e105.p.ssafy.io/) · [소개 영상](#서비스-소개-영상) · [발표자료](docs/assets/readme/RunWay-presentation.pptx) · [프로젝트 노션](https://app.notion.com/p/SSAFY-3f166eca321580ab8c14c8af648be759)

</div>

---

## 목차

[프로젝트 소개](#프로젝트-소개) · [기술 스택](#기술-스택) · [시스템 아키텍처](#시스템-아키텍처) · [주요 기능](#주요-기능) · [핵심 기술](#핵심-기술) · [프로젝트 산출물](#프로젝트-산출물)

## 프로젝트 소개

**RUNWAY는 코스와 러너의 몸 상태를 함께 고려해, 출발 전 페이스 계획부터 러닝 중 코칭·운동 후 분석까지 연결합니다.**

목표 거리와 선호 환경에 맞는 코스를 고르고, 경사와 예상 심박을 반영한 구간별 페이스를 확인합니다. 달리는 동안에는 Galaxy Watch의 측정값으로 안내 페이스를 조정하고, 개인별 보폭에 맞춘 진동 박자와 음성으로 전달합니다. 그룹런에서는 함께 달릴 공동 페이스와 멤버들의 진행 상태를 확인할 수 있습니다.

| 출발 전 | 달리는 중 | 러닝 후 |
| :---: | :---: | :---: |
| 코스 추천 · 구간별 페이스 계획 | 심박 예측 · 음성·진동 코칭 · 그룹런 | 경로·페이스·심박 분석 · 기록 공유 |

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

<table width="900">
  <tr>
    <th align="center" width="300">코스 조건 설정</th>
    <th align="center" width="300">맞춤 코스 추천</th>
    <th align="center" width="300">구간별 페이스 플랜</th>
  </tr>
  <tr>
    <td align="center" valign="middle"><img src="docs/assets/readme/course-conditions.png" alt="코스 조건 설정" width="229" height="360" /></td>
    <td align="center" valign="middle"><img src="docs/assets/readme/recommended-course.png" alt="맞춤 코스 추천" width="192" height="360" /></td>
    <td align="center" valign="middle"><img src="docs/assets/readme/pace-plan.png" alt="구간별 페이스 플랜" width="162" height="360" /></td>
  </tr>
</table>

### 02. 운동 준비도 · 개인 러닝

<table width="900">
  <tr>
    <th align="center" width="300">목표 선택</th>
    <th align="center" width="300">목표 조절</th>
    <th align="center" width="300">운동 준비도</th>
  </tr>
  <tr>
    <td align="center" valign="middle"><img src="docs/assets/readme/goal-overview.png" alt="목표 선택" width="162" height="360" /></td>
    <td align="center" valign="middle"><img src="docs/assets/readme/goal-setting.gif" alt="목표 조절" width="162" height="360" /></td>
    <td align="center" valign="middle"><img src="docs/assets/readme/readiness.png" alt="운동 준비도" width="162" height="360" /></td>
  </tr>
</table>

### 03. 개인 러닝 · 워치 코칭

<table width="900">
  <tr>
    <th align="center" width="300">러닝 시작</th>
    <th align="center" width="300">워치 페이스 코칭</th>
    <th align="center" width="300">실시간 러닝 지도</th>
  </tr>
  <tr>
    <td align="center" valign="middle"><img src="docs/assets/readme/run-start-map.png" alt="러닝 시작" width="162" height="360" /></td>
    <td align="center" valign="middle"><img src="docs/assets/readme/watch-coaching.png" alt="워치 페이스 코칭" width="200" height="200" /></td>
    <td align="center" valign="middle"><img src="docs/assets/readme/map-3d.gif" alt="실시간 러닝 지도" width="161" height="360" /></td>
  </tr>
</table>

<table width="900">
  <tr>
    <th align="center" width="450">04. 공동 페이스 그룹런</th>
    <th align="center" width="450">05. 러닝 분석 · 기록 공유</th>
  </tr>
  <tr>
    <td align="center" valign="middle"><img src="docs/assets/readme/group-run.png" alt="04. 공동 페이스 그룹런" width="161" height="360" /></td>
    <td align="center" valign="middle"><img src="docs/assets/readme/run-analysis.png" alt="05. 러닝 분석 · 기록 공유" width="162" height="360" /></td>
  </tr>
</table>

## 핵심 기술

### 도로망 기반 코스 생성과 사용자 조건 반영

- OpenStreetMap 도로의 보행 관련 태그를 분류해 달릴 수 있는 길로 도로망 구성
- 순환·왕복·편도 후보를 생성하고 목표 거리·선호 환경·통행 및 경로 품질을 함께 평가
- 비슷한 경로의 반복을 줄여 추천하며, 코스 형상과 추천 이유를 페이스 계획·지도 화면으로 연결

<img src="docs/assets/readme/showcase/route-process.svg" alt="도로망 정제부터 사용자 조건 평가와 경로 중복 제거까지의 과정" width="800" />

[코스 추천 기술 가이드](ai/route_service/ROUTE_TECHNICAL_GUIDE.md)

### 개인 심박 예측과 구간별·실시간 페이스 결정

- 출발 전에는 ODE 기반 개인 심박 반응과 코스 경사를 반영해 구간별 페이스 계획 수립
- 러닝 중에는 GRU로 앞으로 2분간의 심박 반응을 예측하고 과거 기록으로 개인차 보정
- MPC 기반 페이스 정책으로 후보 속도의 예상 심박을 비교하고, 새 측정값에 따라 안내 페이스 갱신

<p align="center"><img src="docs/assets/readme/ai-heart-rate-prediction.png" alt="최종 발표자료 · 현재 측정 구간에서 앞으로 2분의 심박을 예측하는 개념도" width="620" /></p>

[AI 서비스](ai/service/README.md) · [GRU 심박 예측](ai/workspace/doyeon/gru/README.md)

### 개인 보폭을 반영한 진동 BPM 코칭

- 베이지안 선형 혼합효과 모델로 속도–보폭 관계를 학습하고 개인 러닝 기록으로 보정
- 안내 페이스를 개인별 목표 케이던스·BPM으로 변환해 같은 속도에서도 서로 다른 진동 박자 제공
- 계산한 박자는 워치에서 재생하고 실제 적용 상태를 확인해 코칭 흐름으로 연결

<p align="center"><img src="docs/assets/readme/ai-personal-rhythm.png" alt="최종 발표자료 · 평균 보폭을 개인 러닝 기록으로 보정해 진동 박자로 연결하는 개념도" width="620" /></p>

[개인 보폭·BPM 모델](ai/bpm/README.md)

### 참가자별 심박을 함께 고려하는 공동 페이스

- 참가자마다 같은 페이스에서의 예상 심박을 계산하고 개인별 허용 기준과 비교
- 멤버 모두가 허용 범위에 들어오는 후보에서 공동 안내 페이스를 결정하고 러닝 중 재평가
- 공동 페이스·본인 페이스 차이를 워치에 표시하고, 멤버 간격에 따른 뒤처짐 알림과 연계

<img src="docs/assets/readme/showcase/group-pace-process.svg" alt="멤버별 예상 심박과 공통 후보를 비교해 공동 페이스를 결정하는 흐름" width="800" />

[공동 페이스 AI 계약](docs/design/api/ai-service.md) · [그룹런 API](docs/design/api/group-runs.md)

### Wearable Data Layer · 배치 저장 · SSE 코칭 전달

- 워치 측정값을 배치로 모아 휴대폰에 전달하고, 폰에 보관한 뒤 서버에 업로드
- 배치 ID·내용 해시로 재전송을 구분하고 저장 결과를 확인해 기록 중복 방지
- 서버 코칭을 SSE로 수신해 워치로 전달하고, 유효 기간·명령 적용 결과를 확인

[워치·휴대폰·서버 연동](docs/design/watch-mobile-server-integration.md)

## 배포·운영

모바일·워치·백엔드·AI·Route 빌드를 Jenkins 파이프라인으로 구성했습니다. Docker Compose·Nginx로 서비스를 운영하고, 배포 후 상태 확인과 실패 시 이전 이미지 복구 절차를 마련했습니다.

[인프라·배포 문서](infra/README.md)

<details>
<summary><strong>발표 당시 검증 결과</strong></summary>

- 학습에 사용하지 않은 러너의 기록으로 평가한 **2분 뒤 심박 예측 평균 오차 2.4%(MAPE)**
- 만족도 설문 **21명 응답 · 18명 4점 이상 · 평균 4.3/5점**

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
