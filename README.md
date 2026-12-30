<p align="center">
  <img src="./assets/profile-gallery-banner.svg" alt="김예솔 · 웹 개발자. 오른쪽 그래프에 화면, API, 데이터베이스가 연결되는 흐름을 담았습니다." width="100%" />
</p>
<p align="center"><strong>사용자가 필요한 정보를 쉽게 찾고 다음 행동으로 이어갈 수 있도록 웹 서비스를 만드는 풀스택 개발자 김예솔입니다.</strong></p>
<p align="center">프로젝트의 상세 내용은 <a href="https://fossil-whistle-9d8.notion.site/42afde520e7f8078b11df190cc034d98">노션 포트폴리오 ↗</a>에서 확인하실 수 있습니다.</p>

## 🧰 기술 스택

- **백엔드** · Java, Spring Boot, MyBatis, Python, Django, Node.js, Cloudflare Workers
- **프런트엔드** · JavaScript, React, TanStack Query, HTML/CSS, 반응형 UI
- **모바일 · 데스크톱** · Flutter, Dart, Kotlin, Android, C#, WPF
- **데이터베이스 · 배포** · MySQL, SQLite, Cloudflare D1, Docker, Render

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

- **한줄소개** · 대학생 중고 전공책 거래와 학사 일정·교내 가게 정보를 한곳에서 연결하는 캠퍼스 웹 플랫폼입니다.
- **주요기능** · 학생·사장·매니저·관리자 4역할 화면, 대학 이메일 인증 및 학교 범위(`CampusScope`) 격리, 직거래 예약·거래 내역 관리, Spring Boot 4 + MyBatis + MySQL/TiDB와 React 19 SPA 통합 배포
- **개발기간** · `2026.11 ~ 2026.12` (팀 프로젝트)
- **내가 맡은 기능** · React 구매자 화면과 학교 일정 달력을 구현하고, 직거래 예약 성공 시 목록·상세·거래내역 TanStack Query 캐시를 일괄 무효화해 상태 동기화를 검증했습니다.

`Java 25` · `Spring Boot 4` · `MyBatis` · `React 19` · `TanStack Query 5` · `MySQL / TiDB` · `Docker`

[![캠퍼스 리마켓 저장소](https://img.shields.io/badge/%EC%A0%80%EC%9E%A5%EC%86%8C-24292f?style=for-the-badge&logo=github)](https://github.com/ykim453/Campus-Remarket) · [![캠퍼스 리마켓 이용하기](https://img.shields.io/badge/%EC%9D%B4%EC%9A%A9%ED%95%98%EA%B8%B0-0969da?style=for-the-badge)](https://campus-remarket-t6vk.onrender.com)

### 📝 정보처리기사 오답노트 · 필기 기출 복습 웹앱

- **한줄소개** · 정보처리기사 필기 기출 풀이와 날짜별 오답 복습, 아이디 로그인 기반 멀티기기 공부 진도 동기화를 지원하는 웹앱입니다.
- **주요기능** · 21개 회차 기출 카탈로그와 날짜별 복습 달력, 아이디 로그인·버전(`revision`) 기반 충돌 감지(409)·3-way 병합 동기화, 사진·PDF AI 문항 추출(Gemini API) 및 일일 호출 제한(429), Render + TiDB Cloud(MySQL) 상시 배포
- **개발기간** · `2026.11 ~ 2026.12` (개인 프로젝트)
- **내가 맡은 기능** · 개인 프로젝트로 기획부터 Python 3.12 · Django 5.2 백엔드, React 19 SPA, MySQL(TiDB) 연동, 브라우저 확장(`#capture=`) 및 Docker·Render 배포·테스트(백엔드 13건·프론트 8건·라이브 E2E 25건) 전 과정을 직접 구현했습니다.

`Python 3.12` · `Django 5.2` · `React 19` · `MySQL / TiDB` · `Gemini API` · `Docker` · `Render`

[![정보처리기사 오답노트 저장소](https://img.shields.io/badge/%EC%A0%80%EC%9E%A5%EC%86%8C-24292f?style=for-the-badge&logo=github)](https://github.com/ykim453/jeongcheogi-note-mysql) · [![정보처리기사 오답노트 이용하기](https://img.shields.io/badge/%EC%9D%B4%EC%9A%A9%ED%95%98%EA%B8%B0-0969da?style=for-the-badge)](https://jeongcheogi-note-mysql.onrender.com/)

### 💎 숨은 보석 · 동네 가게 발견 웹앱

- **한줄소개** · 동네 숨은 가게를 지도에서 발견하고 추천·접근성 제보·제휴 쿠폰까지 연결하는 로컬 큐레이션 웹앱입니다.
- **주요기능** · 가게 발견 피드·지도·상세·내 활동 화면, 추천·접근성 제보·점주 승인·제휴 쿠폰 API, 로컬 SQLite 및 Cloudflare Workers & D1 배포
- **개발기간** · `2026.11 ~ 2026.12` (팀 프로젝트)
- **내가 맡은 기능** · React로 가게 발견 피드와 지도 탐색 화면을 만들고, 가게 추천 폼에 카카오 주소 검색 및 동네 자동 입력을 연결했습니다.

`JavaScript` · `React` · `Node.js` · `SQLite` · `Cloudflare Workers & D1`

[![숨은 보석 저장소](https://img.shields.io/badge/%EC%A0%80%EC%9E%A5%EC%86%8C-24292f?style=for-the-badge&logo=github)](https://github.com/ykim453/hidden-gem) · [![숨은 보석 이용하기](https://img.shields.io/badge/%EC%9D%B4%EC%9A%A9%ED%95%98%EA%B8%B0-0969da?style=for-the-badge)](https://yeopgage-swap-demo.buzzytune8193.chatgpt.site/)

### 🌐 K-링고 (K-Lingo) · 한국어 학습 앱

- **한줄소개** · 넷플릭스 스타일 UI로 수준별 코스·영상 클래스·받아쓰기·통화 연습을 오프라인으로 즐기는 한국어 학습 앱입니다.
- **주요기능** · 수준별 12개 코스·오늘의 단어 210개·영상 클래스 3개·통화 연습 3시나리오(WAV 132개·MP4 3개·SVG 15개 내장), Levenshtein 문자 단위 받아쓰기 자동 채점 및 오프라인 문장 교정, Android APK 및 웹 동시 빌드 지원
- **개발기간** · `2026.11 ~ 2026.12` (개인 프로젝트)
- **내가 맡은 기능** · 개인 프로젝트로 넷플릭스 스타일 5탭 UI/UX 설계, Flutter 3.38 · Dart 3.10 오프라인 앱 구현, 한글 받아쓰기 채점·규칙 교정 엔진, 로컬 학습 기록 영속화 및 테스트(10건)·APK/Web 릴리즈 빌드 전 과정을 직접 구현했습니다.

`Flutter` · `Dart` · `Android` · `Web`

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
