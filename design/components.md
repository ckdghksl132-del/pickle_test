# 구성 요소

## 상단 내비게이션

- 높이 64px, 배경은 `--color-bg`에 아래 테두리 1px `--color-border`
- 스크롤해도 위에 붙어 있습니다(`position: sticky`).
- 왼쪽에 사이트 이름(굵기 700), 오른쪽에 섹션 링크와 주요 버튼 1개
- 모바일에서는 섹션 링크를 숨기고 주요 버튼만 남깁니다.

## 버튼

| 종류 | 배경 | 글자 | 테두리 |
|---|---|---|---|
| Primary | `--color-accent` | `#FFFFFF` | 없음 |
| Secondary | 투명 | `--color-text` | 1px `--color-border` |

- 높이 48px(작은 버튼 40px), 좌우 여백 24px, 글자 Small보다 한 단계 큰 `1rem` / 600
- hover: Primary는 `--color-accent-hover`, Secondary는 배경 `--color-surface-muted`
- 포커스: `outline: 2px solid var(--color-accent); outline-offset: 3px`
- 한 화면 영역에 Primary 버튼은 하나만 둡니다.

## 카드

- 배경 `--color-surface`, 테두리 1px `--color-border`, 모서리 16px, 안쪽 여백 32px
- 위에서부터: 아이콘(48px 원, `--color-accent-soft` 바탕) → H3 → 본문(`--color-text-muted`)
- hover 시 그림자를 주고 2px 위로 이동합니다.

## 섹션 머리

- 위에서부터: eyebrow 라벨 → H2 → 설명 문단(선택)
- 라벨과 제목 사이 12px, 제목과 설명 사이 16px, 머리와 본문 사이 48px

## 링크

- 본문 링크는 `--color-accent`, 밑줄을 둡니다(`text-underline-offset: 3px`).

## 푸터

- 배경 `--color-surface-muted`, 위아래 여백 48px
- 글자 Small, `--color-text-muted`
