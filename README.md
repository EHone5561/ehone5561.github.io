# ehone5561.github.io

개인 포트폴리오 사이트. **빌드 도구도, 프레임워크도, 패키지 매니저도 쓰지 않은 단일 페이지 정적 사이트**입니다.
마크업·스타일·스크립트가 `index.html` 한 파일에 들어 있고, 5개 언어 전환은 자체 스크립트(`i18n.js` + `i18n-data.js`)가
런타임에 처리합니다. `main` 브랜치 루트를 GitHub Pages가 그대로 서빙하므로, 파일을 고쳐 푸시하면 그것이 곧 배포입니다.

- 배포 주소: <https://ehone5561.github.io>
- 지원 언어: 한국어(HTML 원본) · English · 日本語 · 简体中文 · 繁體中文
- 페이지 구성(한 페이지 스크롤): `#about` → `#interest` → `#projects` → `#contact`

---

## 🛠 기술 스택

| 영역 | 사용한 것 | 비고 |
| --- | --- | --- |
| 마크업 | HTML5 | `index.html` 단일 문서, 시맨틱 태그 + `aria-*` |
| 스타일 | 순수 CSS | `<style>` 인라인(약 440줄), CSS 변수 · Grid/Flex · `clamp()` |
| 스크립트 | 바닐라 JavaScript (ES6+) | 인라인 IIFE 1개 + `i18n.js`, 의존성·트랜스파일 없음 |
| 애니메이션 | `requestAnimationFrame` + `scroll`(passive) | CSS transition, `IntersectionObserver` 보조 |
| 다국어 | 자체 i18n 엔진 | 외부 라이브러리 없음. `i18n-data.js` 사전 사용 |
| 폰트 | Pretendard Variable (jsDelivr CDN), Google Fonts | 언어별 폰트는 전환 시 동적 로드 |
| 이미지 | WebP 9개 | `assets/`, hero 이미지는 `preload` |
| 빌드 | **없음** | `package.json`·번들러·후처리 없음, 소스가 곧 산출물 |
| 배포 | GitHub Pages (branch source) | `main` / 루트, GitHub Actions 워크플로우 없음 |

---

## 🗂 저장소 구조

```
ehone5561.github.io/
├── index.html          # 사이트 전체 — 마크업 + 인라인 CSS + 인라인 JS (약 1,060줄)
├── i18n.js             # 다국어 적용 엔진 (번역 대상 수집·치환, 언어 전환 UI)
├── i18n-data.js        # 번역 사전 (en / ja / zh-Hans / zh-Hant, 언어당 135개 키)
├── assets/             # WebP 이미지 9개 (hero 3장, 본문 1장, 프로젝트 5장)
└── legacy/             # 이전 멀티페이지 버전 (아래 표 참고, 현재 사이트에서 링크하지 않음)
```

| 경로 | 역할 |
| --- | --- |
| `index.html` | 사이트의 전부. 14–452줄이 `<style>`, 823줄부터 `i18n` 스크립트 로드와 인라인 스크립트 |
| `i18n.js` | 페이지의 한국어 텍스트를 찾아 사전 키로 바꾸고, 언어 선택 메뉴와 저장(`localStorage`)을 담당 |
| `i18n-data.js` | `window.I18N = { en: {...}, ja: {...}, "zh-Hans": {...}, "zh-Hant": {...} }` 형태의 사전 |
| `assets/campus-day.webp` | hero 1장면(낮) — `<link rel="preload">` 대상 |
| `assets/campus-sunset.webp` | hero 낮→노을 크로스페이드, outro 시작 장면 |
| `assets/campus-night.webp` | outro 노을→밤 크로스페이드 |
| `assets/corridor.webp` | 본문 패럴랙스 사진 |
| `assets/davinci-online.webp`, `dorobus-drawing.webp`, `jlpt-n1.webp`, `muna.webp`, `picar.webp` | 프로젝트 타임라인 카드 이미지 |
| `index.html` 내 `.art` 피겨 | 스크린샷이 없는 카드용 CSS 전용 일러스트(터미널, 채팅, 플로우 등) — 이미지 파일 없이 DOM/CSS로 그림 |
| `legacy/index.html` | 이전 버전 홈(카드형 진입 페이지) |
| `legacy/css/main.css` | 이전 버전 통합 스타일시트(다크 모노크롬, 261줄, `@view-transition` 사용) |
| `legacy/about/`, `legacy/ai-engineer/`, `legacy/contact/` | 이전 버전 각 페이지 |
| `legacy/blog/index.html` | 마크다운 블로그 뷰어 — `posts.json` 목록 + `marked@11`(CDN)으로 본문 렌더 |
| `legacy/blog/posts.json`, `legacy/blog/posts/*.md` | 글 메타데이터와 본문 |
| `legacy/todo/index.html` | 할 일 체크리스트 뷰어 — `todos.json` + 동일한 마크다운 렌더 방식 |
| `legacy/todo/todos.json`, `legacy/todo/todo/*.md` | 할 일 메타데이터와 본문 |
| `legacy/README.md` | 이전 버전 기준으로 작성된 설명 문서(현재 구조와 다름) |

`legacy/`는 삭제하지 않고 경로만 남겨 둔 상태라 `https://ehone5561.github.io/legacy/`로 직접 접근하면 그대로 열립니다.
루트 사이트 어디에서도 `legacy/`로 링크하지 않습니다.

---

## 🌐 다국어(i18n) 동작 방식

번역 키를 HTML에 심지 않고, **한국어 원문 자체를 키로 쓰는** 방식입니다.

1. **대상 수집** — `document.body`를 `TreeWalker`로 훑어 한글(`/[가-힣]/`)이 들어간 텍스트 노드의 부모 요소를 모으고,
   그중 가장 바깥 요소만 남깁니다(`<strong>` 같은 인라인 강조는 문단과 함께 이동). `script`/`style`/`[data-no-i18n]`은 제외합니다.
2. **키 생성** — 요소의 `innerHTML`에서 공백을 정규화하고 인라인 `<svg>`를 `{svg}`로 치환한 문자열이 키입니다.
   그래서 사전 키가 `"안녕하세요, <span>윤태원</span>입니다."`처럼 마크업을 그대로 포함합니다.
3. **치환** — 선택한 언어의 사전에서 키를 찾아 `innerHTML`을 교체하고, `{svg}` 자리에는 원래 SVG 마크업을 순서대로 되돌려 넣습니다.
   아이콘은 언어와 무관하게 유지됩니다. 사전에 키가 없으면 한국어 원문으로 폴백합니다.
4. **텍스트 외 대상** — `alt`, `aria-label`, `title` 속성과 `<title>`, `meta[name="description"]`도 같은 사전으로 번역합니다.
5. **선택 유지** — 우상단 유리 알약형 메뉴(ko/en/ja/zh-Hans/zh-Hant)에서 고르면 `localStorage['lang']`에 저장하고,
   `?lang=xx` 쿼리 파라미터가 있으면 그것을 우선합니다. URL은 `history.replaceState`로 갱신(리로드 없음), `<html lang>`도 함께 바뀝니다.
6. **언어별 폰트** — 일본어는 Noto Sans/Serif JP, 중국어 간체는 SC, 번체는 TC를 전환 시점에 `<link>`로 추가합니다(Pretendard가 못 덮는 글자 대응).
7. **전환 후 처리** — `i18n:change` 커스텀 이벤트를 발생시켜, 스크롤 애니메이션이 문장 단어 분할과 하이라이트 요소를 다시 계산하게 합니다.

사전에는 `ko` 블록이 없습니다. 한국어는 HTML 원본이 기준값이고, 다른 4개 언어만 사전을 가집니다.
사전 규모는 언어당 135개 키(키 목록은 `i18n.js`의 `window.__i18nKeys()`로 추출 가능)이며, 4개 언어 모두 같은 키 집합을 갖습니다.

### 문구를 고칠 때

- 한국어: `index.html`의 해당 문구를 직접 수정
- 다른 언어: `i18n-data.js`에서 **한국어 원문 문자열 그대로**를 키로 찾아 값만 수정
- 새 문구 추가: `index.html`에 한국어를 먼저 쓰고, 4개 언어 블록에 같은 키를 추가(빠뜨린 언어는 한국어로 표시됨)
- 키가 어긋나면 그 문장만 번역이 적용되지 않으므로, 문구를 고칠 때는 양쪽을 같이 볼 것

---

## ✨ 화면 · 인터랙션 구현

모든 효과는 하나의 `requestAnimationFrame` 루프에서 스크롤 진행도로 계산합니다(`scroll` 리스너는 `passive`, `ticking` 플래그로 프레임 중복 방지).

| 구현 | 방식 |
| --- | --- |
| hero "캠퍼스의 하루" | `height:180vh` + `position:sticky` 스테이지. 진행도에 따라 낮→노을 이미지 `opacity`, 이미지 `scale`/`translate`를 CSS 변수로 주입 |
| outro(연락) | hero의 거울 구조. 아래에서 절반 속도로 진입한 뒤 노을→밤으로 크로스페이드 |
| 소개 문장 채우기 | 문장을 단어 `<span>`으로 쪼개 두고 뷰포트 중앙을 지날 때 순서대로 `.lit` 적용. 일본어·중국어는 공백이 없어 `Intl.Segmenter`로 분절 |
| 프로젝트 타임라인 | 세로 진행선 `--p`(0~1)와 각 항목 점의 화면 위치를 비교해 `.on`(현재)·`.seen`(통과) 부여 |
| 숫자 카운터 | `data-count` 값까지 1.4초, `1-(1-k)^4` 이징으로 `requestAnimationFrame` 카운트업(1회만) |
| 기술 스택 marquee | 두 줄이 각각 `data-dir="-1"`/`"1"`로 스크롤에 따라 반대 방향 이동 |
| 배경 도형 `.drift` | 시드 기반 LCG(`seed*16807 % 2147483647`)로 데스크톱 22개·모바일(640px 미만) 12개 생성, 스크롤에 따라 세로 순환 |
| 등장 리빌 | `[data-rv]` 요소가 뷰포트 90% 지점을 지나면 `.seen`, `--d` 인덱스로 90ms씩 순차 지연 |
| 사진 슬라이드 | 타임라인/본문 사진이 좌우 교대로 진입(`--sx`, `--sr`, `--so`, `--si`) |
| 레이아웃 | 1024px 이상 2단(좌측 sticky 사이드바 4 : 본문 7), 미만이면 1단으로 접힘. 사이드바 항목도 모바일에서 리빌 대상으로 승격 |
| 모바일 주소창 대응 | `100vh`가 주소창에 따라 흔들리는 문제를 피하려고 sticky 스테이지의 실제 높이를 측정해 기준 높이로 사용 |
| 내비게이션 표시 | `IntersectionObserver`(`rootMargin:-40% 0px -55% 0px`)로 현재 섹션 링크에 `aria-current` |
| 접근성 | 본문 건너뛰기 링크, `aria-label`/`aria-expanded`, 포커스 링, `prefers-reduced-motion`에서 애니메이션·카운터·단어 분할을 생략하고 최종 상태로 표시 |

---

## 🚀 로컬에서 실행하기

빌드 단계가 없으므로 저장소를 받아 바로 열면 됩니다.

```bash
git clone https://github.com/EHone5561/ehone5561.github.io.git
cd ehone5561.github.io
python3 -m http.server 8000
# → http://localhost:8000/
```

- 루트 페이지는 외부 데이터를 `fetch`하지 않아 `index.html`을 파일로 직접 열어도 렌더되지만, `?lang=` 쿼리와 상대 경로 확인을 위해 로컬 서버 사용을 권장합니다.
- `legacy/` 페이지는 `posts.json`·`todos.json`과 마크다운을 `fetch`하므로 **로컬 서버가 필요합니다**(`file://`에서는 목록이 비어 보임). 같은 서버에서 `http://localhost:8000/legacy/`로 확인하세요.
- 인터넷이 필요한 부분은 CDN 폰트(Pretendard, Google Fonts)와 `legacy`의 `marked@11`뿐입니다.

---

## 📦 배포

- GitHub Pages가 **`main` 브랜치 루트(`/`)** 를 그대로 서빙합니다. Pages 설정은 `source: main /`이며 `build_type: legacy`(Jekyll을 거치지 않는 정적 서빙 — 이 저장소의 `legacy/` 폴더와는 무관한 GitHub 쪽 명칭), HTTPS 강제, 커스텀 도메인 없음.
- GitHub Actions 워크플로우는 없습니다(`.github/` 디렉터리 자체가 없음). 빌드·최소화·이미지 최적화 단계도 없으므로 **소스 파일이 배포 파일**입니다.
- 배포 흐름: `main`에 푸시 → Pages가 루트 파일을 재게시 → `https://ehone5561.github.io` 반영.
- `legacy/`, `assets/` 등 하위 경로도 같은 방식으로 그대로 공개됩니다.

---

## 📄 라이선스

별도 `LICENSE` 파일은 없습니다. 코드와 이미지의 사용 조건은 저장소 소유자에게 문의하세요.
