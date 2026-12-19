# Inventory

Sizes come from `scc` 4.1.0 and count code lines only, without blanks or comments. All
checkouts are in `~/Documents/opensource/`.

## Versions analysed

| Codebase | Version | Commit | Source |
|---|---|---|---|
| SDL | release-3.4.0+ | `40c03e4a9150` (2026-12-18) | git |
| curl | curl-8_24_0+ | `d8e5ae3e7859` (2026-12-18) | git |
| lua | v5.5.1+ | `febad3d25596` (2026-12-16) | git |
| musl | 1.2.6 | n/a | tarball |
| nginx | release-1.31.11+ | `b4cf1d277be3` (2026-12-17) | git |
| postgres | 19.0 | n/a | tarball |
| redis | 8.12-m02-int+ | `41eb2cb372fb` (2026-12-18) | git |
| sqlite | trunk | `fcd110ab6105` (2026-12-19) | git |

## Whole repository

Covers every language scc recognises.

| Codebase | Files | Code lines | `.c` files | `.c` code | `.h` files | `.h` code | Largest other languages |
|---|---:|---:|---:|---:|---:|---:|---|
| lua | 106 | 37,371 | 40 | 20,181 | 28 | 2,774 | Lua 14K (test suite) |
| musl | 2,652 | 96,716 | 1,608 | 51,773 | 646 | 34,376 | Assembly 7K |
| nginx | 458 | 218,373 | 268 | 174,403 | 142 | 10,647 | XML 29K |
| curl | 2,391 | 363,320 | 860 | 210,173 | 268 | 17,739 | Markdown 62K, Perl 24K, Python 13K |
| sqlite | 746 | 465,311 | 326 | 315,191 | 53 | 9,771 | Tcl 28K, Autoconf 26K, JavaScript 17K |
| redis | 1,895 | 483,482 | 504 | 260,726 | 315 | 35,678 | Tcl 98K (tests), JSON 31K |
| SDL | 2,101 | 776,581 | 757 | 363,576 | 723 | 205,686 | HEX 57K, C++ headers 42K, Objective-C 18K |
| postgres | 4,713 | 1,428,803 | 1,610 | 987,548 | 1,009 | 117,805 | SQL 140K, Perl 71K |

## Core C code

C and header code (`.c` + `.h`) in the folders that make up each project's own implementation,
without tests, vendored libraries, examples or build tooling.

| Codebase | Core folders | Files | Code lines | Left out |
|---|---|---:|---:|---|
| lua | repository root | 68 | 22,955 | `testes/` (Lua test suite) |
| musl | `src/`, `include/`, `arch/`, `ldso/` | 2,193 | 86,439 | `compat/`, `crt/` (small) |
| curl | `lib/` (library), `src/` (CLI), `include/` | 483 | 151,028 | `tests/` 65K, `docs/` examples 9K |
| sqlite | `src/` | 149 | 148,982 | `ext/` 121K (extensions), `test/`, `tool/`, `autosetup/` |
| redis | `src/` | 227 | 157,453 | `deps/` 127K vendored (jemalloc 62K, croaring 24K, lua 15K, hiredis 10K, tre 9K), `tests/` 12K, `modules/` 5K |
| nginx | `src/` | 410 | 185,050 | none |
| SDL | `src/`, `include/` | 1,277 | 530,871 | `test/` 75K, `examples/` 6K. `src/` itself contains vendored headers: `video/khronos` 63K, `video/directx` 34K |
| postgres | `src/` | 2,340 | 1,022,684 | `contrib/` 78K. Inside `src/`: `backend/` 696K, `include/` 101K, `bin/` 93K, `interfaces/` 49K, `pl/` 26K |

## Fitting each one into an analysis

- **Lua** is small enough to read as one coherent system.
- **musl** has the most files (about 1,600 in `src/`), but each is a short, standalone function. It
  can be analysed one subsystem at a time.
- **curl, sqlite, redis and nginx** each have a core of 150–185K lines. Each needs splitting by
  subsystem, but every subsystem is a unit that can be read whole.
- **SDL** is mostly platform backends (`video/` alone is 209K). Its standards come from a chosen
  core of about 63K lines of source plus the matching public headers, with audio as the one sample
  of its driver model; `standards/sdl/SCOPE.md` sets it out.
- **postgres** is about ten times Lua's size and more, so it is covered in passes of about 64K
  lines of code each. The first set covers the runtime infrastructure, the second
  (`standards/postgres-storage/`) the storage engine and transactions, the third
  (`standards/postgres-query/`) the query pipeline, and the fourth (`standards/postgres-client/`)
  the client side; `standards/postgres/SCOPE.md` lists all four passes.
