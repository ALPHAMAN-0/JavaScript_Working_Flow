# C4 Level 5 (supplementary): Deployment

This diagram shows where the files are served and where they run. It is for developers and operators. The repository has no deployment file, so the diagram shows the two ways the page is used. The GitHub Pages part is inferred: the repository has no Pages setting file, and the hosting is not shown in the code.

```mermaid
flowchart TB
    subgraph host ["Static file host [Deployment node: GitHub Pages, inferred]"]
        siteI["<b>Debugger Page and Debugger Scripts</b><br/>[Container: static files from the repository root]"]
    end
    subgraph device ["Learner device [Deployment node: personal computer]"]
        localI["<b>Debugger Page and Debugger Scripts</b><br/>[Container: a local copy of the repository]"]
        browserI["<b>Web Browser</b><br/>[External System]<br/>Runs the page"]
    end

    siteI -->|"Downloaded by the browser over<br/>[HTTPS] (inferred)"| browserI
    localI -->|"Opened by the browser from<br/>[file path]"| browserI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class siteI,localI c4container
    class browserI c4external
    style host fill:none,stroke:#444444
    style device fill:none,stroke:#444444
```

## Environments

| Environment | How it is reached | Evidence |
|-------------|-------------------|----------|
| Local | Clone the repository and open `index.html` in a browser | `README.md`, "How to Use" |
| Published site | The repository root, served by GitHub Pages from `main` with Jekyll (inferred) | The docs say so. The repository has no Pages config file and no nojekyll file |

## Containers and nodes

| Node | Holds | Notes |
|------|-------|-------|
| Static file host | The page, the styles and the `js/` files | Hosting is inferred from the repository layout |
| Learner device | A copy of the files and a web browser | The only runtime. No server runs |

**Evidence:** `README.md`, `index.html`, `.gitignore`, `docs/02-arc42/07-deployment-view.md`
