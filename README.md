# Odds Note

종목·테마 흐름 분석 노트 (에디토리얼 스타일). `index.html`의 왼쪽 메뉴에서 시기를 고르고 주제를 누르면 오른쪽에 해당 분석 페이지가 열립니다.

## 구조

- `index.html` — 왼쪽 메뉴 + 본문(iframe). 메뉴 목록은 `pages.json`에서 읽어요. 수정할 일이 거의 없어요.
- `pages.json` — 메뉴 항목 목록 (`id`, `group`, `title`, `date`, `file`, 선택 `series`).
- `pages/` — 주제별 단독 HTML 페이지.
- `editorial.css` — 모든 글이 함께 쓰는 테마. 색은 맨 위 `:root` 변수에서만 바꿔요. (메뉴 색은 `index.html` 안에 있어요.)
- 다크 테마 — 위쪽 `다크` 버튼으로 전환하고 브라우저에 저장돼요. 글 색은 `editorial.css`의 `:root[data-theme=dark]`, 메뉴 색은 `index.html`의 같은 규칙에서 바꿔요. 새 탭에서도 다크로 보이게 하려면 글 `<head>`에 `pages/kki-hypothesis.html`의 첫 `<script>` 줄을 넣어요.
- 면책 문구 — 메뉴 화면은 `index.html`의 `#foot`에 늘 보이고, 새 탭으로 연 글은 `editorial.css`의 `body::after`가 맨 아래에 보여줘요. 글마다 따로 쓰지 않아요.
- `fonts/` — 제목 Noto Serif KR, 본문 Pretendard (둘 다 SIL OFL 1.1). 모든 페이지가 `fonts/fonts.css`를 쓰고, 필요한 글자 조각만 내려받아요.

## 메뉴 동작

- 시기 선택: 연도 ◀▶ + 전체 / 상반기 / 하반기 / 1~4분기. 각 버튼에 글 개수가 보여요.
- 목록은 선택한 시기의 글을 최신순으로, 월별 접이식 묶음으로 보여줘요 (글이 40개를 넘으면 최신 달과 지금 보는 글의 달만 펼침).
- 주소 `#id`로 글을 공유할 수 있어요. 예: `/#rare-earth`
- 상단 ◀ ▶ 버튼은 더 오래된 / 더 최근 글로 이동해요.
- 목록 위 버튼으로 보기 방식을 바꿔요. `날짜순`(기본)은 모든 글을 한 줄씩, `묶어보기`는 종목 분석/테마 분석으로 묶고 같은 `series` 글(예: `"series": "LG CNS"`)이 2개 이상이면 하위 묶음으로 한 번 더 모아요. 고른 방식은 브라우저에 저장돼요.
- 상단 하트 버튼은 좋아요예요. 여러 번 누르면 누른 만큼 올라가요. 수는 글 `id`별로 외부 무료 카운터 Abacus(`abacus.jasoncameron.dev`)에 저장돼서, 글 `id`를 바꾸면 0부터 다시 시작해요. 약 5개월 반(168일) 동안 아무도 열지 않은 글의 수는 지워져요.

## 새 주제 추가

1. `pages/<id>.html`에 페이지 파일을 넣는다 (`../fonts/fonts.css`와 `../editorial.css`를 연결하고 색은 `var(--up)` 같은 변수로 쓴다. 뼈대는 `<section class="sec"><h2>소제목</h2><div class="con">내용</div></section>`).
2. `pages.json`의 `pages`에 `id, group("종목 분석", "테마 분석", "시장 분석", "특집" 중 하나), title, date(YYYY-MM-DD), file` 항목을 추가한다.
3. 커밋·푸시하면 GitHub Pages가 반영한다.
