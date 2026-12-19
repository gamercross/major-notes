# 졸업까지 — 보안을 공부하며 학사를 마치는 기준과 할 일

- 나는 컴퓨터정보 · 보안전공(2023 입학)이고, AI와 함께 서비스를 만들며 키가 새지 않는지 시험하기 · 이상한 입력 거르기 · 부르는 횟수 제한을 해 봤다.
- 졸업은 학교 요건 · 보안 여덟 영역 · 자격증, 이 세 가지 눈으로 본다.
- 지금 여덟 영역은 「해 봄」 3 · 「조금 해 봄」 3 · 「배움」 2다. 아래에 부족한 것과 채울 길을 적었다.

**English summary**

- I am a Computer Information and Security major (entered 2023). In a service I built together with AI, there are checks that keys do not leak, that bad input is rejected and that request rates are limited.
- I track graduation through three lenses: school requirements, eight security areas, and certificates.
- Today: 3 areas with hands-on evidence, 3 with only a small piece, 2 studied in class only. None of the eight is finished. Gaps and next steps are listed below.

## 1. 무엇으로 학사를 마치나 — 기준 셋

| 기준 | 무엇을 보나 | 졸업 때까지의 목표 | 출처 |
|---|---|---|---|
| ① 학교 (2023 입학) | 총 132학점 · 전공 65 · 교양 37 · 다전공 18 · 영어 인증 · 졸업종합시험 | 학교의 졸업 판정을 통과 | [학칙](https://www.wsu.ac.kr/site/main/download/rules/2026/2-1-1a_v3.pdf) · [졸업 규정](https://www.wsu.ac.kr/site/main/download/rules/2026/4-1-12a.pdf) · [졸업 안내](https://www.wsu.ac.kr/page/index.jsp?code=campus0102f) · [교육과정](https://cs.wsu.ac.kr/page/index.jsp?code=n_cs0105_2025) |
| ② 전공 밖의 눈 | 사이버보안 여덟 영역 + 이산수학 · 통계 | 여덟 칸 모두 「해 봄」까지 올리고, 그 증거를 내 말로 설명할 수 있게 되기(「해 봄」이 영역을 마쳤다는 뜻은 아님) | [ABET 컴퓨팅 기준 2025-26](https://www.abet.org/accreditation/accreditation-criteria/criteria-for-accrediting-computing-programs-2025-2026/) |
| ③ 한국의 눈 | 자격증 | 정해 둔 네트워크관리사 2급 · 리눅스마스터 2급 · SQLD · ADsP. 그 뒤 정보보안기사는 아직 안(4학년부터 볼 수 있어 2028) | [ICQA](https://www.icqa.or.kr/cn/page/network) · [KAIT](https://www.ihd.or.kr/) · [데이터자격검정](https://www.dataq.or.kr/) |

- ②는 영역 이름을 빌린 것이다. **우리 학과가 이 인증을 받았다는 뜻이 아니다.**
- 졸업종합시험은 [학과의 2023년 기준표](https://cs.wsu.ac.kr/board/read.jsp?id=239087&code=cs0501)로는 캡스톤디자인 1 · 2, TOPCIT 2회 이상 응시, 우송 비트 특별교육과정 수료가 필수이고 선택 요건(전공 논문 · 기사(1차 합격도 인정)나 국제 자격 1개 · 학부 인정 자격 2개 · TOPCIT 400점 이상) 가운데 하나를 채워야 한다. 내가 따려는 자격증이 이 칸에 드는지와, 내 졸업 해에도 같은 표인지는 확인할 일이다.

## 2. 지금 부족한 것

상태 뜻: **해 봄** = AI와 함께 만들었고 열어 볼 증거가 있음 · **조금 해 봄** = 작은 증거 하나만 있음 · **배움** = 수업에서 배웠고 증거는 아직 없음. 상태의 링크를 누르면 증거(배움은 수업 장)가 열린다.

| 영역 | 지금 | 아직 모르는 것 | 채우는 길 | 언제 | 증거가 남을 곳 |
|---|---|---|---|---|---|
| 데이터 보안 | [해 봄](https://github.com/gamercross/oreum-gil/blob/f573c440aeb7b85b3adef4ffbf382da68519fffd/test/history.test.js#L201-L206) | 암호화 방식과 키를 다루는 원리 | 백엔드 원리(TLS의 키 교환, 전송 중 자료만) → 정보보안기사. 저장 중 암호화 · 키 보관은 아직 정하지 않음 | 2026 겨울 · 2028 | oreum-gil |
| 소프트웨어 보안 | [해 봄](https://github.com/gamercross/oreum-gil/blob/f573c440aeb7b85b3adef4ffbf382da68519fffd/test/deploy.test.js#L38-L47) | 흔한 공격 종류를 빠짐없이 점검하는 법 | 매일 보는 취약점을 정리하며 oreum-gil에 대 보기 | 2026 겨울부터 | oreum-gil |
| 부품 보안 | [조금 해 봄](https://github.com/gamercross/oreum-gil/blob/f573c440aeb7b85b3adef4ffbf382da68519fffd/test/visit.test.js#L66-L72) | 부품의 취약점을 찾고 분석하는 법 | 위와 같음 | 2026 겨울부터 | oreum-gil |
| 연결 보안 | [조금 해 봄](https://github.com/gamercross/oreum-gil/blob/f573c440aeb7b85b3adef4ffbf382da68519fffd/server/headers.js#L1-L7) | TLS가 손잡는 원리와 방화벽 · VPN | 백엔드 원리(TLS) → 네트워크관리사 2급 | ~ 2027-1 | 원리 책 · oreum-gil |
| 시스템 보안 | [해 봄](https://github.com/gamercross/oreum-gil/blob/f573c440aeb7b85b3adef4ffbf382da68519fffd/server/cloudflare.js#L44-L82) | 침입을 알아채고 대응하는 법 | 리눅스마스터 2급 → 정보보안기사 | 2027 · 2028 | oreum-gil |
| 사람 보안 | [조금 해 봄](https://oreum-gil.oreum-gil.workers.dev/privacy#key) | 속임수(피싱)에 사람이 왜 당하는지 | 아직 정하지 않음 | 아직 정하지 않음 | 아직 정하지 않음 |
| 조직 보안 | [배움](../2026-2/AI시대소프트웨어공학.md) | 위험을 평가하고 보안 규칙을 만드는 법 | 「AI시대 정보보안」 수업 → 정보보안기사 | 2028 | 이 저장소의 과목 장 |
| 사회 보안 | [배움](../2026-2/AI시대소프트웨어공학.md) | 보안 관련 법과 사이버 범죄의 영향 | 「AI시대 정보보안」 수업 → 정보보안기사 | 2028 | 이 저장소의 과목 장 |
| 이산수학 · 통계 (수학) | 아직 모름 | 아직 모르는 이산수학과 통계 채우기 | [수학 과정](../공부과정/수학.md) → ADsP | 2026 겨울부터 (ADsP 회차는 안 정함 `안`) | 공부과정 · [서울 기온 분석](https://github.com/gamercross/seoul-temperature-analysis) |

정보보안기사와 「AI시대 정보보안」 수업은 아직 고르지 않은 `안`이다.

## 3. 내가 할 것 — 학기마다

`정함` = 내가 하기로 정한 것 · `안` = 아직 고르지 않았거나 학교 일정에 따라 바뀔 수 있는 것.

**2026 겨울**
- [ ] 다전공 신청하기 — 공지가 나오는 대로(신청하지 않으면 졸업할 수 없음) · `안`
- [ ] 이산수학 (~ 2/28) · `정함`
- [ ] 백엔드 원리 이론 일곱 (~ 2/28, TLS 포함) · `정함`
- [ ] 자격증 공부 저장소 `cert-labs`의 빈 틀 만들기 (1월) · `정함`

**2027-1**
- [ ] 확률과 통계 시작 (여름까지) · `정함`
- [ ] 네트워크관리사 2급 필기 · 실기 (5월 · 6월 무렵, 날짜는 2027 공고 전) · `정함`
- [ ] 자격증으로 대신할 전공 과목 하나 고르기 · `안`
- [ ] 영어 인증 대체 신청하기 · `안`

**2027 여름**
- [ ] 리눅스마스터 2급 1차 (7/31) · `정함`
- [ ] SQLD (8월 회차) · `정함`
- [ ] ADsP (회차 안 정함) · `안`

**2027-2**
- [ ] 리눅스마스터 2급 2차 (9/4) · `정함`
- [ ] 선형대수 시작 (겨울까지) · `정함`
- [ ] 2027년 Java 프로그래밍 수업과 함께 백엔드 기본기 · 프레임워크 (열리는 학기는 확인 뒤) · `정함`
- [ ] 자바와알고리즘 묶음 수강 · `안`

**2027 겨울**
- [ ] 토익 스피킹 첫 시험 (2027년 12월) · `정함`

**2028-1**
- [ ] 캡스톤디자인 1, TOPCIT 1회째 응시 · `안`
- [ ] 다전공 18학점 과목 듣기 (2027 ~ 2028) · `안`
- [ ] 정보처리실무 수업 · `안`

**2028-2**
- [ ] 「AI시대 정보보안」 수업 · `안`
- [ ] 정보보안기사 · `안`
- [ ] TOPCIT 2회째 응시, 우송 비트 특별교육과정 수료 확인 · `안`
- [ ] 캡스톤디자인 2 · 졸업논문 내기(11월 말) · 졸업종합시험 요건 확인 · `안`

## 4. 깃허브에 이렇게 쌓는다

```mermaid
flowchart TD
  A[수업 · 혼자 공부] --> B[major-notes]
  C[만든 것 · 시험] --> D[프로젝트 저장소]
  B --> E[졸업까지 장]
  D -->|증거 링크| E
  E --> F[study 허브]
  F --> G[포트폴리오]
```

| 무엇 | 어디에 | 어떤 꼴로 | 언제 고치나 |
|---|---|---|---|
| 수업에서 배운 것 | 이 저장소 [`학기/과목.md`](../README.md#한눈에) | 과목마다 한 장, 내 말로 | 학기 끝에 |
| 혼자 공부한 원리 · 수학 | 이 저장소 [`공부과정/`](../공부과정/원리책/README.md) | 과정 장과 원리 책 | 한 단계를 끝낼 때 |
| 여덟 영역의 상태 · 부족한 것 | 이 장 | 표 한 줄 | 학기마다 한 번 |
| 만든 것의 증거 (코드 · 시험) | 그 프로젝트 저장소 ([oreum-gil](https://github.com/gamercross/oreum-gil)) | 코드와 시험. 여기에는 링크만 | 만들 때마다 |
| 매일 보는 취약점 | 보안 일지 저장소 | 준비 중 | 준비 중 |
| 자격증 공부 | `cert-labs` (아직 안 만듦) | 자격마다 폴더, 돌려 볼 수 있는 것 | 공부하는 동안 |
| 남에게 보이는 얼굴 | [포트폴리오 사이트](https://gamercross.github.io/) | 골라 보여 주기 | 보일 것이 생길 때 |
| 한데 모은 허브 | [gamercross/study](https://github.com/gamercross/study) | 저장소로 가는 길 | 저장소가 늘 때 |

규칙

1. 영역의 상태는 열어 볼 증거가 있을 때만 올린다. 올릴 때 증거 링크 하나와 설명 한 줄을 남긴다.
2. 「모르는 것」은 지우지 않고, 채운 날을 옆에 적는다.
3. 성적과 남의 이름은 넣지 않는다.
4. 강의자료와 시험 문제는 옮기지 않고 내 말로 쓴다.

## 5. 고친 날

| 날짜 | 고친 것 |
|---|---|
| 2026-12-19 | 첫 판 |
