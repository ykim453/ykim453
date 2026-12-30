<p align="center">
  <img src="./assets/profile-gallery-banner.svg" alt="김예솔 · 웹 개발자. 오른쪽 그래프에 화면, API, 데이터베이스가 연결되는 흐름을 담았습니다." width="100%" />
</p>
<p align="center"><strong>사용자가 필요한 정보를 쉽게 찾고 다음 행동으로 이어갈 수 있도록 웹 서비스를 만드는 풀스택 개발자 김예솔입니다.</strong></p>
<p align="center">프로젝트의 상세 내용은 <a href="https://fossil-whistle-9d8.notion.site/42afde520e7f8078b11df190cc034d98">노션 포트폴리오 ↗</a>에서 확인하실 수 있습니다.</p>

## 🧰 기술 스택

- **백엔드** · Java, Spring Boot, MyBatis, Python, Django, Node.js, Cloudflare Workers
- **프런트엔드** · JavaScript, React, Vite, TanStack Query, HTML/CSS, 반응형 UI
- **모바일** · Flutter, Dart, Android
- **데이터베이스 · 배포 · AI** · MySQL, TiDB, SQLite, Cloudflare D1, Docker, Render, Gemini API

---

## 🚀 프로젝트 모음

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/ykim453/Campus-Remarket"><img src="./assets/projects/campus-remarket.webp" width="100%" alt="캠퍼스 리마켓의 판매 배너와 가격·거래 장소가 표시된 상품 카드" /></a><br />
      <strong>⭐ 대표 프로젝트</strong> · <a href="https://github.com/ykim453/Campus-Remarket"><strong>캠퍼스 리마켓</strong></a><br />
      캠퍼스 중고거래·학교생활 플랫폼
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/ykim453/jeongcheogi-note-mysql"><img src="./assets/projects/exam-notes.webp" width="100%" alt="정보처리기사 오답노트의 예시 문제 채점 결과와 정답 해설" /></a><br />
      <a href="https://github.com/ykim453/jeongcheogi-note-mysql"><strong>정보처리기사 오답노트</strong></a><br />
      필기 기출 풀이와 오답 복습 웹앱
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/ykim453/hidden-gem"><img src="./assets/projects/hidden-gem.webp" width="100%" alt="숨은 보석의 동네 가게 목록과 달빛 골목책방 상세 정보 및 지도" /></a><br />
      <a href="https://github.com/ykim453/hidden-gem"><strong>숨은 보석</strong></a><br />
      동네 가게 발견과 접근성 제보 웹앱
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/ykim453/k-lingo"><img src="./assets/projects/k-lingo.webp" width="100%" alt="K-링고의 호텔 로비와 층별 학습 메뉴" /></a><br />
      <a href="https://github.com/ykim453/k-lingo"><strong>K-링고</strong></a><br />
      영상과 받아쓰기로 배우는 한국어 학습 앱
    </td>
  </tr>
</table>

### 🎓 캠퍼스 리마켓 · 캠퍼스 중고거래·학교생활 플랫폼

대학생 중고 전공책 거래와 학사 일정·교내 가게 정보를 한곳에서 연결하는 캠퍼스 웹 플랫폼입니다.

**기술 스택:**<br />
![Java 25](https://img.shields.io/badge/Java%2025-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot 4.0.2](https://img.shields.io/badge/Spring%20Boot%204.0.2-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![MyBatis 4.0.1](https://img.shields.io/badge/MyBatis%204.0.1-2B2B2B?style=flat-square) ![React 19.3.1](https://img.shields.io/badge/React%2019.3.1-61DAFB?style=flat-square&logo=react&logoColor=black) ![TanStack Query 5](https://img.shields.io/badge/TanStack%20Query%205-FF4154?style=flat-square&logo=reactquery&logoColor=white) ![MySQL 8.4 / TiDB](https://img.shields.io/badge/MySQL%208.4%20%2F%20TiDB-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**주요 기능:**

- 학생·사장·매니저·관리자 4역할 화면 및 권한 분리
- 대학 이메일 인증 및 학교 범위(`CampusScope`) 데이터 격리
- 중고 전공책 직거래 예약·거래 내역·후기 및 학교 일정 달력
- Spring Boot 4 + React 19 단일 앱 통합 및 Render + TiDB 상시 배포

**개발 기간:** 2026.11 ~ 2026.12 (팀 프로젝트)

**내가 맡은 기능:**

- React 기반 구매자 상품 목록·상세·예약 화면 구현
- 학교 일정 달력 화면 및 거래 상태 표시 연동
- 직거래 예약 성공 시 목록·상세·거래내역 TanStack Query 캐시 일괄 무효화 검증

[![캠퍼스 리마켓 저장소](https://img.shields.io/badge/%EC%A0%80%EC%9E%A5%EC%86%8C-24292f?style=for-the-badge&logo=github)](https://github.com/ykim453/Campus-Remarket) · [![캠퍼스 리마켓 이용하기](https://img.shields.io/badge/%EC%9D%B4%EC%9A%A9%ED%95%98%EA%B8%B0-0969da?style=for-the-badge)](https://campus-remarket-t6vk.onrender.com)

### 📝 정보처리기사 오답노트 · 필기 기출 복습 웹앱

정보처리기사 필기 기출 풀이와 날짜별 오답 복습, 아이디 로그인 기반 멀티기기 공부 진도 동기화를 지원하는 웹앱입니다.

**기술 스택:**<br />
![Python 3.12](https://img.shields.io/badge/Python%203.12-3776AB?style=flat-square&logo=python&logoColor=white) ![Django 5.2](https://img.shields.io/badge/Django%205.2-092E20?style=flat-square&logo=django&logoColor=white) ![React 19](https://img.shields.io/badge/React%2019-61DAFB?style=flat-square&logo=react&logoColor=black) ![MySQL TiDB](https://img.shields.io/badge/MySQL%20TiDB-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Gemini API](https://img.shields.io/badge/Gemini%20API-4285F4?style=flat-square&logo=googlegemini&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)

**주요 기능:**

- 21개 기출 회차 카탈로그와 날짜별 오답 복습 달력
- 이메일 없는 아이디 로그인 및 버전(`revision`) 기반 충돌 감지(409)·3-way 병합 동기화
- 사진·PDF 문제 자동 추출(Gemini API) 및 일일 호출 제한(429) 방어
- 브라우저 확장(`#capture=`) 문제 담기 및 Render + TiDB Cloud 상시 배포

**개발 기간:** 2026.11 ~ 2026.12 (개인 프로젝트)

**내가 맡은 기능:**

- 개인 프로젝트 전 과정 단독 기획·설계·구현 및 운영 배포
- Django 5.2 인증·CAS 낙관적 잠금 동기화 API 및 TiDB(MySQL) 연동 구현
- React 19 SPA·브라우저 확장 구현 및 테스트(백엔드 13건·프론트 8건·라이브 E2E 25건) 검증

[![정보처리기사 오답노트 저장소](https://img.shields.io/badge/%EC%A0%80%EC%9E%A5%EC%86%8C-24292f?style=for-the-badge&logo=github)](https://github.com/ykim453/jeongcheogi-note-mysql) · [![정보처리기사 오답노트 이용하기](https://img.shields.io/badge/%EC%9D%B4%EC%9A%A9%ED%95%98%EA%B8%B0-0969da?style=for-the-badge)](https://jeongcheogi-note-mysql.onrender.com/)

### 💎 숨은 보석 · 동네 가게 발견 웹앱

동네 숨은 가게를 지도에서 발견하고 추천·접근성 제보·제휴 쿠폰까지 연결하는 로컬 큐레이션 웹앱입니다.

**기술 스택:**<br />
![JavaScript ESM](https://img.shields.io/badge/JavaScript%20ESM-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![React 16.8](https://img.shields.io/badge/React%2016.8-61DAFB?style=flat-square&logo=react&logoColor=black) ![Node.js 22+](https://img.shields.io/badge/Node.js%2022%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Cloudflare Workers & D1](https://img.shields.io/badge/Cloudflare%20Workers%20%26%20D1-F38020?style=flat-square&logo=cloudflare&logoColor=white)

**주요 기능:**

- 지역·업종 필터 기반 동네 가게 발견 피드 및 지도·상세 화면
- 카카오 주소 검색 연동 가게 추천 및 휠체어·유모차 접근성 제보
- 점주 승인 워크플로우 및 QR 제휴 쿠폰 발급·사용 내역 관리
- 로컬 SQLite 개발 환경과 Cloudflare Workers & D1 배포 구조

**개발 기간:** 2026.11 ~ 2026.12 (팀 프로젝트)

**내가 맡은 기능:**

- React 기반 가게 발견 피드와 지도 탐색·상세 화면 구현
- 가게 추천 폼에 카카오 우편번호 검색 및 동네 자동 입력 연동
- 저장한 가게·쿠폰을 모아 보는 내 활동 화면 UI/UX 구성

[![숨은 보석 저장소](https://img.shields.io/badge/%EC%A0%80%EC%9E%A5%EC%86%8C-24292f?style=for-the-badge&logo=github)](https://github.com/ykim453/hidden-gem) · [![숨은 보석 이용하기](https://img.shields.io/badge/%EC%9D%B4%EC%9A%A9%ED%95%98%EA%B8%B0-0969da?style=for-the-badge)](https://yeopgage-swap-demo.buzzytune8193.chatgpt.site/)

### 🌐 K-링고 (K-Lingo) · 한국어 학습 앱

넷플릭스 스타일 UI로 수준별 코스·영상 클래스·받아쓰기·통화 연습을 오프라인으로 즐기는 한국어 학습 앱입니다.

**기술 스택:**<br />
![Flutter 3.38](https://img.shields.io/badge/Flutter%203.38-02569B?style=flat-square&logo=flutter&logoColor=white) ![Dart 3.10](https://img.shields.io/badge/Dart%203.10-0175C2?style=flat-square&logo=dart&logoColor=white) ![Android APK](https://img.shields.io/badge/Android%20APK-3DDC84?style=flat-square&logo=android&logoColor=black) ![Flutter Web](https://img.shields.io/badge/Flutter%20Web-4285F4?style=flat-square&logo=googlechrome&logoColor=white)

**주요 기능:**

- 넷플릭스 스타일 다크 5탭 UI(추천 히어로 배너·가로 스크롤 포스터 레일·한/영 전환)
- 수준별 12개 코스·영상 클래스 3개·통화 연습 3시나리오·오늘의 단어 210개·가이드 11주제
- WAV 132개·MP4 3개·SVG 15개 완전 오프라인 내장 및 로컬 학습 기록 영속화
- Levenshtein 문자 단위 받아쓰기 자동 채점 및 오프라인 맞춤법·조사 규칙 교정

**개발 기간:** 2026.11 ~ 2026.12 (개인 프로젝트)

**내가 맡은 기능:**

- 개인 프로젝트 전 과정 단독 기획·UI/UX 설계 및 구현
- Flutter 3.38 · Dart 3.10 기반 5탭 오프라인 앱 및 오디오·영상 재생 구현
- 한글 받아쓰기 채점·규칙 교정 엔진 구현, 테스트 10건 통과 및 Android APK·Web 릴리즈 빌드

[![K-링고 저장소](https://img.shields.io/badge/%EC%A0%80%EC%9E%A5%EC%86%8C-24292f?style=for-the-badge&logo=github)](https://github.com/ykim453/k-lingo) · [![K-링고 이용하기](https://img.shields.io/badge/%EC%9D%B4%EC%9A%A9%ED%95%98%EA%B8%B0-0969da?style=for-the-badge)](https://k-lingo-korean-house.buzzytune8193.chatgpt.site/)


---

## 🗂️ 개발 실습 및 핵심 코드

| 구현 내용 | 분야 · 코드 |
| --- | --- |
| 회원·거래·학교생활 API와 사용자 역할별 기능 구성 | [Java · Spring Boot](https://github.com/ykim453/Campus-Remarket/tree/main/src/main/java) |
| SQL 매퍼로 회원·상품·거래 데이터 조회와 변경 | [MyBatis · MySQL](https://github.com/ykim453/Campus-Remarket/tree/main/src/main/resources/mappers) |
| 아이디 인증·버전(CAS) 오답노트 동기화·Gemini AI 문항 추출 API | [Python · Django (오답노트)](https://github.com/ykim453/jeongcheogi-note-mysql/tree/main/api) |
| 넷플릭스 스타일 5탭 학습 UI, Levenshtein 받아쓰기 채점 및 오프라인 교정 | [Flutter · Dart (K-링고)](https://github.com/ykim453/k-lingo/tree/main/lib) |
| 가게 목록과 지도 연결, 지역·업종 필터, 상세 화면 전환 | [React](https://github.com/ykim453/hidden-gem/tree/main/public/features) |
| 로컬 HTTP 서버에서 API 실행, SQLite 연결과 마이그레이션 적용 | [Node.js · SQLite](https://github.com/ykim453/hidden-gem/blob/main/server.mjs) |

---

## 📝 Notion & Portfolio & Resume

- 📚 [Notion](https://fossil-whistle-9d8.notion.site/42afde520e7f8078b11df190cc034d98) · 학습 기록과 프로젝트 소개
- 💼 [Portfolio](https://drive.google.com/file/d/1ppcs8dBUa-g7oDze8BqkVCAEbdRgPZa3/view) · 프로젝트 포트폴리오 PDF
- 📑 [Resume](https://drive.google.com/file/d/1MdikzQamXYA_Um2OO7rUzmNRkr9cZicZ/view) · 이력서 PDF

---

## 📬 Contact

- 📧 [yesol678910@gmail.com](mailto:yesol678910@gmail.com)
