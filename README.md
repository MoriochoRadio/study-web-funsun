<img src="docs/readme/banner.png" width="100%" alt="study-web-funsun — HTML만으로 만든 5쪽짜리 이야기 사이트 'THE SUN'. 1인, 2020년 1월, HTML을 처음 배우며 만든 학습 기록. 페이지 5개(첫 화면 1 + 단계 페이지 4), 이야기는 4단계 중 1개(나머지 3개는 SECRET 한 줄), HTML 77줄(CSS · JavaScript 없음). 오른쪽 화면은 이야기가 적힌 high school 페이지">

<div align="center">

![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white) ![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?logo=githubpages&logoColor=white) ![Type](https://img.shields.io/badge/학습_기록-2020.01-4A505A)

**한국어** | [English](README.en.md)

</div>

> [!IMPORTANT]
> 2020년 1월, HTML을 처음 배우며 만든 작은 웹사이트를 그대로 남겨 둔 학습 기록입니다. 완성작이 아니어서 단계 페이지 4개 중 1개에만 이야기가 있고, 코드에는 그때의 실수도 남아 있습니다. 페이지 코드는 2020년에 올린 뒤 고치지 않았고, README는 2026년에 썼고, 그 정리에 AI 코딩 도구(Claude)를 함께 썼습니다.

## 한눈에 보기

<table>
<tr><th width="110" align="left">기획 의도</th><td>막 배운 HTML만으로, 한 인물의 이야기를 페이지 여러 장에 나눠 담고 링크로 이어 보자</td></tr>
<tr><th align="left">기간 · 인원</th><td>2020.01 · 1인 · HTML을 처음 배우던 때의 학습 기록 (README는 2026년에 정리)</td></tr>
<tr><th align="left">기술</th><td>HTML (CSS · JavaScript 없음) · GitHub Pages</td></tr>
<tr><th align="left">내 역할</th><td><b>전체 — HTML 페이지 5개 작성 · GitHub에 올려 Pages로 배포</b></td></tr>
<tr><th align="left">주요 결과</th><td>첫 화면 1개와 단계 페이지 4개를 링크로 이은 <b>페이지 5개</b> (HTML 77줄, CSS · JavaScript 없음)<br>이야기가 적힌 것은 4단계 중 <b>1개</b>, 나머지 3개는 SECRET 한 줄<br>2020-01-29에 올려 GitHub Pages로 배포했고 지금도 열림 (2026-12-24 확인)</td></tr>
</table>

<p align="center">
<a href="#1-왜-만들었나">왜 만들었나</a> ·
<a href="#2-무엇을-만들었나">무엇을 만들었나</a> ·
<a href="#3-어떻게-만들었나">어떻게 만들었나</a> ·
<a href="#4-결과와-한계">결과와 한계</a> ·
<a href="#5-리뷰">리뷰</a> ·
<a href="#코드와-실행">코드와 실행</a>
</p>

## 1. 왜 만들었나

HTML을 막 배운 2020년 1월에 만든 사이트입니다. 기초 연습 저장소([study-web-basics](https://github.com/MoriochoRadio/study-web-basics))에 첫 HTML 파일을 올린 지 이틀 뒤였습니다. 첫 화면의 뼈대(자기 자신으로 가는 제목 링크 · 번호 목록 메뉴)는 그 저장소 첫 커밋의 `index.html`과 같은 구조입니다. 2026-05에 올린 [학습 기록](docs/학습_기록.md)은 이 사이트를 코드 학습보다 "내가 만든 페이지로 이야기를 한다"는 쪽의 시도로 적고 있습니다.

| 문제 | 해결 방향 |
|---|---|
| 연습한 링크 구조를 내 이야기에 쓰기 | 연습 저장소의 구조를 가져와 첫 화면의 번호 목록에 링크 4개를 걸고 **파일 5개**를 이음 |
| 이야기를 어떻게 나눠 담을지 | 'THE SUN'이라는 인물의 인생을 **출생 · 초등 · 중등 · 고등 네 단계**로 나누고 단계마다 페이지 하나를 둠 |
| 만든 것을 웹 주소로 보기 | GitHub에 올린 날(2020-01-29) **GitHub Pages**(저장소의 파일을 웹 주소로 내보내 주는 기능) 배포 기록이 남음 |

## 2. 무엇을 만들었나

첫 화면에서 메뉴를 누르면 'THE SUN'이라는 인물의 인생 네 단계 페이지로 넘어가는 사이트입니다. 꾸미는 코드(CSS)와 움직이는 코드(JavaScript) 없이 HTML 태그만으로 되어 있습니다.

<img src="docs/readme/screens.png" width="100%" alt="배포된 사이트의 실제 화면 세 장(2026-12-24 캡처). 1 첫 화면 SUN.html: 링크로 된 제목 THE SUN, 그림 자리(가림), 번호 메뉴 The Birth · The Elementary · The Middle · The High school. 2 메뉴 1 ~ 3번을 누르면 나오는 화면: SECRET 한 줄. 3 메뉴 4번을 누르면 나오는 high school.html: 제목 '역사의 시작, 그의 등장.'과 이야기 세 줄">

<p align="center"><sub>배포된 사이트를 2026-12-24에 캡처한 화면이며, 첫 화면의 그림 자리는 가리고 실었습니다</sub></p>

| 단계 | 하는 일 | 기술 |
|---|---|---|
| **첫&nbsp;화면** `SUN.html` | 제목 THE SUN · 그림 한 장 · 단계 메뉴 4개 | `h1` · `a` · `strong` · `img` · `ol` · `li` |
| **1&nbsp;~&nbsp;3단계** `Birth.html` · `Elementary.html` · `middle.html` | SECRET 한 줄 | `h1` |
| **4단계** `high school.html` | 제목과 이야기 세 줄 | `h1` · `h2` · `strong` · `br` |

다섯 페이지 모두 브라우저 탭에 뜨는 제목은 `Who is SUN?`입니다.

## 3. 어떻게 만들었나

사이트를 이루는 파일은 HTML 5개와 그림 1장이 전부입니다. 첫 화면이 나머지 네 페이지와 그림을 가리키고, 저장소에 올린 파일을 GitHub Pages가 그대로 웹 주소로 내보냅니다.

```mermaid
flowchart LR
    W[HTML 작성<br/>페이지 5개 · 77줄] --> U[GitHub에 올림<br/>2020-01-29]
    U --> P[GitHub Pages 배포<br/>올린 파일 그대로]
    P --> S[첫 화면 SUN.html<br/>제목 · 그림 · 메뉴 4개]
    S --> X[1 ~ 3단계 페이지<br/>SECRET 한 줄]
    S --> H[4단계 high school.html<br/>이야기 세 줄]
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef plain fill:#FFFFFF,stroke:#9AA0A8,stroke-width:1px,color:#2B3038
    class S,H mine
    class W,U,P,X plain
```

<p align="center"><sub>파일은 모두 내가 작성해 올렸고, 빨간 굵은 테두리는 내용을 채운 두 화면입니다</sub></p>

### 내가 한 일

- **페이지 5개 작성** — 첫 화면에 제목 · 그림 · 번호 목록을 넣고, 목록 항목 4개에 단계 페이지로 가는 링크를 걸었습니다. 제목에는 누르면 첫 화면이 다시 열리는 링크를 걸었습니다. 이 뼈대는 이틀 전 연습 저장소에서 쓴 것입니다.
- **이야기** — 인물의 인생을 네 단계로 나누고, 고등학교 단계에 제목과 세 줄을 적었습니다. 나머지 세 단계는 SECRET 한 줄로 두었습니다.
- **배포** — 2020-01-29에 GitHub 웹 화면에서 파일을 올렸고, 같은 날의 GitHub Pages 배포 기록이 남아 있습니다.
- **README** — 2026-05에 설명을 올렸고, 2026-08 · 12의 정리에는 AI 코딩 도구(Claude)를 함께 썼습니다. 페이지 코드는 2020년 이후 바뀌지 않았습니다.

<table>
<tr><th width="70" align="left">상황</th><td>2026-12에 AI 코딩 도구(Claude)로 README를 정리하던 중, 배포 주소(<code>moriochoradio.github.io/study-web-funsun/</code>)의 첫 화면이 작품이 아니라 README인 것이 확인됐습니다. 첫 화면 파일 이름이 <code>index.html</code>이 아니라 <code>SUN.html</code>이기 때문입니다.</td></tr>
<tr><th align="left">한 일</th><td>2020년 코드는 고치지 않았고 <code>index.html</code>도 새로 만들지 않았습니다. README '코드와 실행' 표에 페이지 파일 5개를 적어 두었습니다. GitHub에서 누르면 파일의 코드가 열리고, 화면은 배포 주소 뒤에 파일 이름을 붙여야 열립니다(이름에 공백이 든 <code>high school.html</code>은 <code>high%20school.html</code>).</td></tr>
<tr><th align="left">결과</th><td>첫 화면과 단계 페이지 4개가 배포 주소에서 <b>모두 열리는 것</b>이 자동 브라우저 캡처로 확인됐습니다(2026-12-24). 주소 맨 앞은 지금도 README를 보여 줍니다.</td></tr>
</table>

## 4. 결과와 한계

| 항목 | 결과 |
|---|---|
| 출발점 | 이틀 전 연습 저장소([study-web-basics](https://github.com/MoriochoRadio/study-web-basics)) 첫 커밋의 구조(제목 링크 · 번호 목록)를 가져와 소재 · 메뉴 · 이야기를 바꿈 |
| 페이지 | **5개** (첫 화면 1 + 단계 페이지 4) · HTML 파일 5개를 합쳐 77줄 · CSS와 JavaScript는 없음 |
| 이야기 | 4단계 중 **1개**(고등학교)에 제목과 세 줄, 나머지 3개는 SECRET 한 줄 |
| 배포 | 2020-01-29에 올린 직후의 GitHub Pages 배포 기록이 있고, 2026-12-24에 페이지 5개와 그림이 모두 열림 |
| 남은&nbsp;실수 | 닫는 태그 `</h1>` 자리에 `<h1>`을 쓴 곳 3개, 그림 너비를 `200$`로 쓴 곳 1개, 끝의 `</html>`이 없는 파일 5개(그중 2개는 `</body>`도 없음) — 크롬이 고쳐 읽어 화면에는 드러나지 않음<br>문장 첫 글자 '그'를 `h2`로 감싼 곳 1개(화면에서 그 글자만 큰 글씨로 따로 한 줄에 나옴) |

> [!WARNING]
> **한계** — 완성된 사이트가 아닙니다. 이야기는 네 단계 중 하나에만 있고, 단계 페이지에는 첫 화면으로 돌아가는 링크가 없으며, 배포 주소의 첫 화면은 작품이 아니라 README입니다. 파일을 한 번에 올려서 만드는 과정은 저장소 기록에 남아 있지 않고, 어떤 강의나 교재를 보며 만들었는지도 저장소에 적혀 있지 않습니다. 화면은 2026-12-24에 PC 크롬의 자동 캡처로만 확인했습니다.

## 5. 리뷰

이틀 전 기초 연습 저장소에서 써 본 구조(제목 링크 · 번호 목록 메뉴)를 가져와, **연습용 글 대신 내가 쓴 이야기를 담아 본** 기록입니다. 이야기는 네 단계 중 한 단계까지만 채웠고, 나머지 세 단계는 SECRET 한 줄로 남아 있습니다.

**다시 한다면** 첫 화면 파일 이름을 `index.html`로 지어, 배포 주소를 열면 README가 아니라 작품이 바로 보이게 하겠습니다.

## 코드와 실행

| 위치 | 내용 |
|---|---|
| [`SUN.html`](SUN.html) | 첫 화면 — 제목 · 그림(`sun.jpg`) · 단계 메뉴 4개 |
| [`Birth.html`](Birth.html) · [`Elementary.html`](Elementary.html) · [`middle.html`](middle.html) | 1 ~ 3단계 — SECRET 한 줄 |
| [`high school.html`](high%20school.html) | 4단계 — 제목과 이야기 세 줄 |

```bash
git clone https://github.com/MoriochoRadio/study-web-funsun.git
cd study-web-funsun
python -m http.server 8000   # 브라우저에서 http://localhost:8000/SUN.html
```

설치할 것은 없습니다. 브라우저에서 `SUN.html` 파일을 바로 열어도 같은 화면이 나옵니다.

## 더 보기

| 문서 | 내용 |
|---|---|
| [학습&nbsp;기록&nbsp;전체](docs/학습_기록.md) | 이전 README 전체 (학습 컨텍스트 · 파일 구조 · 첫 화면과 이야기 페이지의 코드 발췌) |
| [study-web-basics](https://github.com/MoriochoRadio/study-web-basics) | 같은 시기(2020.01 ~ 02)에 HTML 기초를 연습한 저장소 |

<sub>라이선스 파일은 없습니다 · 배포 주소와 화면은 2026-12-24에 확인 · README 정리에 AI 코딩 도구(Claude) 사용</sub>
