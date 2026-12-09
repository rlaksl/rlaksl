<div align="center">

# 김환희 · Backend Developer

### 설계하고, 의심하고, 증명합니다.

기술 선택에는 근거를, 구현에는 검증을 남깁니다.<br/>
서비스가 나뉘고 요청이 몰려도 데이터가 틀어지지 않는 시스템을 만듭니다.

<p><a href="https://rlaksl.github.io/"><img src="https://img.shields.io/badge/Portfolio%E2%80%82%E2%80%8B-rlaksl.github.io-D6EF66?style=flat-square&labelColor=26290E" alt="Portfolio"/></a>&nbsp;&nbsp;&nbsp;<a href="https://rlaksl.github.io/assets/portfolio.pdf"><img src="https://img.shields.io/badge/Portfolio%E2%80%82%E2%80%8B-PDF-FF8A1F?style=flat-square&labelColor=142438" alt="Portfolio PDF"/></a>&nbsp;&nbsp;&nbsp;<a href="https://github.com/rlaksl/portfolio_hwanhui/wiki"><img src="https://img.shields.io/badge/Technical_Wiki%E2%80%82%E2%80%8B-설계_·_구현_기록-8FB0D4?style=flat-square&labelColor=142438" alt="Technical Wiki"/></a></p>

```
eehiuh@gmail.com
```

<br/>

| **19,000건** | **6개 서비스** | **3단계** |
|:---:|:---:|:---:|
| 동일 좌석 요청 검증<br/>중복 점유 0건 | 모듈러 모놀리스 →<br/>MSA 전환 참여 | Git Hook · CI · Rulesets<br/>개발 보안 통제 |

</div>

<br/>

## 🛠 Projects

### [REPLANT](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE) — C2C 식물 거래 플랫폼
`팀 프로젝트 5인 → 4인` `2026.09 - 11` `Java` `Spring Boot` `PostgreSQL` `Redis` `Kafka` · [시연영상 ↗](https://www.youtube.com/watch?v=cV29dyGJ68o) · [발표자료 ↗](https://rlaksl.github.io/assets/replant-report.pdf) · [개발 기록 ↗](https://shiny-phosphorus-756.notion.site/42758baf23c68023901dcc75be123b4f)

모듈러 모놀리스(Spring Modulith)를 6개 서비스로 나누며 **회원 도메인 · 공통 모듈 · 메시징 모듈**을 맡았습니다.

<img src="assets/msa.svg" width="100%" alt="모듈러 모놀리스의 6개 모듈을 6개 서비스로 분리, Member 담당"/>

| 문제 | 결정 | 결과 |
|---|---|---|
| 탈퇴 · 비밀번호 변경 뒤에도 기존 토큰이 만료 전까지 통과 | 폐기 시각(Access) · 인증 버전(Refresh)으로 거부 | Gateway에서 기존 토큰 차단 |
| 폐기와 같은 초에 발급한 정상 토큰도 401 | 규칙(iat ≤ 폐기 시각)은 유지, 발급 초 > 최근 폐기 초 보장 | member 테스트 711개 통과 (로컬) |
| 무작위 IV 암호문은 같은 계좌도 비교 불가 | AES-256-GCM으로 복원, HMAC-SHA256 + DB UNIQUE로 비교 | 동시 중복 등록까지 거부 |
| 거래가 남은 회원의 탈퇴 | 3개 서비스가 모두 허용할 때만 탈퇴 (Fail-closed) | 오류 · 지연 시 거부 |

<br/>

### [티켓 예매 시스템](https://github.com/rlaksl/concert-ticketing-be) — 동일 좌석 요청 정합성 검증
`개인 프로젝트` `2025.12 시작 · 2026.12 개선 및 재검증` `Java 17` `Spring Boot` `JPA` `MySQL` `Redis` `WebSocket` `JMeter` `KOPIS Open API`

한 좌석에 요청이 몰려도 **한 명만 점유**할 수 있는 예매 시스템입니다. KOPIS 공식 API에서 가져온 실제 공연으로 대기열부터 예매 확정까지 이어지는 체험 흐름을 구현했습니다.

<img src="assets/seats.svg" width="100%" alt="같은 좌석에 몰린 요청 중 한 건만 성공"/>

<b>▪&nbsp;동일 좌석 요청 19,000건, 중복 점유 0건</b><br/>JPA <code>@Version</code>으로 좌석 상태 변경을 제어하고, 이미 점유된 좌석이나 버전 충돌은 HTTP 409로 반환. 서로 다른 사용자 19,000명이 같은 좌석을 한 번씩 요청해 임시 점유 성공 1건 · 409 18,999건 · 500 및 연결 오류 0건, MySQL에서 최종 점유자 한 명 확인<br/><sub>[JMeter 원본 ↗](https://raw.githubusercontent.com/rlaksl/concert-ticketing-be/main/docs/benchmarks/same-seat-19000/burst-results.jtl) · [대시보드 ↗](https://github.com/rlaksl/concert-ticketing-be/blob/main/docs/benchmarks/same-seat-19000/jmeter-dashboard.png) · [MySQL 확인 결과 ↗](https://github.com/rlaksl/concert-ticketing-be/blob/main/docs/benchmarks/same-seat-19000/db-verification.txt)</sub>

<b>▪&nbsp;대기열은 입장을 제한하고 DB는 좌석 점유를 보장</b><br/>Redis Sorted Set으로 순서를 관리하고 Lua 스크립트로 정원 확인과 입장을 한 번에 처리 (회차당 1,000명). 19,000명 진입 요청에서 입장 1,000명 · 대기 18,000명 확인. 좌석 버전을 WebSocket 알림에 담아 늦게 도착한 알림이 새 상태를 덮어쓰지 않도록 처리

<b>▪&nbsp;실제 공연 정보로 이어지는 자체 예매 체험</b><br/>KOPIS 공연을 MySQL에 저장하고 공급원 · 외부 공연 ID 기준으로 갱신. 공연 한 건에 체험 회차 1개 · 좌석 30개를 연결해 대기열 진입부터 예매 확정까지 실행, 다시 수집해도 회차와 좌석 상태 유지<br/><sub>[KOPIS 연동 구현 브랜치 ↗](https://github.com/rlaksl/concert-ticketing-be/tree/feat/kopis-concert-integration)</sub>

<br/>

### [금융 인증 API 샌드박스](https://github.com/rlaksl/financial-verification-sandbox) — 모의 금융 인증 API
`개인 프로젝트` `2026.11 - 진행 중` `GitHub Actions` `Rulesets` `Sigstore` `Betterleaks` · [설계서 ↗](https://shiny-phosphorus-756.notion.site/42258baf23c6800b8452cb6d51025285)

앱 코드보다 먼저 **위협 모델과 개발 보안 체계**를 만들고 있습니다.

<b>▪&nbsp;보안 도구 반입 검증</b><br/>공식 릴리스 → Sigstore 서명 · 릴리스 증명 → 서명된 체크섬 대조 → 고정 해시 확인. macOS · Windows · Linux 3개 플랫폼에서 통과

<b>▪&nbsp;우회돼도 막히는 구조</b><br/>Git Hook → GitHub Actions 재검사 → Rulesets 병합 통제. Hook을 우회해도 CI가 탐지하고 병합을 거부하는 것까지 확인

<b>▪&nbsp;한계도 기록</b><br/>SLSA 빌드 출처, Push Protection 등 검증하지 못한 항목을 따로 관리

<br/>

### 이전 프로젝트

&emsp;**병원 예약 시스템**&emsp;2025.11–12 · Spring Boot · JPA · Oracle<br/>&emsp;운영 시간을 설정으로 분리, 30분 단위 예약 가능 시간 계산 · 중복 예약 방지<br/>&emsp;<sub>[GitHub ↗](https://github.com/rlaksl/spring-reservation-project)</sub>

&emsp;**M-MALL**&emsp;2025.09–10 · React · Supabase<br/>&emsp;로그인 · 회원가입, 검색 · 리뷰, 관리자 페이지, 배포 환경별 이메일 인증 흐름 개선<br/>&emsp;<sub>[GitHub ↗](https://github.com/MMALL-Dev-Project/M-MALL) · [결과보기 ↗](https://mmall-dev-project.github.io/M-MALL/)</sub>

&emsp;**StudyO**&emsp;2025.07–08 · 팀 프로젝트 6인 · 팀장 · Spring Boot · MyBatis · Oracle · React · AWS EC2<br/>&emsp;스터디 협업 플랫폼. 팀장으로 기획 · 디자인 · 풀스택 개발, User 1 : N StudyMember N : 1 Study 구조로 스터디 단위 권한 모델 구현<br/>&emsp;<sub>[GitHub ↗](https://github.com/rlaksl/studyO-backend) · [Frontend ↗](https://github.com/rlaksl/studyO-frontend)</sub>

&emsp;**JavaNyang**&emsp;2025.05–07 · React · Supabase<br/>&emsp;회원가입, 실시간 퀴즈 대전 · 채팅, 게임 상태 동기화<br/>&emsp;<sub>[GitHub ↗](https://github.com/rlaksl/JavaNyang) · [결과보기 ↗](https://hyunsuplee.github.io/JavaNyang/)</sub>

&emsp;**RocketBookstore**&emsp;2025.03–04 · JSP · Oracle<br/>&emsp;관리자 페이지와 재고관리 기능<br/>&emsp;<sub>[GitHub ↗](https://github.com/rlaksl/RocketBookstore)</sub>

<br/>

## 🧭 How I Work

<b>01</b>&emsp;<b>근거 기반 기술 선택</b><br/>&emsp;&emsp;공식 명세와 소스코드를 확인하고 대안을 비교해 ADR로 기록합니다.

<b>02</b>&emsp;<b>실패 경로 우선 검토</b><br/>&emsp;&emsp;동시성 · 장애 · 타임아웃 · 경계 조건을 재현하고 테스트로 확인합니다.

<b>03</b>&emsp;<b>개발 초기부터 보안</b><br/>&emsp;&emsp;위협 모델링과 민감정보 보호를 설계에 넣고, Hook과 CI로 검사를 자동화합니다.

<b>04</b>&emsp;<b>AI 활용과 검증 책임</b><br/>&emsp;&emsp;Claude Code · Agent Skills로 하네스를 구성하고, 결과는 명세 · 코드 · 테스트로 검증합니다.

<br/>

## ⚙️ Tech Stack

<code>Backend&nbsp;</code>&emsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>&nbsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"/>&nbsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" alt="Spring Security"/>&nbsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white" alt="JPA"/>&nbsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/MyBatis-DC382D?style=flat-square" alt="MyBatis"/>

<code>Frontend</code>&emsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>&nbsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>&nbsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5"/>&nbsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css&logoColor=white" alt="CSS"/>

<code>Data&nbsp;&nbsp;&nbsp;&nbsp;</code>&emsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>&nbsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>&nbsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis"/>&nbsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka"/>

<code>DevOps&nbsp;&nbsp;</code>&emsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>&nbsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/>&nbsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS"/>&nbsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/Sigstore-2E2F3E?style=flat-square&logo=sigstore&logoColor=white" alt="Sigstore"/>

<code>Test&nbsp;&nbsp;&nbsp;&nbsp;</code>&emsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/JUnit5-25A162?style=flat-square&logo=junit5&logoColor=white" alt="JUnit5"/>&nbsp;&nbsp;<img align="absmiddle" src="https://img.shields.io/badge/JMeter-D22128?style=flat-square&logo=apachejmeter&logoColor=white" alt="JMeter"/>

<br/>

## 🎓 Education

**프로그래머스 데브코스 심화**&emsp;2026.09–11 · 344시간<br/>Spring AI와 MSA를 활용한 백엔드 개발

<img src="assets/spacer.svg" width="1" height="34" align="absbottom" alt=""/>**학점은행제 컴퓨터공학 학사과정**&emsp;2025.04 - 진행 중<br/>자료구조, 알고리즘, 운영체제, 데이터베이스, 컴퓨터네트워크, 인터넷보안 외 21과목 이수

<img src="assets/spacer.svg" width="1" height="34" align="absbottom" alt=""/>**프로젝트 기반 풀스택 개발자 취업캠프**&emsp;2025.01–08 · 1206시간<br/>Java · Spring Boot · Oracle 백엔드 개발, React 프론트엔드, AWS 배포

<br/>

<br/>

<div align="center">

<img height="165" src="https://github-stats-extended.vercel.app/api?username=rlaksl&rank_icon=github&custom_title=GitHub%20Stats&show_icons=true&include_all_commits=true&theme=flag-india" alt="GitHub Stats"/>
<img height="165" src="https://github-stats-extended.vercel.app/api/top-langs?username=rlaksl&layout=donut&langs_count=5&theme=flag-india" alt="Top Languages"/>

</div>
