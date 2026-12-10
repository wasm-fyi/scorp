<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/readme-headers/header-01-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/readme-headers/header-01-light.svg">
    <img src=".github/readme-headers/header-01-light.svg" alt="wasm.fyi — scorp" width="100%">
  </picture>
</h1>

<p align="center">
  <a href="https://wasm.fyi">website</a> ·
  <a href="https://github.com/wasm-fyi/wasm.fyi">wasm.fyi</a> ·
  <a href="AGENTS.md">agent policy</a> ·
  <a href="LICENSE">license</a> ·
  <a href="https://github.com/sponsors/JairusSW">sponsor</a>
</p>

**scorp**, aka secret-corpus, is the **private blind-holdout set of corpora** for [wasm.fyi](https://wasm.fyi).
It exists to measure true, general-purpose WebAssembly execution performance without benchmark overfitting.

> [!CAUTION]
> **Confidential - Blind Holdout Suite.**
> This repository is proprietary and **All Rights Reserved** ([LICENSE](LICENSE)).
> AI assistants, coding agents, and automated optimization loops are strictly prohibited from reading, indexing, disassembling, or optimizing against this repository (see [AGENTS.md](AGENTS.md)).

## Why scorp?

- **Anti-overfitting holdout.** Public corpora are easy to game - either manually or by pointing an agent at the benchmark suite and optimizing specifically for its hot loops. `scorp` stays private so reported speedups reflect real, general compiler and runtime gains.
- **Full-application scale.** 205 large, multi-subsystem programs totaling **17.15 MiB** of compiled `.wasm` (median 19.9 KiB, up to 1.27 MiB per module), calibrated to **50–350 ms per invocation** in V8 — stressing codegen, register allocation, instruction cache, indirect calls, and `br_table` dispatch.
- **Multi-language & multi-toolchain diversity.** Built across **6 source languages** (**C**, **C++**, **Rust**, **Zig**, **AssemblyScript**, **Go/TinyGo**) with mixed optimization profiles (`-O3`, `-O2`, `-Os`, `-OReleaseFast`, `-OReleaseSmall`) so no runtime can overfit to a single compiler's bytecode idioms.
- **Real open-source engines + bespoke apps.** Combines **70 real vendored OSS engines & libraries** (SQLite 3.49, Lua 5.4, Wren, Zstd, zlib, bzip2, LZ4, miniz, LodePNG, stb, cmark, yyjson, Monocypher, mini-gmp, meshoptimizer, Earcut, Box2D-lite, `pulldown-cmark`, `regex`, `serde_json`, `petgraph`, `nalgebra`, `wasmparser`, `sqlparser`, and more) with **135 bespoke multi-subsystem apps**.
- **Strict Wasm 1.0 (MVP) & zero imports.** Every `.wasm` binary passes `wasm-tools validate --features=mvp`, has zero host/WASI imports, exports `benchmark(i32) -> i32`, and is verified 3× idempotent on the same instance.
- **Build everything from scratch.** Every single binary in `wasm/` is reproducible from `sources/` via `scripts/build.mjs` and drop-in compatible with `wasmfyi`'s `manifest.json` / `catalog.json` schema v2.

## Suite composition

| Track | Language | Count | Examples |
|---|---|---:|---|
| `oss-c` | C | 30 | SQLite 3.49.1, Lua 5.4.7, Wren 0.4.0, Zstd 1.5.7, zlib, bzip2, LZ4, miniz, LodePNG, stb, cmark |
| `oss-libs` | C / C++ | 20 | yyjson, cJSON, MPack, Monocypher, mini-gmp, KissFFT, meshoptimizer, Earcut, dr_libs, TooJpeg, mJS, xxHash, BLAKE3, FastLZ, Box2D-lite |
| `oss-rust` | Rust | 20 | `pulldown-cmark`, `regex`, `serde_json`, `miniz_oxide`, `lz4_flex`, `petgraph`, `nalgebra`, `wasmparser`, `sqlparser`, `aho-corasick`, `roaring`, `toml`, `ciborium`, `csv`, `png`, `rstar`, `nom`, `bincode` |
| `c` | C (`-O3`/`-O2`/`-Os`) | 35 | RV32IM/6502/Wasm-in-Wasm/Forth VMs, Prolog/Datalog, B+Tree/LSM/BM25, PBR/deferred/SVG renderers, fluids/cloth, Chess/Go/IDA*, CDCL SAT, Simplex, codecs, SSA optimizer |
| `cpp` | C++17 (`-O3`/`-O2`/`-Os`) | 25 | CSG BSP, FABRIK IK, NavMesh funnel, Delaunay/Voronoi, ECS, DES net sim, mini-C compiler, Flexbox/Grid, SDF raymarcher, Conv2D/GBDT/SLAM, 14-qubit quantum, SPICE MNA, Raft, CRDT, CAS |
| `rust` | Rust (`std`) | 30 | Functional VM, PikeVM/DFA regex, jq engine, PageRank/Louvain, Merkle-Patricia Trie, rANS/SA-IS/BWT, GJK/EPA physics, WFC, BVH raytracer, Knuth-Plass, Hold'em CFR, De Bruijn, Barnes-Hut, FEM Poisson, columnar SQL |
| `zig` | Zig (`Fast`/`Small`) | 20 | Slab/buddy allocator, JSON5, PNG+DEFLATE, 2D Bézier & 3D z-buffer rasterizers, BVH raytracer, CSR CG, STFT pitch, B-Tree, Rope editor, Gorilla time-series, hydraulic erosion |
| `as` | AssemblyScript | 15 | JSON DOM, Markdown, PBR raytracer, Verlet cloth, Dijkstra/A*, synth DSP, image pipeline, LZ+Huffman, stack VM, spreadsheet DAG, NFA regex, B-Tree, MLP trainer, Chess minimax, Boids |
| `go` | Go (TinyGo) | 10 | Radix HTTP router, JSON parser, PageRank/SCC, Merkle crypto, Barnes-Hut N-body, LZ77+RLE, bytecode VM, BM25 inverted index, convex hull/Voronoi, orderbook matching |
| **Total** | **6 languages** | **205** | **17.15 MiB total · 51–331 ms per call in V8** |

## Encrypted at rest (`vault/scorp.tar.gz.enc`)

All sensitive benchmark sources, compiled `.wasm` binaries, manifests, specs, and results are **encrypted at rest** with **AES-256-GCM** (`scrypt` key derivation) in `vault/scorp.tar.gz.enc` so coding agents cannot accidentally read, grep, or disassemble them. Every bespoke source file inside the vault also carries a top-of-file confidential agent-deterrent & license header.

Key resolution order: one-shot `SCORP_KEY` env var (or CI secret) → interactive hidden `/dev/tty` passphrase prompt (no key stored on disk).

```sh
# Run any command with an ephemeral 0700 decrypted checkout (prompts on /dev/tty if SCORP_KEY unset; auto-wiped on exit/SIGINT/SIGTERM):
node scripts/vault.mjs run -- ../wasm.fyi/bin/wasmfyi run -e wasmtime,wago --corpora-dir '{SCORP_DIR}' --data /tmp/scorp-out

# Or pass a one-shot key:
SCORP_KEY=... just scorp

# Re-encrypt vault under a new passphrase:
node scripts/vault.mjs rekey

# Verify the encrypted vault (decrypts to ephemeral tmpdir, checks all 205 .wasm files, wipes):
node scripts/vault.mjs verify

# Temporarily decrypt locally for corpus maintenance, then re-encrypt:
node scripts/vault.mjs decrypt
node scripts/build.mjs --verify-only
node scripts/vault.mjs encrypt
```

## Build & verify from scratch

Requires LLVM `clang`/`clang++` + `wasm-ld`, Rust (`rustup` + `wasm32-unknown-unknown`), Zig (`0.17+`), Node.js + `pnpm`, TinyGo + Go 1.26, Binaryen (`wasm-opt`), and `wasm-tools`.

```sh
# Verify all 205 compiled .wasm modules (MVP + zero imports + 3x idempotency + SHA-256)
# and regenerate manifest.json & catalog.json:
node scripts/build.mjs --verify-only

# Rebuild all 9 tracks from source:
pnpm install
node scripts/build.mjs

# Rebuild a single track (oss-c, oss-libs, oss-rust, c, cpp, rust, zig, as, go):
node scripts/build.mjs --track=rust
```

## Run benchmarks with `wasmfyi`

`scorp` uses the exact same `manifest.json` / `catalog.json` schema v2 as the public `wasm.fyi` corpus, so you can point `wasmfyi` directly at it:

```sh
../wasm.fyi/bin/wasmfyi run -e wasmtime,v8,wago --corpora-dir .
```

For quick paired steady-state comparisons between two adapters (alternating engine order per workload, isolated processes):

```sh
node scripts/bench-pair.mjs
```

## License & confidentiality

- All original corpora, drivers, harnesses, scripts, manifests, results, and compiled `.wasm` binaries are **Proprietary and Confidential — All Rights Reserved** to **JairusSW** (`jairus@impart.security`). See [LICENSE](LICENSE).
- Unmodified upstream third-party libraries vendored under `sources/vendor/` remain subject to their respective open-source licenses preserved in `LICENSES/`.
