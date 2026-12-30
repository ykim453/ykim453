<p align="center">
  <img src="./assets/profile-gallery-banner.svg" alt="김예솔 · 웹 개발자. 오른쪽 그래프에 화면, API, 데이터베이스가 연결되는 흐름을 담았습니다." width="100%" />
</p>
<p align="center"><strong>사용자 중심의 서비스를 만드는 개발자입니다.</strong><br />
Spring Boot, React, Vue.js를 활용한 풀스택 웹 애플리케이션 개발을 하고 있습니다.</p>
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
      <a href="https://campus-remarket-t6vk.onrender.com"><img src="./assets/projects/campus-remarket.webp" width="100%" alt="캠퍼스 리마켓의 판매 배너와 가격·거래 장소가 표시된 상품 카드" /></a><br />
      <strong>⭐ 대표 프로젝트</strong> · <a href="https://github.com/ykim453/Campus-Remarket"><strong>캠퍼스 리마켓</strong></a><br />
      캠퍼스 중고거래·학교생활 플랫폼
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://jeongcheogi-note-mysql.onrender.com/"><img src="./assets/projects/exam-notes.webp" width="100%" alt="정보처리기사 오답노트의 예시 문제 채점 결과와 정답 해설" /></a><br />
      <a href="https://github.com/ykim453/jeongcheogi-note-mysql"><strong>정보처리기사 오답노트</strong></a><br />
      필기 기출 풀이와 오답 복습 웹앱
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://yeopgage-swap-demo.buzzytune8193.chatgpt.site/"><img src="./assets/projects/hidden-gem.webp" width="100%" alt="숨은 보석의 동네 가게 목록과 달빛 골목책방 상세 정보 및 지도" /></a><br />
      <a href="https://github.com/ykim453/hidden-gem"><strong>숨은 보석</strong></a><br />
      동네 가게 발견과 접근성 제보 웹앱
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://k-lingo-korean-house.buzzytune8193.chatgpt.site/"><img src="./assets/projects/k-lingo.webp" width="100%" alt="K-링고의 호텔 로비와 층별 학습 메뉴" /></a><br />
      <a href="https://github.com/ykim453/k-lingo"><strong>K-링고</strong></a><br />
      영상과 받아쓰기로 배우는 한국어 학습 앱
    </td>
  </tr>
</table>

### 🎓 캠퍼스 리마켓 · 캠퍼스 중고거래·학교생활 플랫폼

대학생 중고 전공책 거래와 학사 일정·교내 가게 정보를 한곳에서 연결하는 캠퍼스 웹 플랫폼입니다.

**기술 스택:** `Java 25` · `Spring Boot 4.0.2` · `MyBatis 4.0.1` · `React 19.3.1` · `TanStack Query 5` · `MySQL 8.4 / TiDB` · `Docker`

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

[![캠퍼스 리마켓 저장소](https://img.shields.io/badge/GitHub-%EC%A0%80%EC%9E%A5%EC%86%8C-24292f?style=flat&logo=github&logoColor=white)](https://github.com/ykim453/Campus-Remarket) [![캠퍼스 리마켓 이용하기](https://img.shields.io/badge/Live-%EC%84%9C%EB%B9%84%EC%8A%A4%20%EC%97%B4%EA%B8%B0-0969da?style=flat)](https://campus-remarket-t6vk.onrender.com)

### 📝 정보처리기사 오답노트 · 필기 기출 복습 웹앱

정보처리기사 필기 기출 풀이와 날짜별 오답 복습, 아이디 로그인 기반 멀티기기 공부 진도 동기화를 지원하는 웹앱입니다.

**기술 스택:** `Python 3.12` · `Django 5.2` · `React 19` · `MySQL / TiDB` · `Gemini API` · `Docker` · `Render`

**주요 기능:**

- 21개 기출 회차 카탈로그와 날짜별 오답 복습 달력
- 이메일 없는 아이디 로그인 및 버전(`revision`) 기반 충돌 감지(409)·3-way 병합 동기화
- 사진·PDF 문제 자동 추출(Gemini API) 및 일일 호출 제한(429) 방어
- 브라우저 확장(`#capture=`) 문제 담기 및 Render + TiDB Cloud 상시 배포

**개발 기간:** 2026.11 ~ 2026.12 (개인 프로젝트)

[![정보처리기사 오답노트 저장소](https://img.shields.io/badge/GitHub-%EC%A0%80%EC%9E%A5%EC%86%8C-24292f?style=flat&logo=github&logoColor=white)](https://github.com/ykim453/jeongcheogi-note-mysql) [![정보처리기사 오답노트 이용하기](https://img.shields.io/badge/Live-%EC%84%9C%EB%B9%84%EC%8A%A4%20%EC%97%B4%EA%B8%B0-0969da?style=flat)](https://jeongcheogi-note-mysql.onrender.com/)

### 💎 숨은 보석 · 동네 가게 발견 웹앱

동네 숨은 가게를 지도에서 발견하고 추천·접근성 제보·제휴 쿠폰까지 연결하는 로컬 큐레이션 웹앱입니다.

**기술 스택:** `JavaScript` · `React 16.8` · `Node.js 22+` · `SQLite` · `Cloudflare Workers & D1`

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

[![숨은 보석 저장소](https://img.shields.io/badge/GitHub-%EC%A0%80%EC%9E%A5%EC%86%8C-24292f?style=flat&logo=github&logoColor=white)](https://github.com/ykim453/hidden-gem) [![숨은 보석 이용하기](https://img.shields.io/badge/Live-%EC%84%9C%EB%B9%84%EC%8A%A4%20%EC%97%B4%EA%B8%B0-0969da?style=flat)](https://yeopgage-swap-demo.buzzytune8193.chatgpt.site/)

### 🌐 K-링고 (K-Lingo) · 한국어 학습 앱

넷플릭스 스타일 UI로 수준별 코스·영상 클래스·받아쓰기·통화 연습을 오프라인으로 즐기는 한국어 학습 앱입니다.

**기술 스택:** `Flutter 3.38` · `Dart 3.10` · `Android APK` · `Flutter Web`

**주요 기능:**

- 넷플릭스 스타일 다크 5탭 UI(추천 히어로 배너·가로 스크롤 포스터 레일·한/영 전환)
- 수준별 12개 코스·영상 클래스 3개·통화 연습 3시나리오·오늘의 단어 210개·가이드 11주제
- WAV 132개·MP4 3개·SVG 15개 완전 오프라인 내장 및 로컬 학습 기록 영속화
- Levenshtein 문자 단위 받아쓰기 자동 채점 및 오프라인 맞춤법·조사 규칙 교정

**개발 기간:** 2026.11 ~ 2026.12 (개인 프로젝트)

[![K-링고 저장소](https://img.shields.io/badge/GitHub-%EC%A0%80%EC%9E%A5%EC%86%8C-24292f?style=flat&logo=github&logoColor=white)](https://github.com/ykim453/k-lingo) [![K-링고 이용하기](https://img.shields.io/badge/Live-%EC%84%9C%EB%B9%84%EC%8A%A4%20%EC%97%B4%EA%B8%B0-0969da?style=flat)](https://k-lingo-korean-house.buzzytune8193.chatgpt.site/)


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
