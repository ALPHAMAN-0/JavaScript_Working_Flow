# 2. Architecture Constraints

This section lists the rules the architecture must follow: the technology, the organisation and the conventions.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Plain HTML, CSS and vanilla JavaScript. No framework. | `README.md` "Technologies"; `CLAUDE.md`. See [ADR-0002](../04-adr/0002-use-vanilla-web-stack.md). |
| No build step, no bundler, no package manager. There is no package manifest in the repository. | `README.md`; `ARCHITECTURE.md`. Tracked files contain no `package.json`. |
| The app must run by opening `index.html` directly. No dev server. | `README.md` "How to Use". |
| Scripts load as plain `<script>` tags in a fixed order. | `index.html` lines 173 to 177; `CLAUDE.md`. See [ADR-0005](../04-adr/0005-global-namespace-with-ordered-script-tags.md). |
| Modern browser. The code uses optional chaining (`?.`) and nullish coalescing (`??`). | `js/ui.js`, `js/engine.js`. No browser list is stated (inferred). |
| No network access. No external scripts, fonts or stylesheets are loaded. | `index.html`, `style.css` and all `js/` files: no `http` URLs and no `fetch` or `XMLHttpRequest` calls. |
| The learner's code is never executed. | `js/engine.js` has no `eval` call and no `new Function`. See [ADR-0003](../04-adr/0003-simulate-engine-from-parsed-source.md). |
| No persistent storage. Nothing is saved between reloads. | No `localStorage`, `sessionStorage` or cookie use in `js/`. |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| The repository is public. The root folder is published through GitHub Pages from `main`, with Jekyll. | `docs/02-arc42/07-deployment-view.md`. The Pages setting is not in the repository, so this is inferred. |
| No CI workflow, no test suite and no license file are in the repository. | Tracked file list (`git ls-files`). No GitHub Actions workflow folder. |

## Conventions

| Convention | Background / evidence |
|------------|-----------------------|
| Keep the project vanilla. Do not add a bundler or a framework. | `CLAUDE.md`. |
| Keep the script order in `index.html`. | `CLAUDE.md`; `index.html` lines 173 to 177. |
| Read [ARCHITECTURE.md](../../ARCHITECTURE.md) before a structural change. | `CLAUDE.md`. |
| JavaScript file names are lowercase, one word, named after their job. | `js/stack.js`, `js/queue.js`, `js/engine.js`, `js/ui.js`, `js/main.js`. |
| Each script is one closure. Shared names go on `window.JSDebugger`. | `js/*.js` (the four library files assign to `window.JSDebugger`). |
| DOM ids use kebab-case, and buttons use the `btn btn-*` class pattern. | `index.html`. |
| Built-in examples are set with `data-example` attributes on buttons. | `index.html` lines 39 to 43. |
| Record each significant decision as an ADR in [docs/04-adr](../04-adr/README.md). | `docs/04-adr/README.md`. |

**Evidence:** `README.md`, `CLAUDE.md`, `ARCHITECTURE.md`, `index.html`, `js/main.js`, `js/engine.js`, `js/ui.js`
