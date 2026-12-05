# Documentation index

This folder holds the project documentation for the JavaScript Engine Debugger Visualizer. The docs follow the docs-as-code approach: they live in the repository next to the code, and they change in the same pull request as the code they describe.

## What is in this folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/README.md](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections). |
| [adr/README.md](adr/README.md) | Architecture Decision Records (ADRs): why the main technical choices were made. The index lists every ADR. |
| [adr/template.md](adr/template.md) | Blank template for a new ADR. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): each requirement, its design, its code and its tests. |

The main project overview is in the root [README.md](../README.md). The root [ARCHITECTURE.md](../ARCHITECTURE.md) and [CLAUDE.md](../CLAUDE.md) are short working notes for contributors and tools.

## Docs as code

These rules apply to every change in this repository:

1. Docs live in the repository, next to the code. Do not keep architecture notes outside it.
2. Docs are Markdown files. Diagrams are Mermaid code blocks, so they render on GitHub.
3. A change to the code that changes the structure, the behaviour or the setup updates the matching docs in the same pull request.
4. A new architectural decision gets a new ADR. Do not rewrite an accepted ADR. To change a decision, write a new ADR that supersedes it, and mark the old one as superseded.
5. Every new requirement gets a row in the RTM, with its status.
6. Do not put secrets, personal data or real environment values in any doc.

## Publishing note

The repository root is published by GitHub Pages from the `main` branch with Jekyll. Every Markdown file under `docs/` is therefore part of the published site as well as the repository. Keep the docs free of anything that should not be public.
