# Changelog

All notable changes to `hocon` are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-Copy `[u8]` Scanner & Parser (`tables.blood`, `ast.blood`, `scanner.blood`):**
  - Full Lightbend HOCON syntax: JSON superset, `#` and `//` comments, optional root `{ ... }`, optional commas, newline separators, `:` / `=` / implicit `{`, `"""..."""` multiline strings with extra trailing quote rules, unquoted strings with horizontal whitespace trimming, dotted and quoted path expressions, and same-line string/array/object concatenation.
  - 256-byte `const` character-class and hex tables, single-pass UTF-8 validation, zero-escape quoted string fast path, simple-key and single-term fast paths, and configurable `max_depth` (`128` default).
  - Full JSON escape decoder including UTF-16 surrogate pairs (`\uD800..\uDBFF` + `\uDC00..\uDFFF`).
- **Layered Merger & Substitution Resolver (`resolver.blood`):**
  - Deep object merging preserving declaration order, last-wins primitive overwrite clearing prior object history, and `+=` array append operator.
  - Forward and backward `${path}` / `${?path}` substitutions, self-referential look-behind (`a = ${a} [3]`, `a = ${a} { b: 2 }`), direct & indirect cycle detection (`ErrorKind.CyclicSubstitution`), memoized path cache, and direct zero-substitution fast path.
  - Sans-I/O `include` resolution (`include "x"`, `file(...)`, `url(...)`, `classpath(...)`, `required(...)`) via in-memory `ParseOptions.includes` or `parse_with_resolver` callbacks, with relative substitution scoping and `max_include_depth` protection, plus in-memory `ParseOptions.env` fallback.
- **Path Helpers & Lightbend Units (`value.blood`, `units.blood`):**
  - `get`, `get_view`, `at`, `at_view`, `get_path`, `get_path_view`, `get_str`, `get_i64`, `get_f64`, `get_bool` (`true`/`false`/`yes`/`no`/`on`/`off`), `get_array`, `get_object`, and `as_*` helpers.
  - Exact integer-preserving duration (`ns`, `us`/`µs`/`μs`, `ms`/bare, `s`, `m`, `h`, `d`, `w`, `mo`, `y`) and byte-size (SI `B/kB/MB/GB/TB/PB/EB` and IEC `K/M/G/T/P/E`, `KiB..EiB`) decoders.
- **Deterministic Serializers (`format.blood`):**
  - `to_json`, `to_json_pretty`, `to_json_pretty_with`, `to_hocon`, and `to_hocon_with`.
- **Verification Suite (`hocon_tests.blood`, `units_format_tests.blood`, `property_tests.blood`):**
  - 23 test suites covering Lightbend HOCON semantics, upstream `hocon.rs` edge cases, sans-I/O includes, cycle detection, duration/byte units, serializer round-trips, and `std.Tape` property & grammar-fuzzing suites.
