# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| Plain HTML, CSS and vanilla JavaScript. No frameworks. | [README.md](../../README.md) "Technologies"; [CLAUDE.md](../../CLAUDE.md) |
| No build step, no bundler, no package manager. The repository has no package manifest file. | [README.md](../../README.md); [ARCHITECTURE.md](../../ARCHITECTURE.md) |
| The app must run by opening `index.html` directly. No dev server. | [README.md](../../README.md) "How to Use" |
| Scripts load as plain `script` tags in a fixed order. | `index.html` lines 173 to 177; [CLAUDE.md](../../CLAUDE.md) |
| Modern browser needed. The code uses optional chaining and nullish coalescing, for example in `js/engine.js` and `js/ui.js`. (inferred: no browser list is stated) | Code reading |
| No network access. No external scripts, fonts or stylesheets are loaded. | Reading of `index.html`, `style.css` and all `js/` files |
| The learner's code is never executed. | `js/engine.js` (no `eval` or `new Function`) |

## Organisational constraints
- The repository is public and is published by GitHub Pages from the `main` branch. The repository root is the site root. There is no nojekyll marker file in the repository root, so Jekyll processes the site. (Stated in the task that produced these docs; the file absence was observed.)
- No CI workflow, no test suite and no license file are present in the repository. (observed)

## Conventions
- Keep the project vanilla. Do not add a bundler or a framework. ([CLAUDE.md](../../CLAUDE.md))
- Keep the script order in `index.html`. ([CLAUDE.md](../../CLAUDE.md))
- Read [ARCHITECTURE.md](../../ARCHITECTURE.md) before a structural change.
- Record significant decisions as ADRs in [docs/adr/](../adr/README.md).
