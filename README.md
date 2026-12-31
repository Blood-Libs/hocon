# `hocon`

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

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
