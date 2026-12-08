# Explainers

Developer tools explained by putting the familiar way and the new way side by side, with code you can edit and run. Depending on the page, the code runs in your browser, on Compiler Explorer (godbolt.org), in a JavaScript simulation of the tool, or a mix. Each entry on the index page says which.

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
| [Nix](https://alimohammed1624.github.io/explainers/nix.html) | apt, Dockerfiles, and Python venv and pip |

## What runs where

There is no build step and no server code of our own. Each page's "runs:" tag on the index uses the same terms as this list.

- **In your browser:** real tools loaded from a CDN. Most pages download them when you first press Run; the Effect and TypeScript pages start downloading when you point at or focus a lesson, so Run is quicker. Effect, Python (Pyodide), the TypeScript type checker, tRPC, zod and protobufjs, GHC compiled to WebAssembly for Haskell, and Clang (YoWASP) for C and C++.
- **On Compiler Explorer:** the Rust page sends its C and Rust code to the [Compiler Explorer](https://godbolt.org) API, which compiles and runs it. The Lean page checks its Lean code (definitions, proofs and `#eval`) with Lean on Compiler Explorer the same way; its Python runs in your browser.
- **Simulated:** Terraform, Alchemy, the Cloudflare API, Docker, Compose, kubectl, Git, jj, DeltaDB, Express, Node's HTTP server and `fetch`, and the gRPC transport are simulated in JavaScript. They were checked against the real tools, except DeltaDB: it is closed source, so its column illustrates Zed's published design rather than reproducing DeltaDB itself. When you type a command or option a simulator doesn't model, it says so instead of guessing.
- **Nix, simulated:** the Nix page runs a small Nix evaluator written in JavaScript, and simulated versions of the `nix` command (profiles, `nix shell`, `nix run`, `nix eval`, `nix build`, `nix develop` and flakes), apt, pip, venv and Docker builds. Store paths are computed the way Nix computes them, and packages use real versions and store paths from two revisions of nixpkgs; the few paths that depend on parts of nixpkgs the page doesn't have are made up and marked with a dotted underline. During development its output was compared with real Nix 2.36, Debian 13's apt and pip, and Docker 29: the lesson scripts and their "Try it" edits, other edits and error cases, and 338 Nix expressions covering the language, its error messages and syntax errors. Those scripts aren't included in this repository. Anything outside what it models stops with a note.
- **TLC, simulated:** the TLA+ page runs a small model checker written in JavaScript for a subset of TLA+, in place of TLC. During development it was compared with real TLC 2.19 in 4,394 runs: the page's specs, its "Try it" edits and other edits, reviewers' cases, small specs written to probe it, and random operator combinations. In those runs, none that finished gave a different verdict, error runs showed the same trace states, and 2,713 printed exactly what TLC prints after removing its banner, timestamp and progress lines. That comparison corpus and the scripts that ran it aren't included in this repository, so the result can't be replayed from here. Specs outside the subset stop with a note instead of a guessed result.
- **System call traces, simulated:** the system calls page shows `strace` output from a JavaScript model of what Linux, glibc and CPython do for its kind of program, checked against real `strace` runs. Code it doesn't model stops with a note instead of a made-up trace. If the program doesn't build, or the simulated output differs from what the program really printed, no trace is shown.

### Limits

The same limits apply on every page that runs code. While a program runs, its **Run** button becomes **Stop**. A program still running after 10 s is stopped. A download that makes no progress (or, where no progress is reported, no response) for 60 s is given up, with a note naming the host; after 15 s the page says it is still loading. Rust and Lean use Compiler Explorer's own time limit, and the TLA+ checker stops after 20 s. <kbd>Ctrl</kbd>+<kbd>Enter</kbd> (<kbd>⌘</kbd>+<kbd>Enter</kbd> on a Mac) runs the editor you are typing in.

### Third-party hosts

The pages load code from these hosts, and send code only to Compiler Explorer:

| Host | What comes from it | Pages |
| --- | --- | --- |
| fonts.googleapis.com, fonts.gstatic.com | IBM Plex fonts | Every page except the old `effect-terraform-alchemy.html` redirect |
| cdn.jsdelivr.net | Pyodide; Clang from YoWASP; esbuild-wasm; the TypeScript compiler and its library files; `@types` packages on the tRPC and gRPC page; tRPC, zod and eventsource; a WASI shim for C programs | Effect, Terraform and Alchemy, System calls, tRPC and gRPC, Haskell, TypeScript, The C++ STL, Lean 4, TLA+ |
| data.jsdelivr.com | File lists of the `@types` packages the type checker loads | tRPC and gRPC |
| registry.npmjs.org | The `@types/node` and `undici-types` packages, each as one tarball, for the type checker | TypeScript |
| esm.sh | Effect, sucrase, acorn, node-inspect-extracted, oxc-parser, @grpc/proto-loader and protobufjs, and GHC's WASI shim. On the tRPC and gRPC page, acorn parses each column's program before it runs, including the simulated gRPC column | Effect, Terraform and Alchemy, tRPC and gRPC, Haskell, TypeScript |
| haskell-wasm.github.io | GHC compiled to WebAssembly, and bsdtar to unpack it | Haskell |
| godbolt.org | Compiler Explorer: compiles and runs the code you send | Rust, Lean 4 |

Other `https://` addresses in the pages are ordinary links to documentation and sources, or URLs inside example code. The Terraform and Alchemy examples call `api.cloudflare.com`, but those requests go to the page's simulated Cloudflare API and never leave the browser.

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
