# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.5.0] - 2026-12-23

### Added

- Added Python 3.15 support. Python 3.15 requires Polars 2.0 or later, because
  some of Polars 1.x's own Series methods return None there.
- Added Python Polars 2.2 support. Polars 2.2 requires Python 3.11 or later.
  Python 3.10 installs Polars 2.0.

### Changed

- `lookup_path` now lets Polars run filters and slices before the lookup, as
  `lookup` already did. A lazy query that filters on other columns or limits
  rows after a path lookup looks up only the rows it keeps, and strict mode no
  longer raises an error for an invalid IP in a row that such a filter removes.
  Scalar-path lookups also run in streaming batches instead of falling back to
  in-memory execution. Polars may now pass each physical chunk of the input
  column separately, so a column split into many tiny chunks can be slower;
  call `rechunk()` on it before the lookup.
- An explicit `dtype` now reads fields that the schema for a standard
  `database_type` does not list, such as `traits.static_ip_score` in Enterprise
  databases or a field added by a newer database. `lookup_path` and partial
  `lookup` dtypes decode these fields as they would for a custom database.
  Previously they raised a schema-planning error, so such fields could not be
  read. Fields that the schema lists are still checked during planning. A
  misspelled field name in a partial `lookup` dtype, or in a `lookup_path` path
  passed with `dtype`, now gives nulls instead of an error.
- Updated the bundled `maxminddb` crate to 0.34.1, which changes how some
  unusual or corrupt databases behave. A database whose metadata omits the
  optional `languages` key now opens. Previously, lookups on it failed with
  ``missing field `languages` ``. A database whose metadata `description` map
  repeats a language key now fails to open with a `duplicate key` error.
  Previously, it opened normally. A lookup in a corrupt search tree, where an
  address uses every bit without reaching a record, now fails. Previously, it
  returned null. A whole-record `lookup` on a known database type, such as
  GeoLite2-ASN, now fails when a record stores a map key as bytes instead of a
  string. Previously, it decoded the record. `lookup_path` and `lookup` with a
  `dtype` already failed. A value with extended type byte 0 now fails a lookup
  that selects it, or that has to skip over it to reach a selected field.
  Previously, it decoded as null or as a struct of nulls. A lookup whose
  selected fields all come before that value still succeeds. Each new failure
  raises a `ComputeError` for the whole expression, even with `strict=False`.
- Updated the bundled `serde_json` crate to 1.0.157 to clear RUSTSEC-2026-0649,
  RUSTSEC-2026-0650 and RUSTSEC-2026-0659, and the bundled `serde` crates to
  1.0.230, replacing the yanked 1.0.229.

### Fixed

- `lookup_path` now raises `TypeError` when `path` is a plain string or a
  bytes-like value (`bytes`, `bytearray` or `memoryview`). A string such as
  `"uint32"` was split into one-character keys, which returned null for every
  row on custom databases instead of an error, and bytes-like values became
  List indexes. Pass a one-element tuple, such as `("uint32",)`, instead. A
  single-character string such as `"a"` happened to work before and now raises
  as well.
- `lookup_path` with a List dtype now returns null when the path is absent from
  a record, as scalar and Struct paths already did. It previously returned an
  empty List, which could not be told apart from a stored empty array. Code
  that found absent paths by checking for an empty List, for example with
  `.list.len() == 0`, should check `is_null()` instead. A missing List field
  inside a Struct still defaults to an empty List.
- `lookup_path` now raises `TypeError` when `path` is a set, frozenset or
  mapping, such as a dict. A set has no fixed order, so its keys could be read
  in a different order from one run to the next and return different values or
  null, and a dict passed only its keys. Pass a list or tuple instead.
- With `strict=False`, an IPv6 address looked up in an IPv4-only database now
  returns null instead of failing the whole query. With `strict=True`, the
  default, it still raises an error. The documentation now describes both
  cases.
- Categorical, Enum, Decimal, Float16, and Array input columns now raise
  `MMDB lookup input must have String dtype`, like other non-String columns.
  They previously made the plugin panic with only `the plugin panicked`.
- Reduced repeated database reads when the databases in one query exceed the
  cache limit. A lookup now reuses an evicted snapshot while a running
  evaluation still holds it, and the cache evicts the least recently used
  snapshot rather than the oldest one. Opening a database no longer blocks
  lookups against databases that are already cached.
- Lookups now follow a four-byte data pointer whose first byte is 0x3D, 0x3E or
  0x3F. Previously, such a pointer could raise a decoding error or return the
  wrong value. The fix comes from the bundled `maxminddb` crate.

## [0.4.0] - 2026-11-07

### Added

- Added Python Polars 2.1 support. Polars 2.1 requires Python 3.11 or later.
  Python 3.10 installs Polars 2.0.

### Changed

- Updated Rust and Python dependencies, CI actions, development tools, and
  MaxMind-DB test fixtures to their latest compatible versions.

### Fixed

- Accept any encoded integer that fits the requested unsigned dtype on every
  path, including non-negative int32 values. A field can mix types when the
  writer picks the type for each value. Scalar paths and whole-record
  projections previously accepted only some of these types, and List elements
  rejected int32 values. Out-of-range values, including negative values, still
  raise an error rather than truncating, and the error now names the value.
- Accept unsigned values that fit in signed integer dtypes on every path. A
  field can mix int32 and unsigned types when the writer picks the type for each
  value. Scalar paths and whole-record projections previously accepted only
  some of these combinations, and List elements accepted none.
- Accept encoded float values for `dtype=pl.Float64` in scalar paths and
  whole-record projections, as List elements already did.
- Whole-record lookups on standard databases now accept the same encoded types
  as custom dtypes. They previously required the types that MaxMind databases
  use, such as uint32 for `autonomous_system_number`, even though `lookup_path`
  and partial dtypes accepted any type that fit. Decoding errors from these
  lookups now name the database path, for example
  `could not decode ASN record in "<path>": ...`.
- Struct values that are decoded as a whole now keep the first value of a
  repeated map key, as paths and partial dtypes already did. They kept the last
  value before. This covers Structs inside Lists and Struct dtypes in
  `lookup_path`.
- Type errors for Boolean, Float32, String, and Binary List elements now name
  the decoder offset, as scalar paths and whole-record projections already did.

## [0.3.0] - 2026-10-17

### Added

- Added Python Polars 2.0 support while retaining the 1.43.2 minimum.
  Compatibility tests cover explicit in-memory
  and streaming execution, shared lookup expressions, and database snapshots.
- Added benchmark engine selection, isolated operation runs, and shared
  whole-record field selections for Polars version comparisons.

### Changed

- Updated PyO3 to 0.29.3, Rust to 1.99.1, Python development tools, Prettier,
  CI actions, transitive dependencies, and the MaxMind-DB test fixtures.

## [0.2.0] - 2026-09-12

### Changed

- Updated `maxminddb` from 0.30.1 to 0.32.0. Decoder resource limits can reject
  oversized records or metadata that previously decoded successfully. These
  failures raise Polars `ComputeError`, including when `strict=False`.
- Added Python Polars 1.44 support while retaining the 1.43.2 minimum.
- Updated Rust and Python dependencies, Maturin, the Rust toolchain, CI tools,
  and the MaxMind-DB test fixtures. Dependabot now covers the fuzz workspace and
  all Rust and Python dependency types.

## [0.1.3] - 2026-08-26

### Added

- Added inferred whole-record and path schemas for Residential Proxy,
  Anonymous Plus, IP Risk, Static IP Score, and User Count databases, with
  stable public dtype constants.

### Fixed

- Prevented same-path, same-size database replacements with preserved
  modification times from reusing stale cached bytes.

### Changed

- Improved scalar lookup throughput and memory use with borrowed string and
  binary decoding, Polars-native offset hashing, and bounded parallel execution
  for large batches, including coalescing highly fragmented inputs into bounded
  logical tasks without copying their values.
- Bounded retained MMDB reader snapshots to 512 MiB by default, with an
  environment override and explicit errors for evicted obsolete generations.
- Bounded local Rust build artifacts by disabling dev/test debug data and
  incremental caches, and made the full local check default to one Cargo job.

## [0.1.2] - 2026-08-24

### Changed

- Updated the Rust Polars/PyO3 compatibility stack to Polars 0.55 and PyO3
  0.29, resolving the PyO3 iterator-bounds and closure thread-safety
  advisories.

## [0.1.1] - 2026-08-24

### Fixed

- Made README documentation and policy links work when rendered on PyPI.
- Prevented the release verification checkout from shadowing the installed
  wheel.

## [0.1.0] - 2026-08-23

### Added

- Initialized the standalone Rust/Python Polars expression-plugin project.
- Added scalar `lookup_path` expressions and the `.mmdb.lookup_path` namespace.
- Added known City/ASN dtype inference, explicit scalar dtypes for custom MMDBs,
  strictness controls, offset deduplication, and generation-safe reader caching.
- Added whole-record lookups, all nine standard MaxMind record families,
  metadata aliases, direct nested Polars builders, and public schema constants.
- Added schema-guided custom and partial Struct/List decoding with mapping and
  `pl.Struct` parity, planning-time known-schema validation, and fused lookups.
- Added reproducible fixture, real City, and pinned competitor benchmarks with
  peak-memory reporting and bounded large-run controls.
- Added property tests, the complete upstream corruption corpus, four fuzz
  targets, bounded CI fuzzing, custom-decoder allocation hardening, and panic
  containment for corrupt input that triggers upstream parser failures.
- Added API, compatibility, performance, comparison, and security-testing
  documentation and froze the public `0.1` API.
- Added crates.io packaging and OIDC trusted publishing for the native
  implementation crate.

### Changed

- Updated `maxminddb` to 0.30.1, which reports malformed extended data types as
  decoder errors instead of panicking on integer overflow.
- Set the supported Polars floor to 1.43.2 because the 1.43.0 and 1.43.1
  distributions are yanked on PyPI.
