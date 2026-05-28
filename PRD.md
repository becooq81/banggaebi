# 방깨비(BangGaebi) Product Requirements Document (PRD)

방탈출 모임 플래닝 웹 애플리케이션

---

## 1. 문서 개요 (Document Overview)

| 항목 | 내용 |
|------|------|
| **문서 제목** | 방깨비(BangGaebi) PRD v1.0 |
| **제품 코드명** | BangGaebi |
| **버전** | 1.0.0 |
| **작성일** | 2026-05-23 |
| **상태** | Draft → Review |
| **문서 목적** | 방탈출 모임 플래닝 SPA의 핵심 기능, 기술 요구사항, 일정을 정의 |
| **범위** | MVP v1.0의 기능 명세, 데이터 모델, AI 연동, UI/UX 가이드라인 |

---

## 2. 제품 개요

### 2.1 제품명
- **공식명**: 방깨비 (BangGaebi)
- **부제**: "친구들과의 방탈출, 이제 깨비처럼 빠르고 똑똑하게"
- **콘셉트**: 한국 도깨비(깨비) 모티프 + 방(房) → 방탈출의 미스터리한 느낌

### 2.2 문제 정의
그룹 방탈출을 가려고 모일 때, ① 모두 가능한 날짜 찾기, ② 그 날짜에 예약 가능한 업체/테마 찾기, ③ 모두가 좋아할 테마 합의 — 이 3단계가 분절되어 있어 평균 2~3일이 소요되고, 모임이 무산되는 경우가 많다.

---

## 3. 핵심 기능 요구사항

### F1. 모임 생성
- 모임명, 설명, 날짜 범위, 주최자 닉네임 입력
- localStorage에 UUID v4 기반 고유 ID로 저장
- AC: 필수 필드 미입력 시 제출 버튼 비활성화

### F2. 고유 링크 생성 및 공유
- URL 형식: `{origin}/index.html#/meeting/{meetingId}`
- 클립보드 복사 버튼 + 토스트 알림
- URL 해시 변경 시 해당 모임 페이지 자동 로드

### F3. 참가자 가능 날짜 입력
- 닉네임만 입력하면 접근 가능 (회원가입 없음)
- 캘린더 그리드에서 다중 날짜 선택 (토글)
- 동일 닉네임 중복 시 수정 옵션 제공

### F4. 공통 가능 날짜 자동 계산
- 모든 참가자 가능 날짜의 교집합 자동 계산
- 공통 날짜: 보라색, 부분 가능: 연보라, 불가: 회색
- 공통 날짜 0개 시 "가장 많이 겹치는 날짜 Top 3" 표시

### F5. 방탈출 테마 목록 및 필터링
- 25개 가상 테마 (장르, 난이도, 인원, 소요시간, 가격, 지역)
- 장르/지역/난이도/인원/가격 다중 필터 + 정렬
- 좋아요(♥) 토글 기능

### F6. 테마 상세 모달
- 모든 정보 + 예약 가능 시간대 표시
- "이 모임에 추가" 버튼

### F7. 좋아요(♥) 기능
- localStorage에 저장
- 토글 애니메이션 (♥ 펄스)
- "내 좋아요" 페이지 제공

### F8. 예약 가능 방탈출 매칭
- 공통 날짜 기준 예약 가능 테마 자동 필터링
- 가능 시간대 뱃지 표시 (예: "5/28 19:00")
- 권장 인원 불일치 시 경고 표시

### F9. AI 채팅 어시스턴트 "깨비"
- OpenRouter API: `deepseek/deepseek-v4-flash:free`
- Fallback: OpenAI `gpt-4o-mini`
- 시스템 컨텍스트: 참가자 수, 공통 날짜, 좋아요 테마, 예약 가능 테마
- 제안 버튼: "테마 추천해줘", "최적 날짜는?", "쉬운거 알려줘"

### F10. 브라우저 알림
- 좋아요 테마의 예약 가능 날짜 D-3, D-2, D-1 알림
- 권한 거부 시 인앱 알림 배지로 대체
- 동일 알림 24시간 중복 방지

### F11. 알림 목록
- 헤더 종 아이콘 + 미확인 카운트
- 드롭다운으로 최근 10개 표시

---

## 4. 기술 스택

| 레이어 | 기술 |
|--------|------|
| 마크업 | HTML5 (단일 index.html) |
| 스타일 | CSS3 (Custom Properties, Grid, Flexbox) |
| 로직 | Vanilla JavaScript (ES2022, IIFE 패턴) |
| 라우팅 | URL Hash 기반 (`#/meeting/:id`, `#/themes`, `#/likes`) |
| 저장소 | localStorage (JSON 직렬화) |
| AI | OpenRouter API (deepseek/deepseek-v4-flash:free) → Fallback: OpenAI |
| 알림 | Web Notification API |
| 배포 | 정적 단일 HTML 파일 |

---

## 5. 데이터 모델 (localStorage)

```javascript
// banggaebi:meetings
{
  "{meetingId}": {
    "id": "uuid-v4",
    "name": "string",
    "description": "string",
    "dateRange": { "start": "YYYY-MM-DD", "end": "YYYY-MM-DD" },
    "hostNickname": "string",
    "createdAt": "ISO-8601",
    "participants": [
      { "nickname": "string", "availableDates": ["YYYY-MM-DD"], "submittedAt": "ISO-8601" }
    ],
    "chatHistory": [
      { "role": "user|assistant", "content": "string", "timestamp": "ISO-8601" }
    ]
  }
}

// banggaebi:likes → ["themeId-1", ...]
// banggaebi:notifications → [{ id, themeId, type, message, createdAt, read }]
// banggaebi:settings → { darkMode, notificationPermission }
```

---

## 6. 방탈출 가상 데이터

- 업체 10개 (홍대 3, 강남 3, 신촌 2, 건대 1, 강북 1)
- 업체당 2~3개 테마 → 총 25개
- 장르: 공포, 미스터리, 판타지, 어드벤처, 로맨스, 추리, SF
- 각 테마 30일치 예약 가능 데이터

---

## 7. AI API 명세

### OpenRouter
- Endpoint: `https://openrouter.ai/api/v1/chat/completions`
- Model: `deepseek/deepseek-v4-flash:free`
- Headers: `Authorization: Bearer {OPENROUTER_API_KEY}`, `HTTP-Referer`, `X-Title: BangGaebi`

### 에러 처리
| 코드 | 동작 |
|------|------|
| 401/403 | OpenAI fallback |
| 429 | 30초 후 재시도 |
| 500+ | OpenAI fallback |
| Timeout (10s) | OpenAI fallback |

---

## 8. UI/UX 가이드라인

### 디자인 콘셉트
- 무드: 미스터리 + 활기 (방탈출 + 도깨비)
- 기본: 다크 모드

### 컬러 팔레트
| 역할 | HEX |
|------|-----|
| Primary (깨비 보라) | `#7C3AED` |
| Accent (형광 시안) | `#06FFA5` |
| Background Dark | `#0F0A1E` |
| Surface Dark | `#1E1535` |
| Text Primary Dark | `#F3F0FF` |

### 마이크로 인터랙션
- 좋아요 클릭: ♥ 확대/축소 + 파티클
- 모임 생성 완료: 컨페티 + 도깨비 이모지
- AI 응답: 슬라이드 업 + 바운스
- 공통 날짜 발견: 캘린더 셀 글로우 펄스

### 반응형 브레이크포인트
- Mobile < 640px: 1 column, 하단 탭바
- Tablet 640~1024px: 2 column
- Desktop > 1024px: 3 column, 사이드 패널
