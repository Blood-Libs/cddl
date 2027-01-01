# cddl (`Blood-Libs/cddl`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/cddl/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/cddl/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/cddl@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/cddl/](https://blood-libs.github.io/cddl/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.367 ms | 6.785 ms | **Blood 18.50× faster** |
| WASM32 `Oz` gz | 322.2 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 1304.3 KiB / 2740 KiB | 2367.0 KiB / 4024 KiB | -45% ELF |
| LLVM Tests | 36/36 passed (3.56s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) implementation of **RFC 8610** (Concise Data Definition Language) and **RFC 9165** (Additional Control Operators for CDDL) — lexer, recursive-descent parser, AST, canonical formatter, embedded RFC 8949 CBOR decoder/encoder, and unified JSON/CBOR validator.

- **Pure & Portable:** `caps: []`, **0 `unsafe`**, compatible with native LLVM, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Minimal Dependencies:** Only Blood's first-party pure `regex` package (`Dep { name: "regex", source: .Blood }`, `caps: []`, `0 unsafe`) for `.regexp`, `.pcre`, and `.iregexp`; RFC 8949 CBOR decoding/encoding is embedded directly.
- **Security Hardened:** HashDoS-resistant `std.SecureMap` rule index, `MAX_DEPTH = 128` recursion guard across lexing/parsing/decoding/validation, and bounded array backtracking (`MAX_BACKTRACK_STEPS = 100_000`) to prevent ReDoS/exponential blowup.

## Installation

```sh
blood pkg add github:Blood-Libs/cddl@v0.1.0
```

Or in `package.blood`:

```blood
Package {
    name: "my_app"
    caps: []
    deps: [
        Dep {
            name: "cddl"
            source: .Git { url: "https://github.com/Blood-Libs/cddl.git", tag: "v0.1.0" }
        }
    ]
}
```

## Quick Start

### 1. One-shot JSON & CBOR Validation

```blood
// Validate JSON text against a CDDL schema (RFC 8610)
cddl.validate_json_from_str(
    r#"person = {
        name: tstr,
        age: 0..150,
        ? email: tstr .regexp "^[^@]+@[^@]+\\.[^@]+$",
        roles: [ + ("admin" / "editor" / "viewer") ]
    }"#,
    "{\"name\": \"Ada\", \"age\": 36, \"roles\": [\"admin\"]}",
)?

// Validate raw RFC 8949 CBOR bytes against a CDDL schema with CBOR tags
let cbor_bytes: [u8] = [0xd8u8, 0x20u8, 0x64u8, 'h', 't', 't', 'p'] // #6.32("http")
cddl.validate_cbor_from_slice("root = #6.32(tstr)", cbor_bytes)?
```

### 2. Compile Once, Validate Many (`CompiledCddl`)

```blood
let schema = cddl.compile(r#"
node = {
    id: uint,
    ? children: [ * node ]
}
"#)?

let doc = std.json.Value.parse("{\"id\": 1, \"children\": [{\"id\": 2}]}")?
schema.validate_json(doc)?

// On failure, ValidationError carries the exact JSON/CBOR path and active rule:
// e.g. `$.children[0].id (rule 'node'): expected type uint, got "oops"`
```

### 3. Parse AST & Canonical Formatter (`format_cddl`)

```blood
let ast = cddl.parse("m = h'AA 00 FF'\n$ext /= uint")?
let formatted: str = cddl.format_cddl(ast)
// "m = h'aa00ff'\n$ext /= uint"
```

## Public API Summary

| Symbol | Purpose |
|---|---|
| `cddl.parse(src)` / `cddl.parse_bytes(bytes)` | Parse CDDL text/bytes into `Cddl` AST (`fails { CddlError }`) |
| `cddl.tokenize(src)` / `cddl.tokenize_bytes(bytes)` | Zero-copy `[u8]` lexer producing `Vec<Token>` with `Span`s |
| `cddl.format_cddl(doc)` / `cddl.format_literal(lit)` | Canonical, round-trippable CDDL formatter |
| `cddl.compile(src)` / `CompiledCddl.compile(src)` / `CompiledCddl.from_ast(doc)` | Compile AST into `CompiledCddl` (merges `/=` and `//=` in source order) |
| `cddl.validate_json_from_str(cddl_src, json_src)` | One-shot CDDL + RFC 8259 JSON validation |
| `cddl.validate_cbor_from_slice(cddl_src, cbor_bytes)` | One-shot CDDL + RFC 8949 CBOR validation |
| `CompiledCddl.validate_json(val)` / `validate_json_str(s)` / `validate_json_rule(name, val)` | Repeated JSON validation against entry or named rule |
| `CompiledCddl.validate_cbor(bytes)` / `validate_cbor_value(val)` / `validate_cbor_rule(name, bytes)` | Repeated CBOR validation against entry or named rule |
| `cddl.decode_cbor(bytes)` / `cddl.decode_cbor_sequence(bytes)` / `cddl.encode_cbor(val)` | Embedded RFC 8949 CBOR & RFC 8742 CBOR sequence codec |
| `CddlError` / `CborDecodeError` / `ValidationError` | Structured diagnostics with line/col/offset or `$.path` + `.format()` |

## Parity & Standards Coverage vs `anweiss/cddl`

| Area | Status | Details |
|---|---|---|
| **RFC 8610 Lexer & Parser** | Full | Comments `;`, identifiers (`[A-Za-z@_$]`), decimal/`0x`/`0b`/negative ints (`-2^64..2^64-1`), floats & hexfloats (`0x1.8p+1`), `"..."` JSON + `\u{hex}` escapes, `'...'`/`h'...'`/`b64'...'`/`h"..."` (with inline comments), type/group rules, `/=` & `//=` sockets/plugs, generics `<T, U>`, ranges `..`/`...`, cuts `^` & `:`, occurrences (`?`/`*`/`+`/`n*m`/`n*`/`*m`), `#` major types & `#6.N`/`#6.<T>` tags, unwrap `~`, group-to-choice `&`, duplicate/conflicting rule checks, `MAX_DEPTH = 128` |
| **RFC 8610 Standard Prelude (Appendix D)** | Full | All 39 prelude names: `any`, `uint`, `nint`, `int`, `bstr`/`bytes`, `tstr`/`text`, `tdate` (RFC 3339), `time`, `number`, `biguint`, `bignint`, `bigint`, `integer`, `unsigned`, `decfrac`, `bigfloat`, `eb64url`, `eb64legacy`, `eb16`, `encoded-cbor`, `uri` (RFC 3986), `b64url` (strict unpadded), `b64legacy`, `regexp`, `mime-message`, `cbor-any`, `float16`, `float32`, `float64`, `float16-32`, `float32-64`, `float`, `false`, `true`, `bool`, `nil`/`null`, `undefined` |
| **Control Operators (RFC 8610 + 9165 + 9485 + 9741)** | Full Core | Parsed & validated: `.size` (`tstr`/`bstr`/`uint`), `.bits` (`uint`/`bstr`), `.regexp`, `.pcre`, `.iregexp`, `.cbor`, `.cborseq`, `.within`, `.and`, `.lt`, `.le`, `.gt`, `.ge`, `.eq`, `.ne`, `.default`, `.plus`, `.cat`, `.det`, `.hex`/`.hexlc`/`.hexuc`, `.b64u`/`.b64c`, `.base10`, `.json`, `.feature`. Parsed cleanly (phase 2 runtime execution): `.abnf`/`.abnfb`, `.b32`/`.h32`/`.b45`, `.printf`, `.join`, `.bitfield` |
| **JSON & CBOR Validation** | Full | Unified validator over `CborValue` + `ValidationMode.{Json, Cbor}`: cuts vs non-cut fallthrough, greedy wildcards, order-independent disjoint wildcards, range & array member keys, bounded array backtracking (`MAX_BACKTRACK_STEPS`), lexical generic instantiation, sockets/plugs, `~unwrap`, `&enum`, tags `#6.N`/`#6.<T>`, IEEE 754 `float16`/`float32`/`float64` value representability, precise `$.items[2].id` error paths |
| **Embedded RFC 8949 CBOR Codec** | Full | Major types `0..7`, definite & indefinite-length strings/arrays/maps, tags `#6.N`, IEEE 754 binary16/32/64 decoding, RFC 8742 CBOR sequences |
| **Out of Scope (Phase 2)** | Documented | CSV validator (`csv_validator`), multi-file `include`/`import` module loader, CLI binary / LSP formatting comments, runtime ABNF grammar execution (`.abnf`/`.abnfb`) |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `serde_json` 1.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`7983423209974635399`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 57-cddl Benchmark Workload (RFC 8610 CDDL Schema Compile + 60-Instance JSON Validation)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.367 ms/call | 6.785 ms/call | **Blood 18.50× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2740 KiB | 4024 KiB | -32% |
| **Native ELF binary** (stripped release) | 1304.3 KiB | 2367.0 KiB | -45% |
| **Release build time** (cold) | 8.5s | 25.6s | 3.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.895 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 1120.7 KiB / **419.9 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 743.9 KiB / **322.2 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=36 executed=36 passed=36 failed=0 skipped=0 refused=0` (3.56s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 18.50× faster natively** (`0.367 ms` vs `6.785 ms`) and Blood runs **100% freestanding in WASM32** (`0.895 ms`, `322.2 KiB` `Oz` gz, `0` host imports), whereas `serde_json` 1.0 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -45% native ELF, and -32% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Attribution

Licensed under the **MIT License** (see [LICENSE](LICENSE)).
Independent clean-room Blood port inspired by and tested against fixtures from [`anweiss/cddl`](https://github.com/anweiss/cddl) (`b221bda8105536c1e30a022b6988b9f90a8e3302`, MIT). See [NOTICE.md](NOTICE.md) for complete third-party notices and RFC attributions.
