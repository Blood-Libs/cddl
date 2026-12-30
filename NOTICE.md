# Third-Party Notices and Attribution

This package (`Blood-Libs/cddl`, Blood package `cddl`) is an independent, clean-room
implementation of **RFC 8610** (Concise Data Definition Language) and **RFC 9165**
(Additional Control Operators for CDDL) written in pure Blood `v0.0.26` (`caps: []`,
zero `unsafe`, compatible with native LLVM, the Blood BIR VM, and freestanding
`wasm32-unknown-unknown`).

## Upstream Reference & Test Suite Attribution

### `anweiss/cddl`
- **Repository:** <https://github.com/anweiss/cddl>
- **Commit studied:** `b221bda8105536c1e30a022b6988b9f90a8e3302`
- **Original License:** MIT License (`MIT`)
- **Original Copyright:** Copyright (c) 2019 Andrew Weiss

Grammar reference, edge-case regression scenarios, and conformance test fixtures
(including RFC 8610 Appendix examples, socket/plug rules, generic instantiation,
cuts, range endpoints, radix literals, float representability, and JSON/CBOR
validation tests) were studied and ported from `anweiss/cddl`.

## Standards & Specifications Implemented

- **RFC 8610** — *Concise Data Definition Language (CDDL): A Notational Convention
  to Express Concise Binary Object Representation (CBOR) and JSON Data Structures*
  (H. Birkholz, C. Vigano, C. Bormann, June 2019).
- **RFC 9165** — *Additional Control Operators for the Concise Data Definition
  Language (CDDL)* (C. Bormann, December 2021).
- **RFC 8949** — *Concise Binary Object Representation (CBOR)* (C. Bormann, P. Hoffman,
  December 2020) — embedded RFC 8949 CBOR decoder supporting major types 0–7,
  indefinite-length items, tags, and IEEE 754 binary16/32/64 floats.
- **RFC 8742** — *Concise Binary Object Representation (CBOR) Sequences* (`.cborseq`).
- **RFC 9485** — *I-Regexp: An Interoperable Regular Expression Format* (`.iregexp`).
- **RFC 9682** — *Updates to the Concise Data Definition Language (CDDL) Grammar*
  (`\u{hex}` escapes, `#6.<type>` tag constraints, radix head numbers).
- **RFC 9741** — *Additional Control Operators for CDDL* (`.hex`, `.b64u`, `.b64c`, `.json`).
