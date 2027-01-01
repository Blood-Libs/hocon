# `hocon`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/hocon/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/hocon/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/hocon@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/hocon/](https://blood-libs.github.io/hocon/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.551 ms | 99.049 ms | **Blood 179.86× faster** |
| WASM32 `Oz` gz | 73.4 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 331.5 KiB / 2156 KiB | 2005.1 KiB / 3600 KiB | -83% ELF |
| LLVM Tests | 23/23 passed (0.95s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` **HOCON (Human-Optimized Config Object Notation)** parser, path-merging & substitution resolver, Lightbend units decoder (durations & byte sizes), and deterministic JSON/HOCON serializer.

- **Zero capabilities (`caps: []`)**, **0 `unsafe`**, **0 external dependencies** (Blood `std` only).
- **Sans-I/O & Freestanding `wasm32-unknown-unknown` compatible** — zero disk or network I/O; `include` directives and environment fallbacks resolve purely in memory via `ParseOptions` maps or caller-supplied callbacks. Compatible with LLVM native, the Blood BIR VM, and freestanding `wasm32-unknown-unknown` (0 host imports).
- **High-performance `[u8]` scanner & layered resolver** — 256-byte `const` lookup tables, single-pass UTF-8 validation, zero-escape quoted string fast path, simple-key and single-term fast paths, fast-path direct evaluation for substitution-free documents, and memoized resolution with explicit cycle detection.

## Installation

```sh
blood pkg add github:Blood-Libs/hocon@v0.1.0
```

## Quickstart

### Parsing, Merging, Substitutions, and `+=`

```blood
let doc: hocon.Value = hocon.parse(r#"
    # Service configuration
    base_host = "10.0.0.1"
    server {
        host = ${base_host}
        port = 8080
        timeout = 250ms
        max_body = 16MiB
        tags = ["api"]
        tags += "v2"
    }
    server.tls.enabled = true
    server = ${server} { workers = 4 }
"#)?

assert doc.get_str("server.host") == .Some("10.0.0.1")
assert doc.get_i64("server.port") == .Some(8080i64)
assert doc.get_bool("server.tls.enabled") == .Some(true)
assert doc.get_i64("server.workers") == .Some(4i64)
assert doc.get_duration_ns("server.timeout") == .Some(250_000_000u64)
assert doc.get_bytes("server.max_body") == .Some(16_777_216u64)
```

### Sans-I/O In-Memory Includes & Env Fallbacks

```blood
let opts: hocon.ParseOptions = hocon.ParseOptions.default()
opts.includes.insert("defaults.conf", "port = 8080\nendpoint = ${host}\":\"${port}")
opts.env.insert("APP_ENV", "production")

let doc: hocon.Value = hocon.parse_with(r#"
    host = "api.internal"
    include required("defaults.conf")
    include "optional-override.conf" // silently ignored when absent
    env = "development"
    env = ${?APP_ENV}
"#, opts)?

assert doc.get_str("endpoint") == .Some("api.internal:8080")
assert doc.get_str("env") == .Some("production")
```

For dynamic dispatch by include kind (`IncludeKind.Any | .File | .Url | .Classpath`), pass an inline resolver callback to `hocon.parse_with_resolver` / `hocon.parse_bytes_with_resolver`.

### Deterministic Serialization (`to_json`, `to_json_pretty`, `to_hocon`)

```blood
let compact: str = hocon.to_json(doc)
let pretty: str = hocon.to_json_pretty(doc)
let canonical: str = hocon.to_hocon(doc)

assert hocon.parse(compact)? == doc
assert hocon.parse(pretty)? == doc
assert hocon.parse(canonical)? == doc
```

## Features & Specification Coverage

| Feature | Coverage | Notes |
|---|---|---|
| **JSON superset** | **100%** | Objects, arrays, `"..."` with full JSON escapes & UTF-16 surrogate pairs, `i64`/`f64`, `true`/`false`/`null` |
| **HOCON syntax** | **100%** | `#` and `//` comments, optional root `{ ... }`, optional commas, newline separators, `:` / `=` / implicit `{`, `"""..."""` multiline strings with extra trailing quotes, unquoted strings with edge trimming |
| **Paths & merging** | **100%** | Dotted paths (`a.b.c`), quoted segments (`"a.b".c`), empty keys (`""`), hyphenated keys, deep object merging in declaration order, last-wins primitive overwrite |
| **Concatenation** | **100%** | Same-line string/scalar, array, and object concatenation; rejects incompatible container/scalar mixing |
| **Substitutions & `+=`** | **100%** | `${path}`, `${?path}`, forward & backward refs, self-referential look-behind (`a = ${a} [3]`, `a = ${a} { b: 2 }`), `+=` array append, direct & indirect cycle detection (`ErrorKind.CyclicSubstitution`), in-memory `env` fallback |
| **Sans-I/O `include`** | **100%** | `include "x"`, `file("x")`, `url("x")`, `classpath("x")`, `required(...)`, relative substitution scoping inside nested includes, `max_include_depth` guard |
| **Path & type helpers** | **100%** | `get`, `get_view`, `at`, `at_view`, `get_path`, `get_path_view`, `get_str`, `get_i64`, `get_f64`, `get_bool` (`yes`/`no`/`on`/`off`), `get_array`, `get_object`, `as_*` |
| **Lightbend units** | **100%** | Durations (`ns`, `us`/`µs`/`μs`, `ms`/bare, `s`, `m`, `h`, `d`, `w`, `mo`, `y`) & byte sizes (SI `B/kB/MB/GB/TB/PB/EB` + IEC `K/M/G/T/P/E`, `KiB..EiB`) |
| **Serializers** | **100%** | Deterministic `to_json`, `to_json_pretty`, `to_json_pretty_with`, `to_hocon`, `to_hocon_with` |

## Limitations

- **Pure / Sans-I/O by design:** Filesystem and HTTP fetching are intentionally excluded (`caps: []`). Callers supply include contents and environment fallbacks via `ParseOptions` or `parse_with_resolver`.
- **`.properties` files:** Java `.properties` parsing is not bundled; only HOCON and JSON (a strict subset of HOCON) are parsed.
- **Strict error reporting:** Syntax errors, invalid escapes, missing required substitutions, cyclic substitutions, and missing `required(...)` includes fail immediately with a structured `hocon.Error` (with 1-based `line`/`col` and byte `offset`) rather than producing `BadValue` sentinel nodes.

## API Surface

| File | Key Types & Functions |
|---|---|
| `error.blood` | `ErrorKind`, `Error`, `Error.at`, `Error.new` |
| `value.blood` | `MAX_DEPTH`, `MAX_INCLUDE_DEPTH`, `MAX_SUBST_DEPTH`, `IncludeKind`, `Entry`, `Value`, `ParseOptions`, `FormatOptions`, `parse_path`, `Value.get`, `get_view`, `at`, `at_view`, `get_path`, `get_path_view`, `get_str`, `get_i64`, `get_f64`, `get_bool`, `get_array`, `get_object`, `as_*` |
| `units.blood` | `parse_duration_ns`, `parse_duration_ms`, `parse_size_bytes`, `Value.as_duration_ns`, `as_duration_ms`, `as_bytes`, `get_duration_ns`, `get_duration_ms`, `get_bytes` |
| `resolver.blood` | `parse`, `parse_bytes`, `parse_with`, `parse_bytes_with`, `parse_with_resolver`, `parse_bytes_with_resolver` |
| `format.blood` | `to_json`, `to_json_pretty`, `to_json_pretty_with`, `to_hocon`, `to_hocon_with` |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `hocon` 0.9.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`55390207722443064`), ABBA interleaving, and `5×` liveness gates. Full harness and all 108 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 102-hocon Benchmark Workload (HOCON Parsing, Path Merging, Substitutions, `+=`, and Lightbend Units)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.551 ms/call | 99.049 ms/call | **Blood 179.86× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2156 KiB | 3600 KiB | -40% |
| **Native ELF binary** (stripped release) | 331.5 KiB | 2005.1 KiB | -83% |
| **Release build time** (cold) | 3.3s | 13.7s | 4.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.156 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 227.6 KiB / **89.5 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 148.5 KiB / **73.4 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=23 executed=23 passed=23 failed=0 skipped=0 refused=0` (0.95s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 179.86× faster natively** (`0.551 ms` vs `99.049 ms`) and Blood runs **100% freestanding in WASM32** (`1.156 ms`, `73.4 KiB` `Oz` gz, `0` host imports), whereas `hocon` 0.9.0 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -83% native ELF, and -40% Peak RSS.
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

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
