# Third-Party Notices and Specification References

`hocon` (`github:Blood-Libs/hocon`) is an independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero OS/disk/network I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `mockersf/hocon.rs`
- **Repository:** https://github.com/mockersf/hocon.rs
- **Version / Commit studied:** `v0.9.0` (commit `cbaf6d04b0c693cd3f15909b3d15ad083f7f3fa2`)
- **License:** MIT License
- **Original Copyright:** Copyright (c) 2019 François Mockers
- **Notes:** Studied for API semantics, edge-case test vectors, unit conversion conventions, and cross-language benchmark parity. This package is a clean-room Blood implementation with an independent single-pass `[u8]` scanner, layered AST resolver with full cycle detection, sans-I/O in-memory include resolution, and deterministic JSON/HOCON formatters.

## Specification Reference

### Lightbend HOCON Specification
- **Specification:** Lightbend Config — *HOCON (Human-Optimized Config Object Notation)*
- **Reference:** https://github.com/lightbend/config/blob/master/HOCON.md
- **Scope:** JSON superset, `#` and `//` comments, optional root braces, optional commas, `:`/`=`/implicit `{` separators, dotted and quoted path expressions, multiline `"""..."""` strings with extra trailing quotes, unquoted strings, value/string/array/object concatenation, deep object merging, `+=` array append, `${path}` and `${?path}` substitutions with self-reference look-behind and cycle detection, sans-I/O `include` directives (`required`, `file`, `url`, `classpath`) with relative substitution scoping, and Lightbend duration and size-in-bytes unit formats.

## License

This implementation is licensed under the MIT License — see [LICENSE](LICENSE).
