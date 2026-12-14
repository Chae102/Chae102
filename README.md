<p align="center">
  <img width="520" src="./title.png" alt="chaerin's GITHUB" /> <br>

  <a href="https://lcr-s-portfolio.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-1a1c20?style=for-the-badge&logo=vercel&logoColor=white"/>
  </a>

  <a href="https://app.notion.com/p/43698896a76e81ab89d3edd8191add70">
    <img src="https://img.shields.io/badge/Notion_Portfolio-1a1c20?style=for-the-badge&logo=notion&logoColor=white"/>
  </a>

  <a href="https://app.notion.com/p/38198896a76e80f0aeb3dca2a4d5fc4e?source=copy_link">
    <img src="https://img.shields.io/badge/Resume-1a1c20?style=for-the-badge&logo=notion&logoColor=white"/>
  </a>

  <a href="mailto:coth4498@naver.com">
    <img src="https://img.shields.io/badge/Mail-1a1c20?style=for-the-badge&logo=naver&logoColor=white"/>
  </a>
</p>

---

<h3 align="center">About Me</h3>

<p align="center">
    화면부터 서버까지, 서비스 전체 흐름을 직접 만들며 성장하는 풀스택 개발자 이채린입니다.<br>
    <sub>A full-stack developer who builds services end to end, from the screen to the server.</sub>
</p>
<p align="center">
    총학생회 물품 대여 시스템, 복지 절벽 시뮬레이터처럼 실제 문제를 다루는 서비스를 기획부터 배포까지 만들어 왔습니다.<br>
    <sub>From a student council rental system to a welfare-cliff simulator, I build services for real problems, from planning to deployment.</sub>
</p>

---

<h3 align="center">Activities & Awards</h3>

<div align="center">

| Period | Activity |
| --- | --- |
| **2026.09 ~ 현재** | UMC 11기 PE 모바일 파트 Challenger |
| **2026.11** | 🏆 2026 SW개발보안 경진대회 우수상 · 첨단분야 혁신융합대학 사업협의회장상 ([이어가기](https://github.com/Chae102/2026_Sogaeding_Ieogagi)) |
| **2026.03 ~ 2026.08** | UMC 10기 웹 파트 Challenger · [Pebble](https://github.com/umc-pebble/Pebble-Frontend) 프론트엔드 |
| **2026.05** | 🏆 솜커톤 우수상 (RarePick) |

</div>

---

<h3 align="center">Projects</h3>

### <img src="./assets/campus-loan.png" width="30" align="top" /> 빌려드립니다

동양미래대학교 총학생회 물품 대여 관리 시스템입니다(실서비스 운영 예정). 백엔드와 인프라를 맡아 DB·API 설계부터 AWS 배포까지 진행했습니다.

- **대여 운영:** 학생 대여 신청, 관리자 승인·고유번호 배정·반납, 연체 판정과 이용 제한
- **운영 정책:** 운영시간·공휴일·시험기간·재고를 서버가 검사해 신청 가능 여부 안내
- **연동·배포:** SOLAPI 문자 알림, Google Sheets 당직표, Docker Compose·Nginx·HTTPS로 AWS EC2 배포

[Repository](https://github.com/dmu-loan/campus-loan) · [작성한 PR](https://github.com/dmu-loan/campus-loan/pulls?q=is%3Apr+author%3AChae102) · [구현 상세](https://lcr-s-portfolio.vercel.app/projects/campus-loan)

### <img src="./assets/oreum-logo.svg" width="30" align="top" /> 오름

소득이 늘 때 복지 혜택이 한꺼번에 끊기는 구간(복지 절벽)을 찾아 보여 주는 AI 기반 자립경로 시뮬레이터입니다. 기획부터 데이터 분석, 풀스택 개발, 배포, 발표까지 맡았습니다.

- **데이터 분석:** 복지 제도·고시 데이터 수집과 pandas 기반 분석
- **계산 엔진:** JavaScript·Python 두 엔진으로 같은 계산을 돌려 결과 자동 비교
- **AI 규칙 변환:** 복지로 원문을 GPT-5로 계산 규칙 초안으로 바꾸고 담당자가 승인

[Repository](https://github.com/oreum-welfare/oreum) · [작성한 PR](https://github.com/oreum-welfare/oreum/pulls?q=is%3Apr+author%3AChae102) · [구현 상세](https://lcr-s-portfolio.vercel.app/projects/oreum)

### <img src="./assets/pebble-logo.png" width="30" align="top" /> Pebble

Category → Milestone → Task로 이어지는 계층형 투두리스트입니다(UMC 10기 팀 프로젝트). 프론트엔드에서 랜딩·설정 페이지와 앱 전반의 다크모드를 맡았습니다.

- **페이지 구현:** 랜딩 페이지와 설정 페이지
- **다크모드:** 인증, 캘린더, 설정, 월말 리포트 화면에 다크모드 적용
- **공통 스타일:** 모달 버튼과 공통 컴포넌트의 색상·상태 스타일 통일

[Repository](https://github.com/umc-pebble/Pebble-Frontend) · [작성한 PR](https://github.com/umc-pebble/Pebble-Frontend/pulls?q=is%3Apr+author%3AChae102) · [구현 상세](https://lcr-s-portfolio.vercel.app/projects/pebble)

### <img src="./assets/battle-arena.png" width="30" align="top" /> LED 타일 카트 배틀 아레나

6×6 LED 바닥 위에서 자율주행 카트 두 대가 점수 칸을 차지하고 공격하는 IoT 대전 게임입니다(2인 팀). 기획, 시스템 설계, 하드웨어 제작, 소프트웨어 통합을 맡았습니다.

- **시스템 설계:** 카트(Arduino)·게임 서버(Raspberry Pi)·바닥 LED(ESP32) 구성과 게임 규칙
- **하드웨어:** LED 바닥 제작, 36칸 좌표 ↔ LED 번호 매핑, 센서 배선과 기준값 조정
- **통합:** AI를 활용한 게임 로직 구현, 하드웨어·소프트웨어 통합 테스트

[Repository](https://github.com/Chae102/autonomous-battle-kart) · [시연 영상](https://github.com/Chae102/autonomous-battle-kart/blob/main/docs/demo.mp4) · [구현 상세](https://lcr-s-portfolio.vercel.app/projects/battle-kart)

<p align="center"><sub>그 밖의 프로젝트(이어가기, TIREON, REWIND, A.R.I. 등)는 <a href="https://lcr-s-portfolio.vercel.app">포트폴리오 사이트</a>나 <a href="https://app.notion.com/p/43698896a76e81ab89d3edd8191add70">노션 포트폴리오</a>에서 볼 수 있어요.</sub></p>

---

<h3 align="center">Tech Stack</h3>

<p align="center">
  <img src="https://img.shields.io/badge/React-1a1c20?style=for-the-badge&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/TypeScript-1a1c20?style=for-the-badge&logo=typescript&logoColor=3178C6"/>
  <img src="https://img.shields.io/badge/JavaScript-1a1c20?style=for-the-badge&logo=javascript&logoColor=F7DF1E"/>
  <img src="https://img.shields.io/badge/Tailwind-1a1c20?style=for-the-badge&logo=tailwindcss&logoColor=06B6D4"/>
  <br />
  <img src="https://img.shields.io/badge/Java-1a1c20?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring Boot-1a1c20?style=for-the-badge&logo=springboot&logoColor=6DB33F"/>
  <img src="https://img.shields.io/badge/Spring Security-1a1c20?style=for-the-badge&logo=springsecurity&logoColor=6DB33F"/>
  <img src="https://img.shields.io/badge/MySQL-1a1c20?style=for-the-badge&logo=mysql&logoColor=4479A1"/>
  <br />
  <img src="https://img.shields.io/badge/AWS EC2-1a1c20?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Docker-1a1c20?style=for-the-badge&logo=docker&logoColor=2496ED"/>
  <img src="https://img.shields.io/badge/Nginx-1a1c20?style=for-the-badge&logo=nginx&logoColor=009639"/>
  <img src="https://img.shields.io/badge/GitHub Actions-1a1c20?style=for-the-badge&logo=githubactions&logoColor=2088FF"/>
  <br />
  <img src="https://img.shields.io/badge/Python-1a1c20?style=for-the-badge&logo=python&logoColor=3776AB"/>
  <img src="https://img.shields.io/badge/Arduino-1a1c20?style=for-the-badge&logo=arduino&logoColor=00979D"/>
  <img src="https://img.shields.io/badge/Raspberry Pi-1a1c20?style=for-the-badge&logo=raspberrypi&logoColor=A22846"/>
</p>

---

<h3 align="center">Stats</h3>

<p align="center">
  <img
    src="https://devstats-taupe.vercel.app/api/card?username=Chae102&theme=light&height=180&width=430&v=2"
    width="400"
    alt="GitHub 활동 통계"
  />
  <a href="https://github.com/devxb/gitanimals">
    <img
      src="https://render.gitanimals.org/farms/Chae102"
      width="320"
    />
  </a>
  <br />
</p>
