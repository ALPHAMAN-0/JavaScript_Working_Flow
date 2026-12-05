# Architecture (arc42)

This folder holds the architecture documentation in the arc42 template, one file per section. The app is a small static web page with no server, no build step and no dependencies. It simulates how the JavaScript runtime handles the learner's code, and it shows each step in panels that represent the call stack, Web APIs, queues and the event loop. The main code is in `js/engine.js`, `js/ui.js` and `js/main.js`.

| Section | File | Content |
|---------|------|---------|
| 1 | [01-introduction-and-goals.md](01-introduction-and-goals.md) | Purpose, features, quality goals, stakeholders |
| 2 | [02-architecture-constraints.md](02-architecture-constraints.md) | Technical, organisational and convention constraints |
| 3 | [03-context-and-scope.md](03-context-and-scope.md) | Business and technical context, context diagram |
| 4 | [04-solution-strategy.md](04-solution-strategy.md) | Main choices, each linked to its ADR |
| 5 | [05-building-block-view.md](05-building-block-view.md) | Modules, with level 1 and level 2 diagrams |
| 6 | [06-runtime-view.md](06-runtime-view.md) | Three runtime scenarios as sequence diagrams |
| 7 | [07-deployment-view.md](07-deployment-view.md) | Run locally, GitHub Pages hosting, environment |
| 8 | [08-crosscutting-concepts.md](08-crosscutting-concepts.md) | Input, errors, logging, state, security |
| 9 | [09-architecture-decisions.md](09-architecture-decisions.md) | Links to every ADR |
| 10 | [10-quality-requirements.md](10-quality-requirements.md) | Quality tree and quality scenarios |
| 11 | [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md) | Risks found in the code, with mitigations |
| 12 | [12-glossary.md](12-glossary.md) | Terms used in the docs |

Related: [ADRs](../adr/README.md) and the [requirements traceability matrix](../requirements/traceability-matrix.md).
