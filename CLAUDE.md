# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**방깨비 (BangGaebi)** — 방탈출 모임 플래닝 SPA. 친구들과 날짜를 조율하고, AI 추천을 받아 방탈출 테마를 고르는 단일 HTML 파일 애플리케이션.

## Deployment

이 프로젝트는 **단일 파일 배포**가 목표입니다:
- 모든 HTML, CSS, JavaScript가 `index.html` 하나에 인라인
- 빌드 도구 없음 — 브라우저에서 직접 `index.html`을 열면 동작
- 로컬 테스트: 파일을 브라우저로 열거나, `npx serve .` 또는 VS Code Live Server 사용

## Architecture

### Single-file SPA 구조

`index.html` 내부는 논리적으로 세 영역으로 나뉩니다:

1. **`<style>` 블록** — CSS Custom Properties 기반 디자인 시스템 + 전체 스타일
2. **`<body>` — 여러 `<section id="page-*">` 요소** — 각 라우트에 해당하는 페이지 패널 (CSS `display: none/block`으로 전환)
3. **`<script>` 블록** — IIFE 패턴으로 감싼 JavaScript 모듈들

### 라우팅

URL 해시(`location.hash`) 기반 클라이언트 라우터:
- `#/` — 홈 (모임 생성)
- `#/meeting/:id` — 모임 상세 (날짜 선택 + 공통 날짜 + AI 채팅)
- `#/themes` — 방탈출 테마 탐색
- `#/likes` — 좋아요한 테마 목록
- `hashchange` 이벤트로 라우트 전환, 뒤로가기 지원

### 상태 관리

외부 라이브러리 없이 자체 Pub/Sub 구현:
```javascript
const EventBus = { on(event, fn), emit(event, data), off(event, fn) }
```
페이지 전환, 좋아요 토글, 알림 생성 등 크로스-컴포넌트 이벤트에 사용.

### localStorage 키 규칙

| 키 | 내용 |
|----|------|
| `banggaebi:meetings` | `{ [meetingId]: MeetingObject }` |
| `banggaebi:likes` | `string[]` (themeId 배열) |
| `banggaebi:notifications` | `NotificationItem[]` |
| `banggaebi:settings` | `{ darkMode: boolean, notificationPermission: string }` |

### 가상 데이터

`MOCK_THEMES` 상수 배열에 25개 테마 하드코딩. 각 테마 객체:
```javascript
{
  id, company, themeName, genre: string[],
  difficulty: 1-5, playerCount: {min, max},
  duration, price, location: {district, address},
  description, availability: { "YYYY-MM-DD": ["HH:MM", ...] },
  rating, reviewCount
}
```
`availability`는 현재 날짜 기준 향후 30일 데이터를 앱 초기화 시 동적 생성.

## AI 통합

### OpenRouter (Primary)
```javascript
// Model: deepseek/deepseek-v4-flash:free
fetch('https://openrouter.ai/api/v1/chat/completions', {
  headers: {
    'Authorization': `Bearer ${OPENROUTER_API_KEY}`,
    'HTTP-Referer': location.origin,
    'X-Title': 'BangGaebi'
  }
})
```

### OpenAI (Fallback)
- 401/403/500+/10초 timeout 시 자동 전환
- Model: `gpt-4o-mini`

### API 키 위치
`index.html` 상단 `<script>` 블록 내 상수로 선언:
```javascript
const OPENROUTER_API_KEY = 'sk-or-v1-...';
const OPENAI_API_KEY = 'sk-proj-...';
```
실제 키 값은 프로젝트 루트 `.env` 파일 참조.

### 시스템 프롬프트 컨텍스트 주입
AI 호출 시 현재 모임 상태(참가자 수, 공통 날짜, 좋아요 테마, 예약 가능 테마)를 시스템 메시지에 동적으로 삽입.

## 핵심 알고리즘

### 공통 날짜 계산
```javascript
// 모든 참가자 가능 날짜의 교집합
const commonDates = participants.reduce(
  (acc, p) => acc.filter(d => p.availableDates.includes(d)),
  participants[0]?.availableDates ?? []
);
```

### 예약 가능 매칭
공통 날짜 배열 × 테마 availability 교차 — 공통 날짜에 1개 이상 시간대 있는 테마만 표시.

### 알림 트리거 체크
앱 로드/재방문 시 `checkNotifications()` 실행:
- `banggaebi:likes` 순회
- 각 테마의 `availability` 키 중 오늘 기준 D-3 이내 날짜 있으면 알림 생성
- `banggaebi:notifications`에서 24시간 내 중복 체크 후 차단

## 디자인 시스템

CSS Custom Properties (`--var` 패턴):
```css
--color-primary: #7C3AED;   /* 깨비 보라 */
--color-accent: #06FFA5;    /* 형광 시안 */
--color-bg: #0F0A1E;        /* 배경 (다크) */
--color-surface: #1E1535;   /* 카드/패널 */
--color-text: #F3F0FF;
```
라이트 모드는 `body.light-mode` 클래스로 오버라이드.

반응형: `@media (max-width: 640px)` 모바일, `(max-width: 1024px)` 태블릿.

## 주요 컴포넌트 함수 패턴

모든 UI 컴포넌트는 렌더 함수 패턴:
```javascript
function renderThemeCard(theme, container) { ... }
function renderCalendar(meeting, container) { ... }
function renderChatMessage(role, content, container) { ... }
```
DOM을 직접 생성(`createElement`, `textContent` — XSS 방지 위해 `innerHTML` 최소화).

## 브라우저 알림

```javascript
// 권한 요청 (좋아요 첫 클릭 시)
Notification.requestPermission().then(perm => { ... });

// 권한 거부 시 인앱 배지로 대체
// header의 🔔 아이콘 옆 카운트 숫자로 표시
```
