# 기초 요소

## 색

| 토큰 | 값 | 용도 |
|---|---|---|
| `--color-bg` | `#FAF8F4` | 페이지 배경 (따뜻한 흰색) |
| `--color-surface` | `#FFFFFF` | 카드, 떠 있는 면 |
| `--color-surface-muted` | `#F1EEE7` | 구분되는 섹션 배경 |
| `--color-text` | `#1F1D1A` | 본문, 제목 |
| `--color-text-muted` | `#5E5A53` | 보조 설명, 캡션 |
| `--color-border` | `#E3DED4` | 구분선, 카드 테두리 |
| `--color-accent` | `#2F5D50` | 주요 버튼, 링크, 강조 (짙은 초록) |
| `--color-accent-hover` | `#244A40` | 강조색 hover |
| `--color-accent-soft` | `#E4EEEA` | 강조색 옅은 배경 (배지, 아이콘 바탕) |

- 강조색 위 글자는 `#FFFFFF`를 씁니다.
- 순수 검정(`#000`)과 순수 회색은 쓰지 않습니다.
- 그라디언트는 쓰지 않습니다.

## 글꼴

- 글꼴: `"Pretendard", -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Noto Sans KR", "Malgun Gothic", sans-serif`
- 한글 본문은 `word-break: keep-all`을 적용합니다.

| 단계 | 크기 | 굵기 | 줄 높이 | 용도 |
|---|---|---|---|---|
| Display | `clamp(2.25rem, 5vw, 3.5rem)` | 700 | 1.2 | 첫 화면 제목 (페이지당 1개) |
| H2 | `clamp(1.625rem, 3vw, 2rem)` | 700 | 1.3 | 섹션 제목 |
| H3 | `1.25rem` | 600 | 1.4 | 카드 제목 |
| Body | `1.0625rem` | 400 | 1.7 | 본문 |
| Small | `0.875rem` | 500 | 1.5 | 라벨, 캡션, 푸터 |

- 제목 글자 간격은 `-0.02em`, 본문은 기본값입니다.
- 섹션 위의 작은 라벨(eyebrow)은 Small, 강조색, 굵기 600으로 씁니다.

## 간격

4px 단위 척도만 씁니다.

`4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 96 · 128`

- 섹션 위아래 여백: 데스크톱 96px, 모바일 64px
- 카드 안쪽 여백: 32px (모바일 24px)
- 카드 사이 간격: 24px

## 레이아웃

- 콘텐츠 최대 너비 1080px, 좌우 여백 24px
- 본문 텍스트 블록 최대 너비 680px
- 중단점: 모바일 `< 720px`, 데스크톱 `≥ 720px`
- 카드 묶음은 데스크톱 3열, 모바일 1열

## 모서리와 그림자

- 모서리: 작은 요소 8px, 카드 16px, 버튼은 완전히 둥글게(`999px`)
- 그림자는 hover 때만 `0 8px 24px rgba(31, 29, 26, 0.08)`을 씁니다. 평상시에는 테두리로 구분합니다.

## 움직임

- 전환 시간 150~200ms, `ease-out`
- `prefers-reduced-motion: reduce`일 때 움직임을 끕니다.
