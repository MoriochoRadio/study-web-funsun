<img src="docs/readme/banner_en.png" width="100%" alt="study-web-funsun — 'THE SUN', a 5-page story site in plain HTML. Solo, January 2020, made while first learning HTML. 5 pages (1 first screen + 4 stages), story on 1 of 4 stages (the other 3 show one line: SECRET), 77 lines of HTML (no CSS, no JavaScript). The screen on the right is the high school page, the one with the story">

<div align="center">

![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white) ![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?logo=githubpages&logoColor=white) ![Type](https://img.shields.io/badge/learning_record-2020.01-4A505A)

[한국어](README.md) | **English**

</div>

> [!IMPORTANT]
> This is a learning record: a small website I made in January 2020 while first learning HTML, kept as it was. It is not a finished work, so only 1 of the 4 stage pages has a story, and the mistakes I made then are still in the code. The page code has not been changed since it was uploaded in 2020; the README was written in 2026, and an AI coding tool (Claude) was used to organize it.

## At a glance

<table>
<tr><th width="130" align="left">Intent</th><td>Using only the HTML I had just learned, split one person's story across several pages and connect them with links</td></tr>
<tr><th align="left">Period · Team</th><td>Jan 2020 · solo · a learning record from when I first learned HTML (README organized in 2026)</td></tr>
<tr><th align="left">Stack</th><td>HTML (no CSS · no JavaScript) · GitHub Pages</td></tr>
<tr><th align="left">My role</th><td><b>Everything — wrote the 5 HTML pages · uploaded them to GitHub and deployed with Pages</b></td></tr>
<tr><th align="left">Key results</th><td><b>5 pages</b> — 1 first screen and 4 stage pages connected by links (77 lines of HTML, no CSS · no JavaScript)<br>A story is written on <b>1</b> of the 4 stages; the other 3 show one line, SECRET<br>Uploaded on 2020-01-29 and deployed with GitHub Pages; still opens today (checked 2026-12-24)</td></tr>
</table>

<p align="center">
<a href="#1-why-i-built-it">Why I built it</a> ·
<a href="#2-what-i-built">What I built</a> ·
<a href="#3-how-i-built-it">How I built it</a> ·
<a href="#4-results-and-limits">Results and limits</a> ·
<a href="#5-review">Review</a> ·
<a href="#code-and-running-it">Code and running it</a>
</p>

## 1. Why I built it

I made this site in January 2020, when I had just learned HTML. It was two days after I uploaded my first HTML file to my basics practice repository ([study-web-basics](https://github.com/MoriochoRadio/study-web-basics)). The skeleton of the first screen (a title that links to itself · a numbered-list menu) has the same structure as `index.html` in that repository's first commit. The [study notes](docs/학습_기록.md) added in May 2026 describe this site as less an exercise in learning code than an attempt at "telling a story through pages I made myself."

| Problem | Approach |
|---|---|
| Use the link structure I had practiced for my own story | Took the structure from the practice repository, put 4 links in the numbered list on the first screen, and connected **5 files** |
| How to split a story | Divide the life of a person called "THE SUN" into **four stages — birth · elementary · middle · high school** — with one page per stage |
| See what I made at a web address | A **GitHub Pages** (a feature that serves a repository's files at a web address) deployment record remains from the upload day (2020-01-29) |

## 2. What I built

A site where clicking the menu on the first screen takes you to the pages for four stages in the life of a person called "THE SUN". It is made of HTML tags only, with no styling code (CSS) and no behavior code (JavaScript).

<img src="docs/readme/screens_en.png" width="100%" alt="Three actual screens of the deployed site (captured 2026-12-24). 1 The first screen, SUN.html: the title THE SUN as a link, the picture area (covered), and a numbered menu — The Birth · The Elementary · The Middle · The High school. 2 The screen that menu items 1 – 3 lead to: one line, SECRET. 3 high school.html, which menu item 4 leads to: a heading and three lines of story in Korean">

<p align="center"><sub>Screens of the deployed site captured on 2026-12-24; the picture area on the first screen is covered</sub></p>

| Step | What it does | Tech |
|---|---|---|
| **First&nbsp;screen** `SUN.html` | The title THE SUN · one picture · a 4-stage menu | `h1` · `a` · `strong` · `img` · `ol` · `li` |
| **Stages&nbsp;1&nbsp;–&nbsp;3** `Birth.html` · `Elementary.html` · `middle.html` | One line: SECRET | `h1` |
| **Stage&nbsp;4** `high school.html` | A heading and three lines of story | `h1` · `h2` · `strong` · `br` |

On all five pages the title shown in the browser tab is `Who is SUN?`.

## 3. How I built it

The site consists of 5 HTML pages and 1 picture, nothing else. The first screen points to the other four pages and the picture, and GitHub Pages serves the uploaded files at a web address as they are.

```mermaid
flowchart LR
    W[Write HTML<br/>5 pages · 77 lines] --> U[Upload to GitHub<br/>2020-01-29]
    U --> P[GitHub Pages deploy<br/>files as uploaded]
    P --> S[First screen SUN.html<br/>title · picture · 4-item menu]
    S --> X[Stage 1 – 3 pages<br/>one line: SECRET]
    S --> H[Stage 4 high school.html<br/>three lines of story]
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef plain fill:#FFFFFF,stroke:#9AA0A8,stroke-width:1px,color:#2B3038
    class S,H mine
    class W,U,P,X plain
```

<p align="center"><sub>I wrote and uploaded every file; the thick red borders mark the two screens that have content</sub></p>

### What I did

- **Wrote the 5 pages** — On the first screen I put a title · a picture · a numbered list, and linked the 4 list items to the stage pages. The title is a link that opens the first screen again. This skeleton is the one I had used in the practice repository two days earlier.
- **Story** — I divided the person's life into four stages and wrote a heading and three lines on the high school stage. The other three stages are left as one line, SECRET.
- **Deployment** — I uploaded the files through the GitHub web page on 2020-01-29, and a GitHub Pages deployment record from the same day remains.
- **README** — The description was added in May 2026, and an AI coding tool (Claude) was used for the cleanups in Aug and Dec 2026. The page code has not changed since 2020.

<table>
<tr><th width="90" align="left">Situation</th><td>While the README was being organized with an AI coding tool (Claude) in Dec 2026, the first screen of the deployed address (<code>moriochoradio.github.io/study-web-funsun/</code>) turned out to be the README, not the work. The reason is that the first-screen file is named <code>SUN.html</code>, not <code>index.html</code>.</td></tr>
<tr><th align="left">Action</th><td>The 2020 code was left untouched and no <code>index.html</code> was added. The "Code and running it" table in the README lists the 5 page files. On GitHub those links open each file's code; to see a screen, add the file name after the deployed address (<code>high school.html</code>, whose name contains a space, becomes <code>high%20school.html</code>).</td></tr>
<tr><th align="left">Result</th><td>Automated browser captures confirmed that <b>the first screen and all 4 stage pages open</b> at the deployed address (2026-12-24). The root of the address still shows the README.</td></tr>
</table>

## 4. Results and limits

| Item | Result |
|---|---|
| Starting&nbsp;point | Took the structure (linked title · numbered list) from the first commit of the practice repository ([study-web-basics](https://github.com/MoriochoRadio/study-web-basics)) two days earlier, and changed the subject · menu · story |
| Pages | **5** (1 first screen + 4 stage pages) · 77 lines across the 5 HTML files · no CSS and no JavaScript |
| Story | A heading and three lines on **1** of the 4 stages (high school); the other 3 show one line, SECRET |
| Deployment | A GitHub Pages deployment record from right after the upload on 2020-01-29; all 5 pages and the picture opened on 2026-12-24 |
| Leftover&nbsp;mistakes | `<h1>` written where the closing tag `</h1>` belongs in 3 places, the picture width written as `200$` in 1 place, and the closing `</html>` missing in all 5 files (2 of them also lack `</body>`) — Chrome corrects these, so they do not show on screen<br>The first character of a sentence (그) wrapped in `h2` in 1 place (on screen that character alone appears large on its own line) |

> [!WARNING]
> **Limits** — This is not a finished site. The story exists on only one of the four stages, the stage pages have no link back to the first screen, and the root of the deployed address shows the README, not the work. The files were uploaded all at once, so the process of making them is not in the commit history, and the repository does not say which course or book I followed. The screens were checked only through automated captures in Chrome on a PC, on 2026-12-24.

## 5. Review

This is a record of taking the structure I had tried two days earlier in the basics practice repository (a linked title · a numbered-list menu) and **filling it with a story I wrote, not practice text**. The story was filled in for only one of the four stages; the other three still show one line, SECRET.

**If I did it again**, I would name the first-screen file `index.html`, so that opening the deployed address shows the work right away, not the README.

## Code and running it

| Location | Contents |
|---|---|
| [`SUN.html`](SUN.html) | First screen — title · picture (`sun.jpg`) · 4-stage menu |
| [`Birth.html`](Birth.html) · [`Elementary.html`](Elementary.html) · [`middle.html`](middle.html) | Stages 1 – 3 — one line: SECRET |
| [`high school.html`](high%20school.html) | Stage 4 — a heading and three lines of story |

```bash
git clone https://github.com/MoriochoRadio/study-web-funsun.git
cd study-web-funsun
python -m http.server 8000   # then open http://localhost:8000/SUN.html in a browser
```

Nothing needs to be installed. Opening the `SUN.html` file directly in a browser shows the same screen.

## More

| Document | Contents |
|---|---|
| [Full&nbsp;study&nbsp;notes](docs/학습_기록.md) | The entire previous README (study context · file structure · code excerpts from the first screen and the story page, in Korean) |
| [study-web-basics](https://github.com/MoriochoRadio/study-web-basics) | The repository where I practiced HTML basics in the same period (Jan – Feb 2020) |

<sub>There is no license file · the deployed address and screens were checked on 2026-12-24 · an AI coding tool (Claude) was used to organize the README</sub>
