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
| [System calls](https://alimohammed1624.github.io/explainers/syscalls.html) | Python and C |
| [tRPC and gRPC](https://alimohammed1624.github.io/explainers/trpc-grpc.html) | REST with fetch and Express |
| [Haskell](https://alimohammed1624.github.io/explainers/haskell.html) | C |
| [Rust](https://alimohammed1624.github.io/explainers/rust.html) | C |
| [TypeScript](https://alimohammed1624.github.io/explainers/typescript.html) | Plain JavaScript |
| [The C++ STL](https://alimohammed1624.github.io/explainers/cpp-stl.html) | C and hand-written C++ |
| [Lean 4](https://alimohammed1624.github.io/explainers/lean.html) | Python, tests and plain-English proofs |
| [TLA+](https://alimohammed1624.github.io/explainers/tla.html) | Python with unit tests, and prose design docs |

## What runs where

There is no build step and no server code of our own.

- **Real tools running in the browser, loaded from a CDN:** Effect (esm.sh), tRPC, zod and protobufjs, the TypeScript type checker, Python (Pyodide), GHC compiled to WebAssembly for Haskell, and Clang (YoWASP) for C and C++.
- **Real compilers, remote:** the Rust page compiles through the [Compiler Explorer](https://godbolt.org) API, and the Lean page checks its Lean code (definitions, proofs and `#eval`) with Lean on Compiler Explorer the same way. Its Python runs in the browser.
- **Simulators:** Terraform, Alchemy, Docker, Compose, kubectl, Git, jj, DeltaDB, Express and the gRPC transport are simulated in JavaScript. They were checked against the real tools. When you type a command or option a simulator doesn't model, it says so instead of guessing.
- **TLC simulator:** the TLA+ page runs a small model checker written in JavaScript for a subset of TLA+, in place of TLC. It was compared with real TLC 2.19 in 4,394 runs (the page's specs, its "Try it" edits and other edits, reviewers' cases, small specs written to probe it, and random operator combinations): none that finished gave a different verdict, error runs showed the same trace states (and the same state TLC said it was working on), and 2,713 printed exactly what TLC prints after removing its banner, timestamp and progress lines. Specs outside the subset stop with a note instead of a guessed result.
- **System call traces:** the system calls page shows `strace` output from a JavaScript model of what Linux, glibc and CPython do for its kind of program, checked against real `strace` runs. Code it doesn't model stops with a note instead of a made-up trace.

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
