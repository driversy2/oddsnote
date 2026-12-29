# Odds Note

종목·테마 흐름 분석 노트 (레트로 8비트 스타일). `index.html`의 왼쪽 메뉴에서 시기를 고르고 주제를 누르면 오른쪽에 해당 분석 페이지가 열립니다.

## 구조

- `index.html` — 왼쪽 메뉴 + 본문(iframe). 메뉴 목록은 `pages.json`에서 읽어요. 수정할 일이 거의 없어요.
- `pages.json` — 메뉴 항목 목록 (`id`, `group`, `title`, `date`, `file`, 선택 `series`).
- `pages/` — 주제별 단독 HTML 페이지.
- `fonts/` — 픽셀 폰트 Galmuri (SIL OFL 1.1). 모든 페이지가 `fonts/galmuri.css`를 씁니다.

## 메뉴 동작

- 시기 선택: 연도 ◀▶ + 전체 / 상반기 / 하반기 / 1~4분기. 각 버튼에 글 개수가 보여요.
- 목록은 선택한 시기의 글을 최신순으로, 월별 접이식 묶음으로 보여줘요 (글이 40개를 넘으면 최신 달과 지금 보는 글의 달만 펼침).
- 주소 `#id`로 글을 공유할 수 있어요. 예: `/#rare-earth`
- 상단 ◀ ▶ 버튼은 더 오래된 / 더 최근 글로 이동해요.
- 글은 날짜순으로 한 줄씩 보여요. 같은 `series` 값을 가진 글(예: `"series": "LG CNS"`)이 한 달에 4개 이상일 때만 ■ 묶음으로 모이고, 처음에는 펼쳐져 있어요 (`index.html`의 `SERIES_MIN`).

## 새 주제 추가

1. `pages/<id>.html`에 페이지 파일을 넣는다 (폰트는 `../fonts/galmuri.css`).
2. `pages.json`의 `pages`에 `id, group("종목 분석" 또는 "테마 분석"), title, date(YYYY-MM-DD), file` 항목을 추가한다.
3. 커밋·푸시하면 GitHub Pages가 반영한다.
