# Changelog

All notable changes to `Blood-Libs/cddl` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- Pure Blood (`v0.0.26`) RFC 8610 / RFC 9165 CDDL parser, AST, canonical formatter,
  embedded RFC 8949 CBOR codec, and JSON/CBOR validator (`caps: []`, `0 unsafe`,
  `wasm32-unknown-unknown` compatible, depending only on Blood's official `regex` package).
- **Lexer & Recursive-Descent Parser (`lexer.blood`, `parser.blood`, `ast.blood`):**
  - Full `[u8]` lexer covering comments `;`, identifiers with `$`/`$$` socket classification
    (preserving `$.start.$` as a plain identifier), decimal/`0x`/`0b`/negative 64-bit
    integers (`-2^64..2^64-1`), floats & IEEE 754 hexfloats (`0x1.8p+1`), text strings with
    JSON + RFC 9682 `\u{hex}` escapes and surrogate pairs, and byte strings (`'...'`, `h'...'`,
    `b64'...'`, `h"..."`) supporting RFC 8610 §3.1 inline whitespace and comments.
  - Full RFC 8610 + RFC 9165 + RFC 9682 grammar: type/group rules with transitive alias
    classification (`tricky.cddl`), incremental `/=` and `//=` extensions, duplicate/conflicting
    rule enforcement with exact `line:col:byte_offset`, generics `<T, U>`, ranges `..`/`...`,
    occurrences (`?`/`*`/`+`/`n*m`/`n*`/`*m`), member keys (`k:`, `0:`, `k =>`, `k ^ =>`),
    CBOR major types & tags (`#`, `#6.32(tstr)`, `#6.<T>(any)`, `#7.25`), unwrap `~`,
    group-to-choice enumerations `&(...)`/`&group`, all RFC 8610/9165/9485/9741 control
    operators, and `MAX_DEPTH = 128` nesting guard.
  - Round-trippable canonical formatter `format_cddl(ast)`.
- **Complete RFC 8610 Appendix D Standard Prelude (`prelude.blood`):**
  - All 39 prelude definitions including strict RFC 3339 `tdate`, RFC 3986 `uri`, unpadded
    `b64url`, `b64legacy`, `regexp`, `encoded-cbor`, `biguint`/`bignint`/`decfrac`/`bigfloat`,
    and IEEE 754 `float16`/`float32`/`float64` value representability checks.
- **Embedded RFC 8949 CBOR Codec (`cbor_value.blood`):**
  - Complete RFC 8949 decoder supporting major types `0..7`, definite & indefinite-length
    strings/arrays/maps, tags `#6.N`, IEEE 754 binary16/32/64 floats, RFC 8742 CBOR sequences,
    exact `Uint`/`Nint`/`Float` cross-type numeric comparisons, and `std.json.Value` bridge.
- **Unified JSON & CBOR Validator (`validator.blood`, `error.blood`):**
  - `CompiledCddl` backed by HashDoS-resistant `std.SecureMap` with `validate_json`,
    `validate_cbor`, `validate_cbor_value`, named entry rules, and one-shot
    `validate_json_from_str` / `validate_cbor_from_slice`.
  - Full semantics for cuts (`^` / `:`) vs non-cut fallthrough, order-independent disjoint
    wildcards, range/array member keys, bounded backtracking array matching
    (`MAX_BACKTRACK_STEPS = 100_000`), lexical generic instantiation, sockets/plugs,
    unwrap `~`, group enumerations `&`, left-recursion cycle guard, active control operator
    execution (`.size`, `.bits`, `.regexp`, `.pcre`, `.iregexp`, `.cbor`, `.cborseq`,
    `.within`, `.and`, `.lt`, `.le`, `.gt`, `.ge`, `.eq`, `.ne`, `.default`, `.plus`,
    `.cat`, `.det`, `.hex`/`.hexlc`/`.hexuc`, `.b64u`/`.b64c`, `.base10`, `.json`, `.feature`),
    and precise `ValidationError` path diagnostics (`$.items[2].id`).
- **Conformance & Property Test Suite (`*_tests.blood`):**
  - 36 test suites (including 4 `std.Tape` property/fuzz suites) porting RFC 8610 Appendix
    and `anweiss/cddl` fixtures (`reputon`, `PersonalData`, `tricky`, `precedence01`, `coswid`,
    `diddoc`, `byron`, `shelley`, sockets, cuts, generics, ranges, radix literals, CBOR tags,
    embedded `.cbor`/`.cborseq`, and backtracking/depth guards).
