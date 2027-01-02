# Explainers

Programming languages, developer tools, a little number theory and some music theory explained through worked examples. Follow a request, trace a changing value or test a claim. The lessons assume basic programming knowledge, except the music guide, which assumes none. You can read them without knowing a second language or tool.

Each guide opens with a small interactive model. Change an input or choose the next step to see how the result changes. Each lesson then lets you predict a result or switch between three worked examples. You can change your answer or go straight to the explanation. These activities run locally without downloading any tools. With JavaScript off, you can still open the explanations and read all three examples together.

Open a playground to edit and run an example. Where comparing approaches helps, you can run them side by side. The Blood guide is the exception: you pick an edit and read the recorded output. The index says where each example runs.

**Live site:** https://alimohammed1624.github.io/explainers/

| Page | Question |
| --- | --- |
| [Effect](https://alimohammed1624.github.io/explainers/effect.html) | What happens to a slow request when its time runs out? |
| [Terraform and Alchemy](https://alimohammed1624.github.io/explainers/terraform-alchemy.html) | What happens if you deploy the same storage bucket twice? |
| [Kubernetes](https://alimohammed1624.github.io/explainers/kubernetes.html) | A web server crashes. Who starts it again? |
| [Jujutsu (jj)](https://alimohammed1624.github.io/explainers/jujutsu.html) | How do you fix a typo three commits back? |
| [DeltaDB](https://alimohammed1624.github.io/explainers/deltadb.html) | Where does a review comment go when the line moves? |
| [System calls](https://alimohammed1624.github.io/explainers/syscalls.html) | Can a program print 1,000 lines with just three writes? |
| [tRPC and gRPC](https://alimohammed1624.github.io/explainers/trpc-grpc.html) | If a server renames a field, will its clients break? |
| [Haskell](https://alimohammed1624.github.io/explainers/haskell.html) | How much of an endless list do you need to find the first ten primes? |
| [Rust](https://alimohammed1624.github.io/explainers/rust.html) | Why can adding a number to a list make an earlier reference unsafe? |
| [TypeScript](https://alimohammed1624.github.io/explainers/typescript.html) | Why can a checked program still crash on an order total? |
| [The C++ STL](https://alimohammed1624.github.io/explainers/cpp-stl.html) | What happens when a list runs out of room? |
| [Lean 4](https://alimohammed1624.github.io/explainers/lean.html) | What would convince you that reversing any list twice gives it back? |
| [TLA+](https://alimohammed1624.github.io/explainers/tla.html) | Two withdrawals each pass a balance check. How does the account end up overdrawn? |
| [Nix](https://alimohammed1624.github.io/explainers/nix.html) | How can two projects use different versions of the same program? |
| [psychoscript](https://alimohammed1624.github.io/explainers/psychoscript.html) | How can a program stop halfway and carry on after a restart? |
| [Modular arithmetic and RSA](https://alimohammed1624.github.io/explainers/modular-arithmetic.html) | How can anyone lock a message that only you can unlock? |
| [Blood](https://alimohammed1624.github.io/explainers/blood.html) | A test fails with 535 books. How does Blood find out that one book is enough? |
| [Music theory with TOOL](https://alimohammed1624.github.io/explainers/music-theory.html) | Why is it so hard to tap along to some songs? |
| [Julia and the GPU](https://alimohammed1624.github.io/explainers/julia.html) | How can one short function update a million numbers at once? |

## What runs where

There is no build step and no server code of our own. The index lists the runtime for each guide.

- **In your browser:** real tools loaded from a CDN. Most pages download them when you first press Run. The guides to Effect, TypeScript and RPC can start loading tools when you point at a Run button or editor, or move keyboard focus there. Reading the instructions or output alone doesn’t start those downloads. Effect, Python (Pyodide), the TypeScript type checker, tRPC, zod and protobufjs, GHC compiled to WebAssembly for Haskell, Clang (YoWASP) for C and C++, and psychoscript.
- **Music, in your browser:** the music theory page makes the sound of its own patterns with the Web Audio API. Those were written for the page. Next to them it loops short clips of the songs it explains, 2 to 17 seconds long. Quiet drumsticks mark the count, and rows under it show what the band plays on each step, measured from the recordings. The clips are in `audio/music-theory/` and load when you press Play. The drumsticks, `sticks.opus`, were generated for this page. The music belongs to the artists and their labels.
- **On Compiler Explorer:** the Rust page sends its C and Rust code to the [Compiler Explorer](https://godbolt.org) API, which compiles and runs it. The Lean page checks its Lean code (definitions, proofs and `#eval`) with Lean on Compiler Explorer the same way; its Python runs in your browser.
- **Simulated:** Terraform, Alchemy, the Cloudflare API, Docker, Compose, kubectl, Git, jj, DeltaDB, Express, Node's HTTP server and `fetch`, and the gRPC transport are simulated in JavaScript. They were checked against the real tools, except DeltaDB: it is closed source, so its column illustrates Zed's published design rather than reproducing DeltaDB itself. When you type a command or option a simulator doesn't model, it says so instead of guessing.
- **psychoscript, with simulated files:** the psychoscript page runs the published npm package. The host programs around it are written for Node, so the page supplies `readFile` and `writeFile` from `node:fs/promises` over files kept in memory. Each run gets its own Web Worker. The starting examples were compared with Node 26.15.1.
- **Nix, simulated:** the Nix page runs a small Nix evaluator written in JavaScript, and simulated versions of the `nix` command (profiles, `nix shell`, `nix run`, `nix eval`, `nix build`, `nix develop` and flakes), apt, pip, venv and Docker builds. Store paths are computed the way Nix computes them, and packages use real versions and store paths from two revisions of nixpkgs; the few paths that depend on parts of nixpkgs the page doesn't have are made up and marked with a dotted underline. During development its output was compared with real Nix 2.36, Debian 13's apt and pip, and Docker 29: the lesson scripts and their "Try it" edits, other edits and error cases, and 338 Nix expressions covering the language, its error messages and syntax errors. Those scripts aren't included in this repository. Anything outside what it models stops with a note.
- **Julia and a GPU, simulated:** the Julia page runs a small Julia interpreter and a GPU emulator, both written in JavaScript. They cover the language used in the lessons, plus arrays, kernels and atomic updates from OpenCL.jl, KernelAbstractions and Atomix. During development their output was compared with Julia 1.13.6, running OpenCL.jl on PoCL, an OpenCL driver for ordinary processors. Of 3,875 programs, 3,216 gave exactly the same output and 560 stopped with a note. Most of the other 99 contain a data race, depend on the group size, or read outside an array without the driver noticing. Of 77,264 single expressions, 66,001 matched, 11,041 stopped with a note and 222 differed, mainly in a last digit or the wording of an error. Those programs aren’t included in this repository. The emulator lists copies and kernel runs, and reports data races. It shows no times, because they would say nothing about a real graphics card. Anything outside what it models stops with a note.
- **Blood, recorded:** no Blood compiler runs in a browser, so nothing is compiled on the Blood page. Each playground offers a few versions of a program with the complete output of Blood 0.0.30 on x86-64 Linux, recorded on 1 January 2027. The script that recorded it isn’t included in this repository, but you can copy a version into a new project and run the command shown above its output.
- **TLC, simulated:** the TLA+ page runs a small model checker written in JavaScript for a subset of TLA+, in place of TLC. During development it was compared with real TLC 2.19 in 4,394 runs: the page's specs, its "Try it" edits and other edits, reviewers' cases, small specs written to probe it, and random operator combinations. In those runs, none that finished gave a different verdict, error runs showed the same trace states, and 2,713 printed exactly what TLC prints after removing its banner, timestamp and progress lines. That comparison corpus and the scripts that ran it aren't included in this repository, so the result can't be replayed from here. Specs outside the subset stop with a note instead of a guessed result.
- **System call traces, simulated:** the system calls page shows `strace` output from a JavaScript model of what Linux, glibc and CPython do for its kind of program, checked against real `strace` runs. Code it doesn't model stops with a note instead of a made-up trace. If the program doesn't build, or the simulated output differs from what the program really printed, no trace is shown.

### Limits

While a program runs, its **Run** button becomes **Stop**. In a comparison, **Stop all** ends every active run in that lesson. Results from completed runs stay visible. <kbd>Ctrl</kbd>+<kbd>Enter</kbd> (<kbd>⌘</kbd>+<kbd>Enter</kbd> on a Mac) runs the editor you are typing in.

Most programs stop after 10 seconds. The TLA+ checker allows 20 seconds. Rust and Lean use Compiler Explorer’s time limit. If a download is still in progress after 15 seconds, the page shows a loading message. After 60 seconds without progress or a response, it stops waiting and names the host.

### Third-party hosts

The pages load code from these hosts, and send code only to Compiler Explorer:

| Host | What comes from it | Pages |
| --- | --- | --- |
| cdn.jsdelivr.net | Pyodide; Clang from YoWASP; esbuild-wasm; the TypeScript compiler and its library files; `@types` packages on the tRPC and gRPC page; tRPC, zod and eventsource; a WASI shim for C programs; psychoscript, its acorn parser and node-inspect-extracted | Effect, Terraform and Alchemy, System calls, tRPC and gRPC, Haskell, TypeScript, The C++ STL, Lean 4, TLA+, psychoscript, Modular arithmetic and RSA |
| data.jsdelivr.com | File lists of the `@types` packages the type checker loads | tRPC and gRPC |
| registry.npmjs.org | The `@types/node` and `undici-types` packages, each as one tarball, for the type checker | TypeScript |
| esm.sh | Effect, sucrase, acorn, node-inspect-extracted, oxc-parser, @grpc/proto-loader and protobufjs, and GHC's WASI shim. On the tRPC and gRPC page, acorn parses each column's program before it runs, including the simulated gRPC column | Effect, Terraform and Alchemy, tRPC and gRPC, Haskell, TypeScript |
| haskell-wasm.github.io | GHC compiled to WebAssembly, and bsdtar to unpack it | Haskell |
| godbolt.org | Compiler Explorer: compiles and runs the code you send | Rust, Lean 4 |

Other `https://` addresses in the pages are ordinary links to documentation and sources, or URLs inside example code. The Terraform and Alchemy examples call `api.cloudflare.com`, but those requests go to the page's simulated Cloudflare API and never leave the browser.

## Layout

Each explainer is one HTML file with its content, layout rules and scripts. The cover illustration and the guide’s matching index mark are inline SVGs. `index.html` lists them.

The pages share a dark look and have no light theme. Each page loads two stylesheets:

- `base.css` loads first. It has the colors, the type and the base components.
- `explainers.css` loads after a page’s own `<style>` and styles the parts the guides share. Change the look of every guide here. The page’s own styles keep the layout and set the color of each language.

`fonts/` holds DM Sans and IBM Plex Mono with their licenses. `audio/` holds the song clips of the music guide.

`effect-terraform-alchemy.html` sits at an old URL and links to the two pages that replaced it.

## Writing a lesson

Start with a question a reader can answer by the end. Choose evidence that fits it. A sequence of balances makes a race visible, a counterexample can disprove a claim, and a type can show what a caller has to handle. Give the reader enough information to predict what changes if one input changes.

If syntax explains the behavior, show the smallest useful example in the lesson. Keep setup details and large editors in the optional playground. Put the subject first so readers can reach it on a phone or with a keyboard. Use a comparison when the difference itself teaches something.

Read the lesson with the playground closed, then run the exercise. Check that the inputs, results and error messages match the explanation.

## Running locally

Any static file server works:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## Publishing

GitHub Pages serves the `main` branch from the repository root. `.nojekyll` turns off Jekyll processing.
