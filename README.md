<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1d2b4f,60:7a1f3d,100:c8102e&height=220&section=header&text=SEOUL%20RUN%20TICKET&fontColor=f4eedf&fontSize=54&fontAlignY=36&desc=%EB%8B%A4%EC%8B%9C%20%EC%98%A8%20%EC%97%AC%ED%96%89%EC%9E%90%EB%A5%BC%20%EC%9C%84%ED%95%9C%20%EC%84%9C%EC%9A%B8%20%EB%9F%B0%EC%BD%94%EC%8A%A4%20%C2%B7%20%ED%8F%AC%ED%86%A0%ED%8B%B0%EC%BC%93&descAlignY=58&descSize=17&animation=fadeIn" width="100%" alt="Seoul Run Ticket" />

### 🎟️ 서울 런티켓 — *Course · Run · Ticket · Data*

**고르고, 달리고, 모으고. 그리고 "거절"까지 데이터가 되는 서울 여행.**

<br/>

![Track](https://img.shields.io/badge/Track_2-서울관광_데이터의_재발견-c8102e?style=for-the-badge&labelColor=1d2b4f)
![Event](https://img.shields.io/badge/2026-서울관광_프롬프톤-e0a400?style=for-the-badge&labelColor=1d2b4f)
![Status](https://img.shields.io/badge/Status-기획_완료-2e7d5b?style=for-the-badge&labelColor=1d2b4f)

![Mobile Web](https://img.shields.io/badge/Mobile_Web-No_Install-1d2b4f?style=flat-square&logo=googlechrome&logoColor=white)
![MCP](https://img.shields.io/badge/Seoul_Tourism-MCP-c8102e?style=flat-square&logo=databricks&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-Course_Curation-7a1f3d?style=flat-square&logo=anthropic&logoColor=white)
![i18n](https://img.shields.io/badge/i18n-KO·EN·JA·ZH--TW-e0a400?style=flat-square&logo=googletranslate&logoColor=white)

</div>

<br/>

## 📊 Why Now — 숫자로 보는 기회

<div align="center">

| 🌏 방한객 (2025) | 🔁 일본인 서울 재방문율 | 🔁 대만인 서울 재방문율 | 🗂️ 재단 MCP 콘텐츠 |
| :---: | :---: | :---: | :---: |
| **1,894만 명** | **71%** | **59%** | **약 2.2만 건 · 7개 언어** |
| 中 548만 · 日 365만 · 台 189만 | 서울관광재단 실태조사 2025 | 서울관광재단 실태조사 2025 | 전 건 위경도 보유 |

</div>

> [!IMPORTANT]
> 재방문자는 **"유명한 곳은 이미 봤다"** 는 상태로 옵니다.
> 그런데 추천 코스는 여전히 첫 방문자용입니다. 데이터는 많지만, 여행자가 고르는 방식은 **검색과 목록** 에 머물러 있습니다.

<br/>

## 🎯 Insight → Solution

```
  기존: 검색 ─▶ 목록 ─▶ 고정 코스 ─▶ (끝)
  런티켓: 성향 코드 ─▶ 매번 새 코스 ─▶ 📌핀 & 🔄교체 ─▶ 🏃런 미리보기 ─▶ 🎟️N회차 티켓 ─▶ 다음 방문
                                         └─▶ 💡 교체 이유 = 거절 데이터 ─▶ 재단 대시보드
```

| | 원래 아이디어 | 약점 | ✅ 런티켓의 보완 |
| :---: | --- | --- | --- |
| 1 | 여행 성향 테스트 | 흔한 형식, 'MBTI' 상표 부담 | **'여행 성향 코드'** — 4문항이 곧 코스 변수(장소 수·걸음 수·체류 시간) |
| 2 | 테마별 코스 추천 | 비짓서울 등과 기능 겹침 | **2.2만 건에서 위경도로 매번 조합** — "오늘, 이 시간, 이 출발점" |
| 3 | 새로고침 | 무작위면 동선 붕괴 | **핀 고정 + 같은 반경·테마 안에서만 교체**, 이유는 한 번 탭으로 수집 |
| 4 | 경로 애니메이션 | 보고 끝나는 볼거리 | 캐릭터가 달리며 장소 카드 등장 → 확장 시 실제 이동 기록 **런 모드** |
| 5 | 포토티켓 | 한 번 받고 끝 | **"서울 N회차"** 티켓북 → 안 가 본 성향 코스 추천으로 재방문 유도 |

<br/>

## ⚙️ Core Features

<table>
<tr>
<td width="50%" valign="top">

### 🧭 01. 성향 코드 + 테마 → 코스
속도 · 동선 밀도 · 예산 · 실내외 4문항 + 테마(미식·쇼핑·축제·역사).
출발점 반경 안에서 **4~6개 장소** 를 골라 순서까지 정렬.
<br/><sub>`search_contents` · `get_content_detail`</sub>

</td>
<td width="50%" valign="top">

### 📌 02. 핀 & 새로고침
마음에 드는 곳은 잠그고 나머지만 교체.
**"너무 멀어요" · "가 봤어요"** — 교체 이유가 그대로 데이터가 됩니다.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏃 03. 런 미리보기
코스 확정 시 캐릭터가 지도 위를 달리고, 도착할 때마다 장소 카드가 팝업.
총 거리 · 예상 시간 · 걸음 수 표시.

</td>
<td width="50%" valign="top">

### 🎟️ 04. 포토티켓 & 티켓북
코스 노선도 · 날짜 · 거리 · 성향 코드 · 사진 1장 · **서울 N회차**.
이미지로 저장 · 공유하고 티켓북에 차곡차곡.

</td>
</tr>
</table>

<br/>

## 🎨 Design Preview — 노선도 포토티켓

<div align="center">

<img src="./02_디자인/S1_노선도_포토티켓.png" width="720" alt="노선도 포토티켓 디자인 시안 (한국어 · 일본어)" />

<sub>지하철 노선도 × 한지 질감 × 단청 패턴 · 낙관 도장 「서울삼회」 · 한국어 / 日本語 동시 시안</sub>

</div>

<br/>

## 📈 Growth Loop & Metrics

퍼포먼스 관점에서 런티켓은 **"한 번 쓰고 끝나는 추천"** 이 아니라 **방문 → 공유 → 재방문** 이 도는 루프입니다.

```mermaid
flowchart LR
    A["🔍 QR·링크 유입<br/>(설치 없음)"] --> B["🧭 성향 코드<br/>코스 생성"]
    B --> C["📌 핀·교체"]
    C --> D["🏃 런 미리보기<br/>코스 확정"]
    D --> E["🎟️ 포토티켓<br/>저장·SNS 공유"]
    E -->|바이럴 유입| A
    E --> F["📚 티켓북<br/>다음 성향 코스 제안"]
    F -->|재방문| B
    C -.->|거절 데이터| G[("📊 재단 대시보드")]

    style A fill:#1d2b4f,color:#f4eedf,stroke:#1d2b4f
    style E fill:#c8102e,color:#f4eedf,stroke:#c8102e
    style G fill:#e0a400,color:#2a2520,stroke:#e0a400
```

| Funnel | 지표 | 왜 보나 |
| --- | --- | --- |
| Activation | **코스 확정률** | 추천 품질의 1차 신호 |
| Engagement | **코스당 교체 횟수** | 장소 단위 만족도 · 거절 데이터 볼륨 |
| Referral | **티켓 생성 · 공유 수** | 오가닉 유입 엔진 |
| Retention | **2회차 이상 티켓 비율** | "다시 온 사람용" 이라는 핵심 가설 검증 |

<sub>※ 출시 전이라 목표치는 설정하지 않았습니다.</sub>

<br/>

## 🏛️ For 서울관광재단 — 인수 다음 날부터 운영 가능

| 관리자 기능 | 하는 일 | 본선 24h |
| --- | --- | :---: |
| 📊 데이터 대시보드 | 성향별 인기 장소, 자주 교체되는 장소와 이유, 언어별 이용 | ✅ |
| 🚫 제외 · ⭐ 우선 노출 | 폐업 · 공사 장소 제외, 캠페인 · 축제 우선 노출 | ✅ (간단 편집) |
| 🔄 데이터 동기화 확인 | `get_sync_status` 로 마지막 갱신 시각 표시 | ✅ |
| 🌸 테마 · 문항 편집 | 계절 테마 추가, 문항 문구 수정 | 🗺️ 로드맵 |
| 🖼️ 티켓 프레임 등록 | 축제 · 제휴사 스폰서 프레임 업로드 | 🗺️ 로드맵 |

**💰 수익 구조(선택형)** — 스폰서 티켓 프레임 · 관광안내소 키오스크 실물 티켓 출력 · 제휴 쿠폰 수수료
<sub>핵심 기능은 무료로 두고, 수익 모듈은 빼도 돌아가도록 분리 설계</sub>

<br/>

## 🏆 심사 기준 매핑

<details>
<summary><b>서류 · 본선 배점별로 보여줄 것 펼치기</b></summary>
<br/>

| 단계 | 항목 (배점) | 런티켓이 보여줄 것 |
| --- | --- | --- |
| 서류 | 주제 이해도 30 | 재방문율 71% · 59% → "다시 온 사람용 코스" + 재단 데이터 재활용 |
| 서류 | 구현 타당성 30 | MCP 3개 도구와 위경도만으로 만드는 범위, 24시간 분량 계획 |
| 서류 | 창의성 20 | 핀 · 교체, 런 애니메이션, 회차 포토티켓 |
| 서류 | 인수 가치 20 | 교체 이유 대시보드, 스폰서 티켓 수익 모델 |
| 본선 | 실제 구동 35 | 성향 선택 → 코스 → 교체 → 애니메이션 → 티켓 저장 끊김 없이 시연 |
| 본선 | 인수 적합성 30 | 재단 데이터만 사용, 다국어, 운영 인력 없이 도는 구조 |
| 본선 | 기술활용 20 | MCP 검색 + LLM 으로 성향별 장소 선별 · 설명 생성 |
| 본선 | 보안 15 | 로그인 없음, 사진은 기기 안에서만 합성, 위치 미저장, API 키 서버 보관 |

</details>

<details>
<summary><b>알고 있는 위험과 대응 펼치기</b></summary>
<br/>

| 위험 | 대응 |
| --- | --- |
| 차별성 부족 | 테스트보다 핀 · 교체 데이터와 티켓북을 먼저 보여줌 |
| 'MBTI' 상표 | '여행 성향 코드' 자체 명칭 · 자체 문항 |
| 데이터 한계 (혼잡도 · 접근성 없음) | 장소 카드에 "방문 전 확인" 안내 |
| 경로 정확도 (위경도만 보유) | 직선 거리 기반 곡선 애니메이션 + "예상치" 표기, 길찾기는 지도 앱 연결 |
| 24시간 구현 범위 | 핵심 기능 4개 + 대시보드 1화면, 나머지는 로드맵 |
| LLM 오류 | 장소는 MCP 결과에서만 선택, LLM은 순서 · 소개문만 |
| 개인정보 | 사진 · 위치 서버 미저장, 교체 이유는 익명 집계 |

</details>

<br/>

## 📁 Repository

```
📦 서울관광 프롬프톤
 ┣ 📂 01_기획서      서울런티켓_기획서.md
 ┣ 📂 02_디자인      S1_노선도_포토티켓.html · .png
 ┣ 📂 03_발표자료    서울관광_프롬프톤_진수선찬.pdf
 ┣ 📂 04_참고자료    대회공고 · 매니패스트 링크, 지하철 혼잡 해결 아이디어(.hwpx)
 ┗ 📜 README.md
```

| 바로가기 | |
| --- | --- |
| 📝 전체 기획서 | [01_기획서/서울런티켓_기획서.md](./01_기획서/서울런티켓_기획서.md) |
| 🎨 포토티켓 시안 (HTML) | [02_디자인/S1_노선도_포토티켓.html](./02_디자인/S1_노선도_포토티켓.html) |
| 🎤 발표자료 (PDF) | [03_발표자료/서울관광_프롬프톤_진수선찬.pdf](./03_발표자료/서울관광_프롬프톤_진수선찬.pdf) |
| 📣 대회 공고 | [prompt2026.sto.or.kr](https://prompt2026.sto.or.kr/) |

<br/>

<div align="center">

**Planned by [@sunjday9672](https://github.com/sunjday9672)** · Performance Marketing × Tourism Data

<sub>본 문서의 일부 수치 · 시나리오(연령대, 운영 빈도, 예시 거리 등)는 가정이며, 제출 전 검증이 필요합니다.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:c8102e,40:7a1f3d,100:1d2b4f&height=120&section=footer" width="100%" alt="" />

</div>
