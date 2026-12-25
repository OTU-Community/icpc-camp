# ICPC Camp

The site for the OTU ICPC training camp, with an in-browser C++ compiler. It is a single-page React app: the camp's five-week curriculum laid out week by week, the mentors, and a page where you write C++ in a Monaco editor and run it without installing anything.

Live: https://otu-community.github.io/icpc-camp/

The page content is Arabic-first, with the technical terms in English.

## What is on the page

- **The curriculum**, five weeks, each with a description, the topics it covers, and the workshop and lab times: Foundations & Big O, Recursion & Backtracking, Graphs (BFS/DFS), Greedy & Math, and an introduction to dynamic programming.
- **The mentors**, with photos and LinkedIn links.
- **The compiler page**: a Monaco editor preloaded with a C++ program, an input box for stdin, and an output panel showing the compiler and runtime errors.

All of the camp content is data, not markup: `src/utils/constants.js` holds `weeksData` and `mentors`. Changing the curriculum or a mentor means editing that file, not the pages.

## The compiler

There are two ways the app can compile C++, and both are in the repository:

1. **`src/pages/compiler.js`** posts the code and stdin to the public Wandbox API (`https://wandbox.org/api/compile.json`, compiler `gcc-head`) and prints whatever comes back: compile errors, program output, or a runtime error. Nothing is compiled in the browser.
2. **`src/hooks/useCppCompiler.js`** is an in-browser path: it loads `@chriskoch/cpp-wasm` from unpkg inside a Web Worker and streams stdout, stderr and the exit code back to the page.

Both need an internet connection: the first to Wandbox, the second to the unpkg CDN.

## Stack

| Piece | What it uses |
| --- | --- |
| Build | Create React App, `react-scripts` 5 |
| UI | React 19, `react-router-dom` 7 |
| Styling | Tailwind CSS 3 with PostCSS, plus the Cairo and JetBrains Mono fonts |
| Editor | `@monaco-editor/react` |
| Animation | `framer-motion` |
| Icons | `@iconify/react` |
| Deploy | `gh-pages` to the `gh-pages` branch, served by GitHub Pages |

## Running it locally

```bash
npm install
npm start
```

It serves on http://localhost:3000.

```bash
npm run build     # production build into build/
npm run deploy    # build and push build/ to the gh-pages branch
```

## Layout

| Path | What it is |
| --- | --- |
| `src/pages/HomePage.js` | The landing page: hero, curriculum, mentors |
| `src/pages/compiler.js` | The compiler page and the Wandbox call |
| `src/utils/constants.js` | The curriculum weeks and the mentor list |
| `src/hooks/` | Reveal-on-scroll, scroll progress, typing effect, matrix canvas and the cpp-wasm worker |
| `src/styles/` | Tailwind entry point and the navbar styles |
| `public/images/` | Mentor photos |

## What it does not do

- **No backend.** There are no accounts, no submissions and no saved history; the compiler runs the code and shows the output, nothing is stored.
- **No licence.** The repository does not have a licence file, so the default is all rights reserved.
- **The `homepage` field in `package.json` is `http://OTU-Community.github.io/icpc-camp`**, which is the wrong scheme and casing for the Pages URL; it works because Pages redirects, but it should be `https://otu-community.github.io/icpc-camp/`.
- **`ailwind.config.js` in the repository root is a typo'd leftover.** Tailwind reads `tailwind.config.js`; the misspelled copy is unused.
- **The README was the Create React App boilerplate** until this rewrite.
- **Tests are the CRA default** (`src/App.test.js`), and there is no CI.
