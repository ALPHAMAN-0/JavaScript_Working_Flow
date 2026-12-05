# 7. Deployment view

## Build
Not applicable: there is no build step. No bundler, compiler or package manager is used. The files in the repository are the files that run.

## Run locally
1. Clone the repository.
2. Open `index.html` in a web browser.

No dev server or install command exists. This matches the README "How to Use" section.

## Hosting: GitHub Pages
The repository root is served by GitHub Pages from the `main` branch. Jekyll processes the site, because the repository has no nojekyll marker file. Everything in the root is published, including:

- `index.html`, `style.css` and the `js/` scripts (the app itself)
- `README.md`, `ARCHITECTURE.md`, `CLAUDE.md` and `Instruction.md`
- the small root notes named after the scripts, such as `engine.js.md`
- the `docs/` folder

```mermaid
flowchart LR
  repo["Repository main branch"] -->|"Pages with Jekyll"| site["Published site from repository root"]
  site -->|"HTTPS"| browser["Learner browser"]
```

Two consequences follow from this (inferred from the files present; not tested on the live site):

- The Mermaid diagrams render on GitHub. The repository has no Jekyll layout or Mermaid script, so on the Pages site they probably show as plain code blocks.
- Markdown files that are only working notes are public. Check them before adding anything private.

## Environment variables
Not applicable: the app reads no environment variables. There is no env file and no configuration file in the repository.

## Containers
Not applicable: no Dockerfile or compose file exists.

## Continuous integration
Not applicable: no CI workflow is present. The repository has no GitHub workflow folder.

## Runtime requirements
- A modern web browser. No version is stated in the repository. (inferred from the syntax used)
- No network access is needed after the files are loaded.
