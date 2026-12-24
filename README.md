# Odds Note

종목·테마 흐름 분석 노트. `index.html`의 왼쪽 메뉴에서 주제를 고르면 오른쪽에 해당 분석 페이지가 열립니다.

## 구조

- `index.html` — 왼쪽 메뉴 + 본문(iframe). 메뉴 목록은 `pages.json`에서 읽어요.
- `pages.json` — 메뉴 항목 목록 (id, group, title, desc, date, file).
- `pages/` — 주제별 단독 HTML 페이지 (각각 자체 완결형).

주소는 `#id`로 공유할 수 있어요. 예: `/#rare-earth`

## 새 주제 추가

1. `pages/<id>.html`에 페이지 파일을 넣는다.
2. `pages.json`의 `pages`에 항목을 추가한다 (같은 group끼리 모아 두고, 새 항목은 그 그룹의 맨 위).
3. 커밋·푸시하면 GitHub Pages가 반영한다.
