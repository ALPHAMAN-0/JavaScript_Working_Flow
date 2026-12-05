# 7. Deployment View

This section describes how the page is built, run and published. The app has no build and no server.

## Infrastructure

The app is a set of static files: `index.html`, `style.css` and the five scripts in `js/`. The browser runs them. No server runs. The diagram is in [C4 Level 5 (deployment)](../03-c4-model/05-deployment.md).

Publishing: the repository root is served by GitHub Pages from the `main` branch, with Jekyll (inferred). The repository has no `.nojekyll` file, so Jekyll processes the site. This is not visible in the code, so it is not tested here.

Consequences of publishing the root (inferred from the files present):

- Every Markdown file in the root and in `docs/` is public, including `Instruction.md`, `ARCHITECTURE.md` and `CLAUDE.md`. See [section 11](11-risks-and-technical-debt.md), R-11.
- The Mermaid diagrams render on GitHub. On a Jekyll site they probably show as plain code blocks. See R-15.

## Environments

| Environment | How it is reached |
|-------------|-------------------|
| Local | Clone the repository, then open `index.html` in a web browser (`README.md`, "How to Use") |
| Published site | The repository root, served by GitHub Pages (inferred) |

There is no preview or staging environment in the repository.

## Build and run

- **Build:** Not applicable: there is no build step. No bundler, compiler or package manager is used. The files in the repository are the files that run.
- **Run locally:** 1. Clone the repository. 2. Open `index.html` in a web browser.
- **Tests:** Not applicable: there are no tests and no test command. See R-10.

## Configuration

Not applicable: the app reads no environment variables. There is no env file and no configuration file in the repository.

## Containers

Not applicable: no Dockerfile or compose file exists.

## Continuous integration

Not applicable: no CI workflow is present. The repository has no `.github/workflows/` folder.

## Runtime requirements

- A modern web browser. No version is stated in the repository (inferred from the syntax used).
- No network access is needed after the files are loaded.

**Evidence:** `README.md`, `index.html`, `.gitignore`, the tracked file list (`git ls-files`), `js/main.js`
