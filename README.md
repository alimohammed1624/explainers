# Explainers

Developer tools explained by putting the familiar way and the new way side by side. The code on each page is editable and runnable; most of it runs in your browser.

**Live site:** https://alimohammed1624.github.io/explainers/

| Page | Compared with |
| --- | --- |
| [Effect](https://alimohammed1624.github.io/explainers/effect.html) | Plain JavaScript and Python |
| [Terraform and Alchemy](https://alimohammed1624.github.io/explainers/terraform-alchemy.html) | Deployment scripts |
| [Kubernetes](https://alimohammed1624.github.io/explainers/kubernetes.html) | Docker and Docker Compose |
| [Jujutsu (jj)](https://alimohammed1624.github.io/explainers/jujutsu.html) | Git |
| [DeltaDB](https://alimohammed1624.github.io/explainers/deltadb.html) | Git and jj |
| [Haskell](https://alimohammed1624.github.io/explainers/haskell.html) | C |
| [Rust](https://alimohammed1624.github.io/explainers/rust.html) | C |
| [TypeScript](https://alimohammed1624.github.io/explainers/typescript.html) | Plain JavaScript |
| [The C++ STL](https://alimohammed1624.github.io/explainers/cpp-stl.html) | C and hand-written C++ |

## What runs where

There is no build step and no server code of our own.

- **Real tools running in the browser, loaded from a CDN:** Effect (esm.sh), the TypeScript type checker, Python (Pyodide), GHC compiled to WebAssembly for Haskell, and Clang (YoWASP) for C and C++.
- **Real compiler, remote:** the Rust page compiles through the [Compiler Explorer](https://godbolt.org) API.
- **Simulators:** Terraform, Alchemy, Docker, Compose, kubectl, Git, jj and DeltaDB are simulated in JavaScript. They were checked against the real tools. When you type a command or option a simulator doesn't model, it says so instead of guessing.

## Layout

Each explainer is one self-contained HTML file. `index.html` lists them. `effect-terraform-alchemy.html` sits at an old URL and links to the two pages that replaced it.

## Running locally

Any static file server works:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## Publishing

GitHub Pages serves the `main` branch from the repository root. `.nojekyll` turns off Jekyll processing.
