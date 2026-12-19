# Comparison matrix

One table of principles against codebases. Each new standards set is compared by adding a column
here, not by writing another prose comparison. The prose comparisons
([lua-musl.md](lua-musl.md), [sqlite-musl.md](sqlite-musl.md), [sqlite-lua.md](sqlite-lua.md),
[lua-musl-sqlite.md](lua-musl-sqlite.md)) explain how the first rows were found.

## How to read and extend it

- A cell names the rules in that codebase's set that hold the principle, by ID without the
  codebase prefix. `(l)` marks a local rule; unmarked rules are core.
- A codebase covered by more than one set keeps one column. The postgres column names rules of
  the first set (`standards/postgres/`) without a prefix and rules of the later sets with their
  full prefix (`PGSTORE-` for `standards/postgres-storage/`, `PGQUERY-` for
  `standards/postgres-query/`, `PGCLIENT-` for `standards/postgres-client/`), each set's rules
  after a `;`. The codebase counts once in
  **Held by** whichever of its sets holds the principle; a set that states the opposite keeps its
  `✗` on its own rules, and the codebase still counts if another of its sets holds it.
- `✗ ID` means the set states the opposite, and `—` means the set has no rule either way.
- To add a codebase, add a column and fill every row from its finished set alone. Then add rows
  for any principle the new set shares with at least one other column. The **Held by** column
  counts the codebases whose cell names rules, and the summary line under each table is updated.
- Fill a column only from the finished `STANDARDS.md`, never from the source or another set, so
  each set stays independent.

## Principles

| # | Principle | Lua | musl | SQLite | curl | nginx | redis | SDL | postgres | Held by |
|---|---|---|---|---|---|---|---|---|---|---|
| P01 | Errors change form once, at the public boundary | ERR-003, API-001 | ERR-001, ERR-002 | ERR-003, API-001 | ERR-004 | — | ERR-006 | — | PGCLIENT-API-006 | 6 |
| P02 | Callers get opaque handles, never the implementation's fields | API-002 | TYP-005 | MOD-003 | MOD-001 | — | MOD-005 | MOD-005 | MOD-005; PGSTORE-MOD-002; PGQUERY-MOD-004; PGCLIENT-MOD-003 | 7 |
| P03 | A failed operation leaves the structure as it was | ERR-007, MEM-003 | ERR-004 | TST-013 (l) (tested after every fault) | ERR-008, MEM-010 (l) | STA-001 | ERR-005 | ERR-007 | ERR-005, ERR-013 (l); PGSTORE-STA-011 (l); PGCLIENT-MEM-007 | 8 |
| P04 | Ownership of an argument passes even when the call fails | ERR-006 | — | API-005 | MEM-004 | — | — | API-018 | — | 4 |
| P05 | Overflow is ruled out before the arithmetic, by a guard that cannot overflow | LIM-003 | LIM-002 | LIM-004 | LIM-003 | LIM-001 (l) | LIM-004 | LIM-001 | LIM-001; PGSTORE-LIM-004; PGQUERY-LIM-005; PGCLIENT-LIM-002 | 8 |
| P06 | Two-sided range checks are one unsigned comparison | LIM-004 | LIM-001 | — | — | — | — | — | — | 2 |
| P07 | Every limit is named, fits its type, and says why | LIM-001, LIM-002 | LIM-003, LIM-006 | LIM-001, LIM-002 | LIM-001 | LIM-004, LIM-006 | LIM-006, MAC-003 | LIM-005 (l) | LIM-002; PGSTORE-TYP-007; PGQUERY-LIM-002; PGCLIENT-LIM-007 (l) | 8 |
| P08 | Data from outside the program is hostile and checked at every read | LIM-006 (l) | LIM-004 | LIM-005, LIM-007, INV-002 | LIM-002, LIM-007, LIM-008 (l) | LIM-003, LIM-005, LIM-008 (l) | LIM-003, LIM-007, LIM-008 | LIM-003 (l), LIM-008 (l) | LIM-003, LIM-004 (l); PGSTORE-LIM-001, PGSTORE-LIM-002; PGQUERY-LIM-002, PGQUERY-LIM-003; PGCLIENT-LIM-001, PGCLIENT-LIM-003, PGCLIENT-LIM-011 | 8 |
| P09 | Input-driven recursion and loops have a cap | LIM-001 | LIM-005 (l) | LIM-006, CTL-003 | CTL-004 (l) | LIM-006 | — | LIM-008 (l) | LIM-007 (l); PGSTORE-INV-012; PGQUERY-LIM-001 | 7 |
| P10 | Bytes are classified as unsigned values, never raw `char` | TYP-009 | TYP-001 | PRT-002 | PRF-004 (l) | TYP-001 | — | — | — | 5 |
| P11 | Platform differences arrive as capabilities with defaults; generic code never asks where it runs | PRT-001, PRT-003 | PRT-001, MAC-002 | MAC-002, PRT-003, PRT-004 | PRT-001, PRT-002 | PRT-001, PRT-002, MOD-006 | PRT-001, PRT-002 | PRT-001, MAC-009 | PRT-001, PRT-005; PGSTORE-PRT-001 (l); PGQUERY-PRT-002 (l); PGCLIENT-PRT-001, PGCLIENT-PRT-003 | 8 |
| P12 | Removing a feature leaves its call sites unchanged | MAC-006 (l) | MOD-002, MAC-001 | MAC-001 | MAC-001 | MAC-003 | PRT-001 | PRT-004 | MAC-001, MAC-008 (l); PGSTORE-MAC-003 (l); PGCLIENT-PRT-002 | 8 |
| P13 | The code compiles in a strict standard dialect | PRT-006 | PRT-009 (l) | — | — | — | PRT-005 (l) | — | PRT-007 | 4 |
| P14 | Visibility is declared, and names show their layer | MOD-002, NAM-001 | API-019, NAM-001 | NAM-001, MOD-003 | NAM-001, MOD-011 (l) | NAM-001, STA-002 | NAM-001, NAM-007 (l) | NAM-001, MOD-002 | MOD-006, NAM-001; PGSTORE-NAM-001; PGQUERY-MOD-001; PGCLIENT-NAM-001 | 8 |
| P15 | A fixed suffix states a variant's contract | NAM-003 | NAM-003 | NAM-003 | NAM-004, API-006 | STA-010 (l) | NAM-005, NAM-006 | NAM-006 (l) | NAM-002; PGSTORE-NAM-005; PGQUERY-NAM-007; PGCLIENT-NAM-004 | 8 |
| P16 | Behaviour lives in one implementation; variants are thin wrappers | API-004, CTL-007 | API-001, NAM-002 | API-002, MOD-008 | API-001 | API-004 | API-007, NAM-002 | API-002, API-003 | API-001; PGSTORE-API-006; PGQUERY-API-005; PGCLIENT-API-005 | 8 |
| P17 | Published interfaces never break; old names stay as thin aliases | PRT-007 (l) | API-005, API-018 (l) | API-002, PRT-006 | API-003 | TYP-005 | — | TYP-003, MOD-006 (l), API-013 (l) | API-017; PGCLIENT-API-004 | 7 |
| P18 | The host controls allocation through a replaceable entry point | MEM-001 | MEM-001 | MEM-001, MOD-002 | MEM-001 | — | MEM-001 | MEM-002 | — | 6 |
| P19 | An object and everything with its lifetime are one allocation | TYP-005 (l) | MEM-003 | MEM-002 | MEM-006 | MEM-001 | TYP-006, PRF-011 (l) | API-015 | TYP-003; PGSTORE-MEM-001; PGCLIENT-MEM-010 (l) | 8 |
| P20 | Use fixed storage first and the heap only when it is outgrown | — | MEM-004 | PRF-002 | PRF-001 | MEM-008 | PRF-005 | MEM-005, TYP-007 (l) | PGSTORE-MEM-005, PGSTORE-PRF-003 | 7 |
| P21 | Mutable state has one known home | STA-001 | STA-001, STA-002 | PRT-001 | STA-001 | STA-001, STA-002 | STA-001, STA-009 | STA-009 | MOD-006; PGQUERY-STA-001; PGCLIENT-STA-001 | 8 |
| P22 | No lock is held across a call into foreign code, and re-entry is guarded | STA-002, STA-004 (l) | STA-006 (l) | STA-006 | STA-002, STA-004 | STA-007 | STA-004 | STA-004, STA-014 (l) | STA-006 (l), STA-003 (l); PGSTORE-STA-002 | 8 |
| P23 | Lock ownership is written down and asserted | STA-002 | — | STA-001, STA-002 | STA-004 | STA-010 (l) | STA-008 (l) | STA-008, INV-005 | DOC-007; PGSTORE-STA-001, PGSTORE-INV-001 | 7 |
| P24 | The common case is short and first; the rare case is out of line | PRF-001 | PRF-002 | PRF-001, PRF-003 | — | PRF-004 | CTL-001, PRF-004 | PRF-001 | PRF-001; PGSTORE-PRF-001; PGQUERY-PRF-003; PGCLIENT-PRF-002 (l), PGCLIENT-PRF-003 (l) | 7 |
| P25 | The first error is latched and later operations do nothing | ERR-015 (l) | ERR-006 (l) | ERR-006 | ERR-005, ERR-006 | — | ERR-011 | — | PGCLIENT-MEM-003, PGCLIENT-ERR-009 | 6 |
| P26 | The error path doesn't need the resource that ran out | ERR-005 | ERR-011 (l) | API-007 | — | MEM-002 | — | — | MEM-007 (l), ERR-009 (l); PGCLIENT-ERR-006 | 5 |
| P27 | Contracts are checked at compile time where possible | PRT-004 (l) | INV-003 | TYP-003, MAC-003 | MAC-002 | PRT-003 | TYP-007, TYP-009 (l) | INV-002 | INV-002; PGSTORE-INV-003; PGQUERY-INV-008 (l); PGCLIENT-INV-002 | 8 |
| P28 | Numeric relationships between constants are asserted where code relies on them | INV-005 | INV-003 | INV-008 | MAC-002, INV-004 (l) | — | — | INV-002 | INV-002, MAC-004; PGSTORE-INV-003; PGQUERY-INV-008 (l); PGCLIENT-INV-002 | 6 |
| P29 | Unusual code cites its cause beside it | DOC-007 (l) | DOC-001, ERR-007 | DOC-006 | DOC-003 | DOC-003 | DOC-002 | DOC-008, DOC-011 | DOC-003, DOC-006; PGSTORE-DOC-006; PGQUERY-DOC-004; PGCLIENT-DOC-004, PGCLIENT-DOC-005 | 8 |
| P30 | An abandoned approach is recorded where someone would retry it | DOC-007 (l) | MAC-006 | DOC-010 | — | MAC-005 | DOC-002 | MAC-008 | PGSTORE-DOC-006; PGQUERY-DOC-004 | 7 |
| P31 | Values handed back by callbacks and plugins are untrusted | LIM-009 (l) | — | LIM-009 | LIM-001 | — | — | — | — | 3 |
| P32 | Internal invariants are asserted, in debug builds only | INV-001 | ✗ INV-001 | INV-001, INV-007 | INV-001 | ✗ INV-001 | ✗ INV-001 | INV-001, INV-003 (l) | INV-001; PGSTORE-INV-002; PGQUERY-INV-001; PGCLIENT-INV-001 | 5 |
| P33 | API misuse is checked separately from internal assertions | INV-002 (l) | — | API-003 | INV-001 | — | — | ERR-004, INV-001 | INV-001, ERR-002; PGSTORE-INV-005; PGQUERY-INV-002; PGCLIENT-INV-001, PGCLIENT-LIM-010 (l) | 5 |
| P34 | The test build comes from the same sources and is made harder: shrunk limits, forced rare paths | TST-001, TST-002, TST-004 | — | TST-003, TST-007 | TST-002 | — | MAC-004 | TST-004 | TST-001, TST-005; PGSTORE-TST-004; PGQUERY-TST-012 (l); PGCLIENT-TST-008 (l) | 6 |
| P35 | Failure is injected at every allocation in turn, and each must end cleanly | TST-006 (l) | — | TST-013 (l) | TST-010 (l) | — | — | — | — | 3 |
| P36 | Every function has a contract comment | DOC-002 | ✗ DOC-001 | DOC-002 | DOC-002 | ✗ DOC-002 | DOC-001 | DOC-001, DOC-010 | DOC-002; PGSTORE-DOC-002; PGQUERY-DOC-002; PGCLIENT-DOC-002 | 6 |
| P37 | Every struct field has a comment saying what it holds | DOC-006 | — | DOC-003 | DOC-002 | — | DOC-003 | DOC-005 (l) | PGQUERY-DOC-007; PGCLIENT-DOC-006 | 6 |
| P38 | One cleanup exit per function, reached by `goto` | ✗ CTL-002 | CTL-001 | CTL-001 | ERR-001 | ERR-004 | ERR-001 | CTL-003 | CTL-006; PGSTORE-CTL-003; PGQUERY-CTL-006; PGCLIENT-CTL-001 | 7 |
| P39 | Swappable implementations are tables of function pointers; shared code calls only through the table | — | API-007 (l) | MOD-002, CTL-002 | MOD-002, TYP-006 | MOD-005 | MOD-003 | MOD-011 (l) | API-003, API-002 (l); PGSTORE-API-005; PGQUERY-API-011; PGCLIENT-API-011 (l) | 7 |
| P40 | Out-parameters get their failure value before the first point of failure | — | — | API-004 | API-004 | — | — | API-017 | PGCLIENT-API-008 | 4 |
| P41 | Destructors accept NULL as a harmless no-op | — | — | API-006 | MEM-005 | — | — | API-007 | ✗ MEM-002; PGCLIENT-API-002 | 4 |
| P42 | Debug builds track every allocation, and a leak fails the test | — | — | TST-016 (l), INV-011 (l) | TST-009 | — | — | TST-011 (l), MEM-002 | TST-002 (l) | 4 |
| P43 | A structure's invariants are checked by debug-only validator functions | INV-008 (l) | — | INV-005 | INV-003 | — | TST-007 | — | INV-004; PGSTORE-INV-002; PGQUERY-INV-003 | 5 |
| P44 | Every feature switch is kept building and checked against one list | — | — | MAC-003 | PRT-003 | — | — | — | — | 2 |
| P45 | Tracing goes through per-module macros that compile to nothing when off | — | — | TST-006 | TST-003, PRF-002 | TST-001, PRF-002 | TST-007 | TST-002 | TST-001; PGQUERY-TST-011; PGCLIENT-MAC-005 (l) | 6 |
| P46 | Integer narrowing is checked or clamped, never a bare cast | LIM-006 (l) | LIM-011 | — | LIM-004 | — | — | LIM-001 | PGCLIENT-LIM-002 | 5 |
| P47 | Strings are pointer plus length, never relying on NUL termination | — | — | — | API-010 | API-005 | API-011 | — | — | 3 |
| P48 | Containers are intrusive: the link lives inside the element, so linking allocates nothing | — | — | — | MEM-008 | API-009 | — | TYP-006 | MEM-008 | 4 |
| P49 | Time is read once per step and passed down or cached | — | — | — | API-006 | STA-004 | PRF-002, STA-013 | — | — | 3 |
| P50 | Parsers of network input are resumable state machines | — | — | — | CTL-002 (l) | CTL-006 | CTL-005 (l) | — | PGCLIENT-CTL-003 (l), PGCLIENT-CTL-004 (l) | 4 |
| P51 | "Not finished, call again" is a status of its own, never a failure | — | — | — | API-005 | API-001, API-011 | — | — | API-013 (l); PGCLIENT-API-007 | 3 |
| P52 | Static tables end in a sentinel entry and are walked to it | API-007 | — | — | — | TYP-004 | — | MOD-011 (l), TST-005 (l) | PGCLIENT-TYP-003 | 4 |
| P53 | The C library and system calls are reached through the project's own wrappers | — | — | PRT-005 (l) | PRT-002 | PRT-001 | PRT-001 | MOD-010 | API-016, MAC-007 (l); PGSTORE-MOD-005; PGCLIENT-NAM-005 (l) | 6 |
| P54 | A failure is reported once, where it is detected | — | — | ERR-001 | ERR-003 | ERR-002 | — | ERR-002 | PGCLIENT-ERR-002 | 5 |
| P55 | Boolean flags are one-bit fields | — | — | — | TYP-002 | TYP-002 | TYP-007 | — | — | 3 |
| P56 | Signal handlers only set a flag; the main loop does the work | STA-003 (l) | — | — | — | STA-009 | STA-002 (l) | STA-012 (l) | STA-001; PGCLIENT-STA-004 | 5 |
| P57 | Small fixed-size objects are recycled through free lists, not freed | — | — | — | PRF-003 | MEM-005 | — | PRF-005 | PGCLIENT-PRF-001 (l) | 4 |
| P58 | Callbacks carry an opaque context pointer, stored and passed with the function | API-006 | — | — | — | API-010 | API-005 | API-004 | API-003; PGQUERY-API-022; PGCLIENT-MOD-005 | 5 |
| P59 | Out-parameters are optional: NULL means the caller does not want the value | API-005 | — | — | — | — | API-015 | API-017 | PGSTORE-API-008; PGQUERY-API-004 | 4 |
| P60 | `errno` is saved before any call that could change it | ERR-013 (l) | ERR-003 | — | — | ERR-002 | ERR-014 | — | ERR-004; PGSTORE-ERR-008; PGCLIENT-ERR-007 | 5 |
| P61 | Statement macros are wrapped in `do { } while (0)` | ✗ MAC-002 (l) | — | — | MAC-003 | ✗ MAC-002 | MAC-001 | MAC-002 | MAC-001; PGSTORE-MAC-001; PGQUERY-MAC-001; PGCLIENT-MAC-002 | 4 |
| P62 | Long-running background work runs in bounded steps against a budget | CTL-003 (l) | — | — | — | — | PRF-001 | — | — | 2 |
| P63 | Large files are divided into titled sections by banner comments | DOC-003 | — | — | — | — | DOC-004 | — | PGQUERY-DOC-009 (l) | 3 |
| P64 | Each subsystem has a design write-up: format, algorithm, trade-offs, diagrams | — | — | DOC-007 | DOC-004 | — | DOC-005 | — | DOC-007; PGSTORE-DOC-003; PGQUERY-DOC-006 | 4 |
| P65 | A call that may reallocate an object warns that pointers into it die, and callers re-derive them | MEM-005 | — | MEM-011 (l) | — | — | API-010 | — | API-005; PGQUERY-MEM-007 (l) | 4 |
| P66 | Containers release elements only through a destructor the caller supplies | — | — | — | MEM-008 | — | API-012 | — | — | 2 |
| P67 | Internal event counters are exposed so tests can assert on them | — | — | TST-008 | — | — | TST-008 | — | — | 2 |
| P68 | Buffers grow geometrically, with a cap on the step or the size | — | MEM-007 | — | — | — | PRF-007, LIM-006 | — | PRF-003 (l); PGQUERY-MEM-007 (l), PGQUERY-PRF-007 (l); PGCLIENT-PRF-001 (l) | 3 |
| P69 | The server is tested as a black box through its real interface | — | — | — | — | TST-011 (l) | TST-003 | — | TST-008 (l), TST-011 (l); PGSTORE-TST-008 (l); PGQUERY-TST-001 (l); PGCLIENT-TST-004 (l) | 3 |
| P70 | Shared immutable objects are reference-counted | — | — | — | MEM-007 | — | MEM-003 | MEM-008 (l) | TYP-005 (l) | 4 |
| P71 | Intentional `switch` fall-through is marked at the site | CTL-006 | — | CTL-004 | — | — | — | MAC-006 | CTL-005; PGQUERY-CTL-007 | 4 |
| P72 | The build turns on a strict warning set and keeps the code warning-free | PRT-006 | INV-005 (l) | — | TST-016 (l) | TST-008 (l) | PRT-005 (l) | TST-016 (l) | PRT-008 (l) | 7 |
| P73 | Every time value carries its unit in its name or type | — | — | — | — | — | NAM-003 | NAM-005 | — | 2 |
| P74 | Code follows one fixed layout: indent, braces, spacing | — | — | — | — | CTL-002 | — | CTL-004 | DOC-010, NAM-007; PGCLIENT-DOC-007 | 3 |
| P75 | Functions open with guard clauses that return early, so the main path stays unindented | — | PRF-002 | — | — | — | CTL-001 | CTL-001 | — | 3 |
| P76 | A function also offered as a macro is defined out of line after `#undef` | — | MAC-003 | — | — | — | — | MAC-005 (l) | MAC-007 (l) | 3 |
| P77 | Memory belongs to a region tied to a lifetime and is freed all at once | — | — | — | — | MEM-001 | — | — | MEM-001; PGSTORE-MEM-006; PGQUERY-MEM-001, PGQUERY-MEM-002; PGCLIENT-MEM-010 (l) | 2 |
| P78 | Non-memory resources are registered with an owner that releases them on cleanup or error | — | — | — | — | MEM-002 | — | — | MEM-009; PGSTORE-ERR-006 | 2 |
| P79 | Generated files say "do not edit" and name their generator | — | — | — | — | — | — | MOD-007 | MOD-003 | 2 |
| P80 | Every source file opens with the same header block | — | — | DOC-001 | — | — | — | MOD-001 | DOC-001; PGSTORE-DOC-001; PGQUERY-DOC-001; PGCLIENT-DOC-001 | 3 |
| P81 | Error messages are lowercase fragments with no final period | ERR-009 | — | — | — | — | — | — | ERR-003; PGQUERY-ERR-003; PGCLIENT-ERR-004 | 2 |
| P82 | Repeated lists are X-macros, expanded by a local macro that is `#undef`'d after use | — | — | — | — | — | — | MAC-001 | MAC-003; PGSTORE-MAC-002 (l); PGQUERY-MAC-002 (l) | 2 |
| P83 | All-zero bits are the valid default or "unset" state, so a zeroed object needs no initialisation | — | API-006 (l) | — | — | MEM-004 | — | — | PGSTORE-TYP-003; PGCLIENT-TYP-001 | 3 |
| P84 | Named fault-injection points are built into production code at windows ordinary input cannot reach, costing nothing when off | — | — | TST-003 | — | — | TST-005 (l) | — | MAC-008 (l); PGSTORE-TST-002; PGQUERY-TST-010 (l); PGCLIENT-TST-019 (l) | 3 |
| P85 | Trees are traversed through one shared walker: a stack-local context struct and a callback, with recursion left to the generic walker | — | — | API-009 | — | — | — | — | PGQUERY-CTL-003, PGQUERY-MOD-005 | 2 |
| P86 | Nested work that needs different global or context settings saves the old value, sets its own and restores it before returning | — | — | — | — | — | STA-004 | — | MEM-003, STA-003 (l); PGQUERY-CTL-002; PGCLIENT-STA-008 (l) | 2 |

Summary: of 86 principles, 14 are held by all eight codebases, 10 by seven, 9 by six, 10 by five, 15 by four, 15 by three, and 13 by two.

## Choices that differ

Where codebases take different positions on the same question. Add a column per codebase as for
the principles.

| Question | Lua | musl | SQLite | curl | nginx | redis | SDL | postgres |
|---|---|---|---|---|---|---|---|---|
| How do errors travel? | Raised with `longjmp` to a protected call (ERR-001, ERR-002) | `errno` and return codes, as the standard says (ERR-001, ERR-002) | Return codes, plus a sticky out-of-memory flag (ERR-003) | Return codes (`CURLcode`), with a latched first error per object (API-004, ERR-006) | `ngx_int_t` status codes, with HTTP statuses in the same channel (API-001, API-002) | `C_OK`/`C_ERR` return codes; a command fails by sending one error reply (API-001, ERR-006) | `bool`/NULL/0/-1 returns, with a per-thread message set in the same statement by `SDL_SetError` (API-001, ERR-001) | Raised with `ereport`/`elog`, which `longjmp` at ERROR and above; soft-error and `elevel` forms where throwing is wrong (ERR-001, API-008) |
| How is cleanup done? | By the unwinder and finalizers; never `goto` (CTL-002, ERR-006) | `goto` to tail labels (CTL-001) | `goto` to one cleanup label (CTL-001) | `goto` to one `out:` label (ERR-001) | `goto` to a named end label; memory by destroying the owning pool (ERR-004, MEM-001) | `goto` to cleanup labels named for the failure (ERR-001) | `goto` to one cleanup label, or inline unwinding in short constructors; half-built objects through their own destroy function (CTL-003, ERR-006) | By error recovery: memory contexts are reset and resource owners release what is registered; `goto` to one exit within a function (MEM-001, MEM-009, CTL-006) |
| What happens to an impossible state in release builds? | Harmless result (INV-004) | Immediate crash (INV-002) | Harmless result; `ALWAYS()`/`NEVER()` keep the branch (INV-001, INV-010) | Safe handling after a `DEBUGASSERT` (INV-002) | Logged at ALERT, passed to a debug hook, then recovered from (INV-001) | Panic: assertions stay on in release builds (INV-001, INV-002) | Depends on the assertion level: `SDL_assert` is off in release builds, `SDL_assert_release` stays on (INV-001, INV-003, l) | `Assert` is compiled out; checks that must stay are `elog(ERROR)`, and corrupted shared state is PANIC (INV-001, ERR-002; ERR-015, l) |
| Is mutable global state allowed? | No (STA-001) | Yes, in one hidden struct (STA-001) | Yes, in per-module `SQLITE_WSD` structs (PRT-001) | No; only what global init sets, under its lock (STA-001) | Yes, `ngx_` globals each defined in one file (STA-002) | Yes, in the one global `server` struct (STA-001) | Yes, one file-static struct per subsystem, reset by its quit function (STA-009, MEM-006) | Yes: process globals defined in one place and declared `extern PGDLLIMPORT` (MOD-006) |
| What is the unit of source? | Modules; can build as one file (MOD-006, l) | One public function per file (MOD-001) | Subsystem files, shipped amalgamated (MOD-006) | Subsystem files; an optional feature wraps its whole file (MOD-006) | Modules: one file with an `ngx_module_t` record (MOD-003) | Subsystem files; one file per data type (MOD-006, l) | Subsystems: a portable front end plus per-platform backends behind internal headers (MOD-002; MOD-003, l) | Subsystem directories with a README; one file per module (DOC-007) |
| How is the build configured? | One documented config header (PRT-002, l) | No `config.h`; make variables only (PRT-008, l) | Hundreds of omit/enable options (MAC-003) | `CURL_DISABLE_*` options, checked across both build systems, code and docs (PRT-003) | A shell configure that probes capabilities into `NGX_HAVE_*` macros (PRT-005) | Make variables, with platform detection in `config.h` (PRT-001, PRT-006, l) | CMake probes into `HAVE_*` macros; each backend has a gated check that sets its driver macro (PRT-001; PRT-008, l) | Meson or autoconf probes into `HAVE_*`, with decisions as `USE_*` (PRT-001) |
| Where are the tests? | In the tree; test build through an injected header (TST-001) | Not in the tree | In the tree; seams built into the shipping code (TST-001 to TST-009) | In the tree; declarative test data files plus debug-build hooks (TST-007, l; TST-002) | In a separate repository; black-box tests of the built server (TST-011, l) | In the tree: a black-box Tcl suite, plus C unit tests at the end of each structure's file (TST-003, TST-001) | In the tree: a harness library with one automated suite per subsystem, driven through the public API (MOD-013, l; TST-005, l) | In the tree: SQL regression scripts diffed against expected output, Perl TAP tests, and test modules for C interfaces (TST-008, TST-010, TST-012, l) |
| How much is commented? | A contract on every function (DOC-002) | Only what the code cannot show (DOC-001) | A contract on every function, plus requirement IDs (DOC-002, DOC-004) | A contract on every internal interface, plus RFC and issue citations (DOC-002, DOC-003) | Only why; no per-function doc comments (DOC-002, DOC-003) | A contract on every non-trivial function, design essays, and the reasons behind choices (DOC-001, DOC-005, DOC-002) | A full reference comment on every public declaration, and contracts at internal prototypes (DOC-001, DOC-010) | A header block on every file, a contract on every non-trivial function, README design essays (DOC-001, DOC-002, DOC-007) |
| How is the parser written? | By hand, recursive descent (CTL-004, l) | — | Generated from a grammar (MOD-005) | By hand, as resumable state machines (CTL-002, l) | By hand, as byte-level state machines (CTL-006) | — | — | — |
| Size or speed by default? | Speed in the interpreter loop (PRF-003, l) | Size (PRF-001) | — | — | — | Size first: compact encodings, converted past a threshold (TYP-005) | — | — |
| Does a switch over an internal enum have a `default`? | Yes: `lua_assert(0)` plus a harmless result (INV-004) | — | Yes: a harmless result, with an assert (INV-010) | No, so the compiler flags a missing value (INV-004, l) | — | Yes: `serverPanic` (INV-002) | — | No, so the compiler flags a missing value; `default: elog(ERROR)` only for values that may be out of range (CTL-005) |
| Where are known gaps recorded? | — | `FIXME`/`TODO` at the site (DOC-005) | — | In the documentation, never in the source (DOC-005) | In place: `#if 0` blocks, `STUB` and `TODO` comments (MAC-005) | — | In place, as `!!! FIXME:` comments (DOC-007) | In place, as `XXX` comments (DOC-005) |
| What happens when an allocation fails? | One emergency collection and retry, then an error is raised without allocating (MEM-007, l; ERR-005) | — | A sticky per-connection out-of-memory flag (ERR-003) | — | Every allocation is NULL-tested and the failure returned; the allocator logs it (ERR-001) | Fatal: the aborting allocator is never checked, except `try` allocations sized by input (ERR-010) | The failure is returned as NULL or `false`; the allocator wrapper has already set "Out of memory", and best-effort steps are dropped (ERR-002, ERR-009) | `palloc` throws an ERROR; explicit no-OOM variants return NULL (MEM-002, ERR-012) |
