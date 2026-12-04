<img src="assets/header.svg" width="100%" alt="김선정 · 고른 장소도, 버린 장소도 데이터로 읽습니다">


## 01&nbsp; 대표 프로젝트

<a href="01_기획서/서울런티켓_기획서.md"><img src="assets/card-runticket.svg" width="100%" alt="서울 런티켓 — 서울관광 프롬프톤 Track 2"></a>

<a href="https://raw.githack.com/sunjday9672/sunjeong2jirung/main/02_%EB%94%94%EC%9E%90%EC%9D%B8/S1_%EB%85%B8%EC%84%A0%EB%8F%84_%ED%8F%AC%ED%86%A0%ED%8B%B0%EC%BC%93.html"><img src="https://img.shields.io/badge/%ED%8F%AC%ED%86%A0%ED%8B%B0%EC%BC%93%20%EC%8B%9C%EC%95%88%20%EB%B3%B4%EA%B8%B0-C8102E?style=flat-square" alt="포토티켓 시안 보기" height="30"></a>&nbsp;<a href="01_기획서/서울런티켓_기획서.md"><img src="https://img.shields.io/badge/%EA%B8%B0%ED%9A%8D%EC%84%9C%20%EC%9D%BD%EA%B8%B0-1D2B4F?style=flat-square" alt="기획서 읽기" height="30"></a>&nbsp;<a href="03_발표자료/서울관광_프롬프톤_진수선찬.pdf"><img src="https://img.shields.io/badge/%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C%20PDF-1D2B4F?style=flat-square" alt="발표자료 PDF" height="30"></a>&nbsp;<a href="https://prompt2026.sto.or.kr/"><img src="https://img.shields.io/badge/%EB%8C%80%ED%9A%8C%20%EA%B3%B5%EA%B3%A0-2A2520?style=flat-square" alt="대회 공고" height="30"></a>

<details>
<summary><b>이 프로젝트에서 한 일</b> — 눌러서 펼치기</summary>

<br>

- **문제:** 2025년 방한객은 1,894만 명이고, 서울 재방문율은 일본인 71%, 대만인 59%입니다(서울관광재단 실태조사 2025). 다시 온 여행자는 유명한 곳을 이미 봤는데, 추천 코스는 여전히 첫 방문자용입니다. 장소 하나가 마음에 안 들면 코스를 통째로 다시 찾아야 합니다.
- **만든 것:** 여행 성향 4문항과 테마, 출발점을 고르면 재단 MCP의 장소 약 2.2만 건(7개 언어, 전 건 위경도)에서 하루 코스를 매번 새로 조합합니다. 마음에 드는 장소는 핀으로 고정하고 나머지만 바꿉니다. 확정한 코스는 캐릭터가 달리는 애니메이션으로 미리 보고, 다녀온 뒤에는 "서울 N회차" 포토티켓을 받아 티켓북에 모읍니다.
- **차별점:** 교체할 때 "너무 멀어요", "가 봤어요" 같은 이유를 한 번 탭으로 받습니다. 어떤 성향의 여행자가 어떤 장소를 왜 건너뛰는지 쌓이면, 재단이 콘텐츠와 홍보 우선순위를 정하는 근거가 됩니다. Track 2 "데이터의 재발견"에 맞춘 부분입니다.
- **원칙:** 장소는 재단 MCP 검색 결과에서만 고르고, LLM은 순서와 소개문만 맡습니다. 로그인이 없고, 사진은 기기 안에서만 합성하며, 위치는 저장하지 않습니다. 교체 이유는 익명으로만 집계합니다.

</details>

<details>
<summary><b>성장 루프와 볼 지표</b> — 퍼포먼스 관점</summary>

<br>

```mermaid
flowchart LR
    A["QR · 링크 유입<br/>설치 없음"] --> B["성향 코드<br/>코스 생성"]
    B --> C["핀 · 교체"]
    C --> D["런 미리보기"]
    D --> E["포토티켓<br/>저장 · 공유"]
    E -->|공유로 유입| A
    E --> F["티켓북<br/>다음 성향 코스 제안"]
    F -->|재방문| B
    C -.->|거절 데이터| G[("재단 대시보드")]
    style E fill:#C8102E,color:#fff,stroke:#C8102E
    style G fill:#E0A400,color:#2A2520,stroke:#E0A400
```

| 단계 | 지표 | 보는 이유 |
| :-- | :-- | :-- |
| Activation | 코스 확정률 | 추천이 맞았는지 보는 첫 신호 |
| Engagement | 코스당 교체 횟수 | 장소 단위 만족도와 거절 데이터 양 |
| Referral | 티켓 생성 · 공유 수 | 광고비 없이 들어오는 유입 |
| Retention | 2회차 이상 티켓 비율 | "다시 온 사람용"이라는 가설 검증 |

<sub>출시 전이라 목표치는 정하지 않았습니다.</sub>

</details>

<br>

## 02&nbsp; 작업물

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="01_기획서/서울런티켓_기획서.md"><img src="assets/card-plan.svg" width="100%" alt="서울 런티켓 기획서"></a>
      <p><a href="01_기획서/서울런티켓_기획서.md"><img src="https://img.shields.io/badge/%EA%B8%B0%ED%9A%8D%EC%84%9C%20%EC%9D%BD%EA%B8%B0-C8102E?style=flat-square" alt="기획서 읽기" height="26"></a>&nbsp;<a href="01_기획서"><img src="https://img.shields.io/badge/%ED%8F%B4%EB%8D%94-2A2520?style=flat-square&logo=github&logoColor=white" alt="폴더" height="26"></a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://raw.githack.com/sunjday9672/sunjeong2jirung/main/02_%EB%94%94%EC%9E%90%EC%9D%B8/S1_%EB%85%B8%EC%84%A0%EB%8F%84_%ED%8F%AC%ED%86%A0%ED%8B%B0%EC%BC%93.html"><img src="assets/card-ticket.svg" width="100%" alt="노선도 포토티켓"></a>
      <p><a href="https://raw.githack.com/sunjday9672/sunjeong2jirung/main/02_%EB%94%94%EC%9E%90%EC%9D%B8/S1_%EB%85%B8%EC%84%A0%EB%8F%84_%ED%8F%AC%ED%86%A0%ED%8B%B0%EC%BC%93.html"><img src="https://img.shields.io/badge/%ED%8B%B0%EC%BC%93%20%EC%8B%9C%EC%95%88%20%EB%B3%B4%EA%B8%B0-1D2B4F?style=flat-square" alt="티켓 시안 보기" height="26"></a>&nbsp;<a href="02_디자인/S1_노선도_포토티켓.png"><img src="https://img.shields.io/badge/%EC%8B%9C%EC%95%88%20%EC%9D%B4%EB%AF%B8%EC%A7%80-2A2520?style=flat-square" alt="시안 이미지" height="26"></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="03_발표자료/서울관광_프롬프톤_진수선찬.pdf"><img src="assets/card-deck.svg" width="100%" alt="서울관광 프롬프톤 발표자료"></a>
      <p><a href="03_발표자료/서울관광_프롬프톤_진수선찬.pdf"><img src="https://img.shields.io/badge/PDF%20%EB%B3%B4%EA%B8%B0-E0A400?style=flat-square" alt="PDF 보기" height="26"></a>&nbsp;<a href="03_발표자료"><img src="https://img.shields.io/badge/%ED%8F%B4%EB%8D%94-2A2520?style=flat-square&logo=github&logoColor=white" alt="폴더" height="26"></a></p>
    </td>
    <td width="50%" valign="top">
      <a href="04_참고자료"><img src="assets/card-notes.svg" width="100%" alt="아이디어 노트"></a>
      <p><a href="04_참고자료/지하철_혼잡_해결_서비스_아이디어.hwpx"><img src="https://img.shields.io/badge/%EB%A9%94%EB%AA%A8%20%ED%8C%8C%EC%9D%BC-5E574B?style=flat-square" alt="메모 파일" height="26"></a>&nbsp;<a href="04_참고자료"><img src="https://img.shields.io/badge/%ED%8F%B4%EB%8D%94-2A2520?style=flat-square&logo=github&logoColor=white" alt="폴더" height="26"></a></p>
    </td>
  </tr>
</table>

<br>

## 03&nbsp; 숫자로 본 배경

| 방한객 (2025) | 일본인 서울 재방문율 | 대만인 서울 재방문율 | 재단 MCP 장소 데이터 |
| :--: | :--: | :--: | :--: |
| **1,894만 명** | **71%** | **59%** | **약 2.2만 건** |
| <sub>중국 548만 · 일본 365만 · 대만 189만</sub> | <sub>서울관광재단 실태조사 2025</sub> | <sub>서울관광재단 실태조사 2025</sub> | <sub>7개 언어 · 전 건 위경도</sub> |

<br>

## 04&nbsp; 도구

| | |
| :-- | :-- |
| **데이터** | 서울관광재단 MCP (`search_contents` · `get_content_detail` · `get_sync_status`) |
| **AI** | Claude · Claude Code · LLM으로 성향별 장소 선별과 소개문 생성(기획) |
| **화면** | 모바일 웹(여행자) · 데스크톱 웹(재단 관리자), 앱 설치 없이 QR · 링크로 접속 |
| **언어** | 한국어 · 영어 · 일본어 · 중국어(번체) 우선 |

<br>

<details>
<summary><b>알려 드립니다</b></summary>

<br>

- 2026 서울관광 프롬프톤 출품용 **기획 단계** 작업물입니다. 서울관광재단 · 비짓서울과 공식 관계는 없습니다.
- 사용 장면의 인물(유키), 연령대, 운영 빈도, 거리 · 시간 같은 일부 수치는 **가정이나 예시**입니다.
- 포토티켓 시안의 날짜 · 코스 · 스폰서 문구는 예시입니다.
- 시안 보기 버튼은 raw.githack.com을 거쳐 HTML을 화면으로 보여 줍니다. 안내 화면이 나오면 "Open the page"를 누르세요.

</details>

<p align="right"><sub>2026년 12월 기준</sub></p>
