# 메인 화면

`index.html`의 섹션 순서, 콘텐츠 구조, 반응형 동작, 접근성 기준을 정의합니다. 기초 토큰과 공통 구성 요소는 [foundations.md](foundations.md)와 [components.md](components.md)를 따릅니다.

## 개선 방향

- **첫 화면의 시각적 중심 확보**: 텍스트만 있는 히어로에 정적 결과물 프리뷰 카드를 더해 서비스 성격을 즉시 전달합니다.
- **신뢰 요소 보강**: 진행 방식과 연락 섹션 사이에 작업 원칙(또는 진행 기준) 요약을 배치해 문의 전 판단 근거를 제공합니다.
- **연락 전환 단순화**: `mailto:` 링크만 있는 연락 섹션에 이메일 복사 보조 동작과 응답 기준을 함께 표시합니다.
- **리듬 유지**: 배경색은 `--color-bg`와 `--color-surface-muted`를 번갈아 사용해 시각적 구분을 명확히 합니다.

## 섹션 구성과 순서

| 순서 | 섹션 (`id`) | 배경 토큰 | 핵심 역할 |
|---|---|---|---|
| 1 | 상단 내비게이션 | `--color-bg` | 브랜드, 섹션 이동, 문의 바로가기 |
| 2 | 히어로 (`#top`) | `--color-bg` | 핵심 가치 제안, 결과물 프리뷰, CTA |
| 3 | 하는 일 (`#work`) | `--color-surface-muted` | 제공 범위 3가지 요약 |
| 4 | 진행 방식 (`#process`) | `--color-bg` | 3단계 협업 흐름과 예상 일정 |
| 5 | 작업 기준 (`#principles`) | `--color-bg` | 속도·접근성·유지보수 약속 |
| 6 | 연락 (`#contact`) | `--color-surface-muted` | 이메일 문의, 주소 복사, 응답 안내 |
| 7 | 푸터 | `--color-surface-muted` | 저작권, 맨 위로 이동 |

## 섹션별 상세 규격

### 1. 상단 내비게이션

- **마크업**: `<header>` 내부 `<nav aria-label="주요 메뉴">`
- **구성**: 왼쪽 사이트 이름(`작은 작업실`), 오른쪽 링크(`하는 일`, `진행 방식`, `연락`) + Primary 소형 버튼(`문의하기`, 높이 40px)
- **데스크톱 (≥720px)**: 높이 64px, `position: sticky`, 하단 테두리 `1px solid var(--color-border)`
- **모바일 (<720px)**: 섹션 링크는 숨기고 사이트 이름과 `문의하기` 버튼만 표시
- **접근성**: 문서 최상단에 키보드 사용자용 "본문으로 건너뛰기" 링크(`.skip-link`)를 두고 포커스 시 노출

### 2. 히어로 (`#top`)

현재 텍스트 단일 컬럼 구조에서 데스크톱 2열 구조로 변경해 첫 화면의 밀도와 이해도를 높입니다.

- **마크업**: `<section id="top">` (페이지 유일의 `<h1>` 포함)
- **왼쪽 영역 (텍스트, 최대 너비 680px)**
  - eyebrow: `작은 팀을 위한 웹 제작` (Small, `--color-accent`, 굵기 600)
  - `<h1>`: `꼭 필요한 것만 담은 단단한 웹사이트` (Display, `word-break: keep-all`)
  - 설명 문단: 2줄 이내, `--color-text-muted`, Body
  - 버튼 묶음: Primary(`프로젝트 상담하기` → `#contact`) + Secondary(`하는 일 보기` → `#work`), 간격 12px
  - 보조 정보: `보통 2~4주 제작 · 월 2팀만 진행` (Small, `--color-text-muted`)
- **오른쪽 영역 (정적 프리뷰 카드)**
  - 외부 이미지 없이 HTML/CSS만으로 구성한 미니 브라우저 프레임 카드
  - 배경 `--color-surface`, 테두리 `1px solid var(--color-border)`, 모서리 16px, 내부 여백 24px
  - 상단 점 3개(`--color-border`)와 단순한 와이어프레임 블록(`--color-surface-muted`, `--color-accent-soft`)으로 정돈된 결과물 인상을 표현
  - `aria-hidden="true"`를 부여해 스크린 리더가 장식 요소로 건너뛰게 처리
- **반응형**: 데스크톱 2열(`1.15fr 0.85fr`, 간격 48px, 수직 중앙 정렬), 모바일 1열(텍스트 → 프리뷰 카드, 간격 32px)

### 3. 하는 일 (`#work`)

- **마크업**: `<section id="work">` (`aria-labelledby="work-title"`)
- **배경**: `--color-surface-muted`
- **구성**: 섹션 머리(eyebrow `하는 일`, H2, 짧은 설명) + 카드 3개(`내용 정리`, `디자인`, `개발과 공개`)
- **카드 내부**: 48px 원형 아이콘(`--color-accent-soft` 바탕, `--color-accent` 선형 SVG, `aria-hidden="true"`) → H3 → 본문(`--color-text-muted`)
- **보강 요소**: 각 카드 하단에 결과물 1줄 요약 추가 (예: `산출물: 페이지 구성안`, Small, `--color-text-muted`, 위쪽 구분선 `1px solid var(--color-border)`, 간격 16px)
- **반응형**: 데스크톱 3열(간격 24px), 모바일 1열(간격 16px)

### 4. 진행 방식 (`#process`)

- **마크업**: `<section id="process">` (`aria-labelledby="process-title"`) + `<ol>` 순서 목록
- **구성**: 섹션 머리 + 3단계(`01 이야기 나누기`, `02 시안 확인`, `03 다듬고 공개`)
- **단계 스타일**: 위쪽 테두리 `1px solid var(--color-border)`, 안쪽 위 여백 24px, 번호는 Small / `--color-accent` / 굵기 600 / `font-variant-numeric: tabular-nums`
- **보강 요소**: 각 단계 제목 옆 또는 아래에 예상 기간을 1줄로 병기 (예: `1~3일`, `1주`, `1~2주`, Small, `--color-text-muted`)
- **반응형**: 데스크톱 3열(간격 24px), 모바일 1열(간격 32px)

### 5. 작업 기준 (`#principles`)

`진행 방식` 바로 아래에 가벼운 구분선(`1px solid var(--color-border)`)으로 이어지는 신뢰 요약 구간입니다.

- **마크업**: `<section id="principles">` (`aria-labelledby="principles-title"`)
- **배경**: `--color-bg` (위아래 여백은 일반 섹션과 동일)
- **구성**: 2열(좌: 섹션 머리 / 우: 3개 약속 목록)
  - 약속 항목: `외부 라이브러리 최소화`, `모바일·키보드 기본 대응`, `공개 후 수정 가이드 제공`
  - 각 항목은 짧은 제목(H3 대신 `--color-text` 굵기 600)과 1줄 설명(`--color-text-muted`)으로 구성
- **반응형**: 데스크톱 2열(`0.8fr 1.2fr`, 간격 48px), 모바일 1열(간격 32px)

### 6. 연락 (`#contact`)

- **마크업**: `<section id="contact">` (`aria-labelledby="contact-title"`)
- **배경**: `--color-surface-muted`
- **구성**: 섹션 머리(중앙 또는 좌측 정렬 중 기존과 동일하게 좌측 정렬 유지) + 액션 묶음
  - Primary 버튼: `이메일 보내기` (`mailto:` 링크)
  - Secondary 버튼: `이메일 주소 복사` (클릭 시 `navigator.clipboard.writeText`로 복사, 버튼 문구를 `복사됨`으로 2초간 전환)
  - 응답 기준 문구: `보통 영업일 기준 2일 안에 답장합니다.` (Small, `--color-text-muted`)
  - 복사 결과 안내: `<span role="status" aria-live="polite" class="sr-only">`로 스크린 리더에 전달
- **반응형**: 버튼 묶음은 데스크톱 가로 배치(간격 12px), 모바일에서는 폭 100% 또는 `flex-wrap: wrap`으로 줄바꿈 허용

### 7. 푸터

- **마크업**: `<footer>`
- **배경**: `--color-surface-muted` (상단 구분선 `1px solid var(--color-border)`)
- **구성**: 왼쪽 `© 2026 작은 작업실`, 오른쪽 `맨 위로` 링크(`#top`, 밑줄 유지)
- **여백**: 위아래 48px, 좌우 24px
- **반응형**: 데스크톱 양끝 정렬, 모바일 세로 배치(간격 12px)

## 접근성 체크리스트

- **명암비**:
  - `--color-text` (`#1F1D1A`) vs `--color-bg` (`#FAF8F4`) / `--color-surface` (`#FFFFFF`): AA 기준(4.5:1) 충족
  - `--color-text-muted` (`#5E5A53`) vs `--color-surface-muted` (`#F1EEE7`): AA 기준(4.5:1) 이상 유지
  - `#FFFFFF` vs `--color-accent` (`#2F5D50`): AA 기준(4.5:1) 충족
- **시맨틱 구조**: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`, `<ol>` 사용. 제목 계층은 `h1` → `h2` → `h3` 순서로 건너뛰지 않음.
- **키보드 포커스**: 모든 버튼·링크에 `outline: 2px solid var(--color-accent); outline-offset: 3px` 적용.
- **모션**: `@media (prefers-reduced-motion: reduce)`에서 `transform` 및 `transition`을 제거.
- **JavaScript 최소화**: 이메일 주소 복사 버튼 1곳에만 최소한의 인라인 스크립트(10줄 내외)를 사용하고, 복사 API 미지원 환경에서도 `mailto:` 버튼으로 정상 동작하게 유지.

## foundations.md와 달라지는 점

### 1. 변경

| 항목 | 변경 전 (`foundations.md`) | 변경 후 (`main.md`) | 이유 |
|---|---|---|---|
| 없음 | — | — | 기존 색·글꼴·간격·모서리·그림자·중단점 토큰을 변경 없이 그대로 사용 |

### 2. 추가

| 구분 | 항목 | 값 / 규칙 | 이유 |
|---|---|---|---|
| 레이아웃 패턴 | 히어로 2열 그리드 | 데스크톱 `grid-template-columns: 1.15fr 0.85fr`, 간격 `48px` | 텍스트와 정적 프리뷰 카드를 나란히 배치해 첫 화면 시각적 중심 확보 |
| 레이아웃 패턴 | 작업 기준 2열 그리드 | 데스크톱 `grid-template-columns: 0.8fr 1.2fr`, 간격 `48px` | 섹션 머리와 3개 약속 목록의 시선 흐름을 단순화 |
| 유틸리티 규칙 | `.sr-only` / `.skip-link` | 시각적으로 숨기되 스크린 리더와 키보드 포커스 시 노출 | 건너뛰기 링크 및 이메일 복사 상태 안내(`aria-live`) 지원 |
| 컴포넌트 변형 | 카드 하단 산출물 줄 | 상단 `1px solid var(--color-border)`, 여백 `16px`, Small 텍스트 | 기존 카드 구조를 유지하면서 제공 결과물을 구체화 |

### 3. 예외

| 항목 | 기존 규칙 | 예외 적용 내용 | 이유 |
|---|---|---|---|
| 히어로 `<h1>` 영역 | 본문 텍스트 블록 최대 너비 `680px` | 히어로 전체 컨테이너는 `1080px` 2열 그리드로 확장하고, 왼쪽 텍스트 영역에만 `max-width: 680px` 적용 | 프리뷰 카드를 함께 배치하면서도 한글 줄 길이를 40~45자 이내로 유지하기 위함 |
| 카드 묶음 열 수 | 카드 묶음은 데스크톱 3열 | 히어로 프리뷰 카드는 단일 카드, 작업 기준 섹션은 2열 목록으로 배치 | 섹션 역할에 맞는 정보 밀도 유지 |
