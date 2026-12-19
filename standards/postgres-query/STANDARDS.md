# postgres query standards

| | |
|---|---|
| Codebase | PostgreSQL (`~/Documents/opensource/postgres/postgresql-19.0`) |
| Version | 19.0 (release tarball) |
| Commit | n/a (tarball, no git history) |
| Extracted | 2026-12-19 |
| Scope | The server's query pipeline on Linux, as defined in [SCOPE.md](SCOPE.md): the raw parser and parse analysis; the rewriter and row-level security; the executor framework, tuple slots and instrumentation; expression compilation and interpretation; a representative set of executor nodes (scans, sort, limit, append, the three join methods, aggregation, subplans); the planner's top level, base-relation paths, path nodes, plan creation and fix-up; portals, utility dispatch, EXPLAIN, prepared statements and cursors; and the tests for these. Left out: the runtime infrastructure and the storage engine (the first and second postgres sets, in `standards/postgres/` and `standards/postgres-storage/`), the rest of `commands/`, the cost model, join search and the other planner and executor files, parallel query, JIT, `utils/adt/`, client programs, `contrib/`, the procedural languages and other platforms. Where in-scope code calls into a left-out part, rules describe only the hook. Rules describe how the code is normally written, not its edge cases. This is the third postgres set; its rule IDs start `PGQUERY-` so it can sit beside the others. |
| Areas | A parser and analysis: `parser/` (`parser.c`, `scan.l`, `gram.y`, `analyze.c`, `parse_node.c`, `parse_relation.c`, `parse_target.c`, `parse_clause.c`, `parse_expr.c`, `parse_func.c`, `parse_oper.c`, `parse_type.c`) · B rewriter: `rewrite/` · C executor framework: `executor/` `execMain.c`, `execProcnode.c`, `execUtils.c`, `execTuples.c`, `execAmi.c`, `execScan.c`, `execJunk.c`, `execIndexing.c`, `instrument.c`, `execCurrent.c`, `execPartition.c` · D expression evaluation: `executor/` `execExpr.c`, `execExprInterp.c`, `execSRF.c`, `execGrouping.c` · E executor nodes: `executor/node*.c` for SeqScan, IndexScan, Sort, Material, Limit, Result, Append, NestLoop, HashJoin, Hash, MergeJoin, Agg, SubPlan, LockRows and Unique · F planner: `optimizer/plan/` `planner.c`, `planmain.c`, `createplan.c`, `setrefs.c`, `optimizer/path/allpaths.c`, `optimizer/util/pathnode.c` · G portals, utility and tests: `tcop/` `pquery.c`, `utility.c`, `dest.c`, `commands/` `explain.c`, `prepare.c`, `portalcmds.c`, the regression suite's query tests, and the test modules `test_rls_hooks`, `test_oat_hooks`, `delay_execution`, `test_predtest` and `test_parser`. Backend paths are under `src/backend/`, with their headers under `src/include/`. |
| Sampled | Read in part: `gram.y`, `scan.l`, `analyze.c`, `parse_relation.c`, `parse_clause.c`, `parse_expr.c`, `parse_func.c`, `rewriteHandler.c`, `execMain.c`, `execUtils.c`, `execTuples.c`, `execPartition.c`, `execExpr.c`, `execExprInterp.c`, `nodeIndexscan.c`, `nodeHashjoin.c`, `nodeHash.c`, `nodeAgg.c`, `planner.c`, `createplan.c`, `allpaths.c`, `pathnode.c`, `utility.c`, `explain.c` and the regression scripts (a few each, the rest searched). Every claim about "all" or "every" rests on a search across the in-scope tree, with the count given in the rule. |
| Rules | 145 (core: 78, local: 67) |

Extracted by the procedure in [method/extraction.md](../../method/extraction.md), in the format
of [method/rule-schema.md](../../method/rule-schema.md). Every `file:line` reference is relative to
the postgresql-19.0 source root, and each was opened in the source and confirmed while the set was
merged. A rule is core when its checked evidence spans at least three of the seven areas above and
the pattern is the normal form across them.

## Character of the codebase

PostgreSQL's query pipeline is a chain of tree transformations: a SQL string becomes a raw parse
tree, then a query tree, then a rewritten query, a plan, and a tree of executor states. Most of its
rules are about handling those trees safely and keeping each stage's job separate.

- **Trees are tagged and walked one way.** Every node starts with its tag, subtypes embed the
  parent first, and dispatch is a `switch (nodeTag(x))` with one case per type and an erroring
  default. Recursion goes through shared walker and mutator functions; a pass is an entry
  function, a context struct and a callback.
- **Shared trees are copied before they change, and plans are read-only.** Anything that may come
  from a cache or a caller is copied before it is edited. The executor never writes to the plan:
  all run-time state lives in a parallel tree of state nodes.
- **Memory follows the query and the row.** Everything for a query lives in one per-query context
  that is deleted at the end, so nothing has a destroy function and error paths free nothing.
  Per-row work runs in a per-tuple context reset each cycle.
- **Each stage rechecks what matters.** Plan-shape assumptions are `Assert`s, but anything whose
  failure would silently give wrong answers (types, limits, input order) is checked again at run
  time with a real error. Recursion over user input calls `check_stack_depth()`.
- **Pay once, not per row.** Set-up happens at initialisation or on first use, and the per-row
  path is specialised for the node's or expression's actual configuration.
- **Extension points have one shape.** A hook is a NULL-initialised global of a named type; a
  replaceable entry point calls it if set and otherwise an exported `standard_` function the hook
  can chain to.
- **Messages are part of the interface.** User errors carry an SQLSTATE, a cursor position where
  one exists, and a translatable message in a fixed style; internal "cannot happen" errors use
  `elog`.
- **Tests compare whole outputs.** Regression tests diff full output against expected files, plans
  are checked with `EXPLAIN (COSTS OFF)`, and output is kept deterministic down to the planner's
  tie-breaking.

## Using this set in an audit

- **Core** rules hold across postgres's query pipeline and reflect its general convictions.
  **Local** rules belong to one area (the expression interpreter, the planner's path search, the
  regression suite). They are just as deliberate, but apply only where the target has a matching
  part.
- The set covers only the query pipeline. It is independent of the other postgres sets, so they
  overlap where postgres holds a conviction everywhere (error levels and message style, file
  banners, hooks); each states it from its own evidence. Silence on storage, data types or client
  code means those parts were not read here.
- Read **Applies when** and **Don't apply when** before recommending a rule. Many rules assume a
  compiler-like pipeline of tree transformations. They fit a target with a parser, a query
  builder, a template engine or any multi-stage transform; elsewhere recommend the idea behind a
  rule only where the target has the same problem (for example, copying shared data before editing
  it, or rechecking an earlier stage's promises where a mistake would be silent).
- Most rules are both stated and practised: postgres documents these conventions in its READMEs,
  header comments and the regression-test documentation, and the code was checked to follow them.
  Exceptions the code makes are recorded inside each rule, under Check or Evidence. A target is
  not held to a stricter standard than postgres keeps.
- **Transfer** marks which rules carry over to non-C targets: `any language` ideas (101 rules)
  apply to PHP or Python code, `C-family` (33) to systems languages, and `C-specific` (11) only
  to C.
- PostgreSQL is released under the PostgreSQL Licence, and every source file opens with its
  copyright lines (PGQUERY-DOC-001). Don't recommend copying that header or any licence grant into
  code that has a different owner or licence.

## Rule index

**MOD: Module structure**

| ID | Rule | Strength |
|---|---|---|
| PGQUERY-MOD-001 | Give each `.c` file a header that declares only its extern functions and the types their signatures need (or, where many small files share one header, a section per defining file), and declare the file's static functions in one prototype block after the includes. | core |
| PGQUERY-MOD-002 | Split a subsystem into one file per syntactic area, pipeline phase or node type, say in each file's header which job it does, and keep all per-node-type dispatch switches for one family of operations in one file. | core |
| PGQUERY-MOD-003 | Include `postgres.h` first in every backend `.c` file, then system headers, then the project headers sorted by path. | core |
| PGQUERY-MOD-004 | Keep headers light and boundaries opaque: forward-declare a struct used only by pointer with a comment naming the include it avoids, give outside callers one API header that treats internal structs as opaque typedefs, and keep private helper structs and low-level formats in the implementing file or a narrow header. | core |
| PGQUERY-MOD-005 | Keep the knowledge of which node fields hold sub-trees in one generic traversal module, and have every tree pass call its walker or mutator for the node types it does not handle itself. | core |
| PGQUERY-MOD-006 | Keep the raw lexer and grammar free of catalog access and changeable state, and defer everything that depends on them to parse analysis. | local |
| PGQUERY-MOD-007 | Keep expression compilation independent of the evaluation technology, and ready every compiled program through one function that chooses the evaluator. | local |
| PGQUERY-MOD-008 | Make each test module a self-contained directory holding its C source, a README, a Makefile and a meson.build that list the same tests and options, and its test inputs with expected output. | local |

**NAM: Naming**

| ID | Rule | Strength |
|---|---|---|
| PGQUERY-NAM-001 | Pass each pipeline context under one fixed name everywhere (`pstate`, `root`, `estate`, `econtext`, `es`), and make the parser's and planner's context the first parameter of every function that takes it. | core |
| PGQUERY-NAM-002 | Name per-node-type functions by one verb template per phase: `transform<X>` in analysis, `ExecInit<Node>`/`Exec<Node>`/`ExecEnd<Node>`/`ExecReScan<Node>` in the executor, `create_<kind>_path`, `create_<kind>_plan` and `make_<kind>` in the planner, and `ExecInit*`/`ExecPrepare*`/`ExecBuild*`/`ExecEval*`/`ExecJust*` for expressions. | core |
| PGQUERY-NAM-003 | Name tree-pass callbacks `<purpose>_walker` (read-only, returns bool) or `<purpose>_mutator` (returns a rebuilt copy), and in the rewriter and planner name the pass's state struct `<purpose>_context` and its public entry `<purpose>`. | core |
| PGQUERY-NAM-004 | Give the members of each enum and flag family a common upper-case prefix naming the family. | core |
| PGQUERY-NAM-005 | Prefix the fields of each major state struct with a short tag for that struct, and name the embedded parent state `ps`, `ss` or `js`. | core |
| PGQUERY-NAM-006 | Name paired lifecycle functions with fixed antonyms on the same noun: Create/Free, Create/Destroy, make/free, Open/Close, Start/End, Start/Stop, Register/Unregister. | core |
| PGQUERY-NAM-007 | Name the static body shared by several public wrappers with an `Internal`, `_internal` or `Impl` suffix. | core |
| PGQUERY-NAM-008 | Name an extension hook `<thing>_hook`, its function-pointer type `<thing>_hook_type`, and the built-in behaviour a replacing hook stands in for `standard_<thing>`. | core |
| PGQUERY-NAM-009 | Give every object a test creates a test namespace prefix (`regress_` roles, module-named settings), and enforce the role prefix in test builds. | local |

**API: Interface design**

| ID | Rule | Strength |
|---|---|---|
| PGQUERY-API-001 | Expose each extension point as a NULL-initialised global hook of a named `<name>_hook_type` function-pointer type, declared `extern PGDLLIMPORT`, and make a replaceable stage `X()` a thin dispatcher that calls the hook if set and otherwise an exported `standard_X()` the hook can chain to. | core |
| PGQUERY-API-002 | Call a hook that may add alternatives after core has made its own candidates and before anything selects among them or depends on the final list. | local |
| PGQUERY-API-003 | Give a function that can fail a boolean argument choosing between raising the error and returning a failure value (`missing_ok`, `noError`, `throwError`, `emitError`, `ereport_on_violation`, `violationOK`), and state in its comment what is returned on soft failure. | core |
| PGQUERY-API-004 | Set every out-parameter to its default at function entry, before any early return; let callers pass NULL for an optional out-parameter, say so in the function comment, write it only under `if (ptr)`, and where useful let NULL switch off the work that produces it. | core |
| PGQUERY-API-005 | Implement each operation once as a full-parameter workhorse (`XExtended`, `XInternal`, `X_internal`) and expose the common cases as thin named wrappers that fix arguments or reshape the result. | core |
| PGQUERY-API-006 | Start a tree pass from a setup function that fills a stack-allocated context struct and hands its address to the walker; walkers return `false` for NULL and to continue, `true` only to abort the whole walk with a positive answer, and a utility that recurses into subqueries accepts either a Query or a bare expression through `query_or_expression_tree_walker/mutator`. | core |
| PGQUERY-API-007 | Make tree edits with mutators that return a modified copy; when an edit is done in place through a walker instead, say so in the function's comment and make the caller supply a tree it may scribble on. | local |
| PGQUERY-API-008 | When failing a check is a normal outcome and the message depends on the caller, return a reason (an untranslated `gettext_noop` string, or an output flag) instead of raising, and let the caller word and raise the error. | local |
| PGQUERY-API-009 | Pass the caller's requirements down a recursive builder as a bitmask of named capability flags; each level strips what its children need not honour, adds what it needs from them, and states (by `Assert` in the executor) what it cannot do. | core |
| PGQUERY-API-010 | Give every node's per-tuple routine the signature `TupleTableSlot *(PlanState *pstate)`, cast to the concrete state with `castNode()` on its first line, and signal end of stream by returning NULL or an empty slot, which callers test only with `TupIsNull()`. | local |
| PGQUERY-API-011 | Make each extensible implementation a struct of function pointers that callers reach only through the pointers; leave optional operations NULL and test them before every call. | core |
| PGQUERY-API-012 | Support an "initialise only" mode (`EXEC_FLAG_EXPLAIN_ONLY`) in which startup performs every validity and permission check but has no side effects. | core |
| PGQUERY-API-013 | Have every expression-compile routine take the caller's result location (`Datum *resv, bool *resnull`), and compile sub-expressions straight into the slots their consumer reads, such as `fcinfo->args[i]`. | local |
| PGQUERY-API-014 | Represent an empty compiled qual as a NULL `ExprState` that means "always true" at both ends: builders return NULL for an empty input, evaluators accept NULL and return true, each end citing the other, and hot callers test the pointer to skip the call. | core |
| PGQUERY-API-015 | Give every out-of-line expression step function the signature `void (ExprState *state, ExprEvalStep *op[, ExprContext *econtext])`, writing its result through `op->resvalue`/`op->resnull`, and never let it dispatch steps or evaluate sub-expressions. | local |
| PGQUERY-API-016 | Fill an expression step in a zero-initialised stack scratch (`ExprEvalStep scratch = {0}`) and push a copy of it; helpers that prepare a step leave the push to the caller and say so. | local |
| PGQUERY-API-017 | Check EXECUTE permission and call `InvokeFunctionExecuteHook` at executor initialisation, for every function the compiled expression or node will call. | local |
| PGQUERY-API-018 | Write `ExecInit<Node>` in one fixed order: `makeNode` the state, set `ps.plan`, `ps.state` and `ps.ExecProcNode`, create the expression context if needed, initialise children with `ExecInitNode`, then the result slot and projection, then quals and other expressions, then node-specific state. | local |
| PGQUERY-API-019 | Signal a parameter change by adding the parameter to the child's `chgParam` set before rescanning it, and in `ExecReScan<Node>` reset the node's own state to exactly what init left and rescan a child only when its `chgParam` is NULL. | local |
| PGQUERY-API-020 | When a node never projects or never evaluates expressions, say so in its init routine: set `ps_ProjInfo = NULL` with a comment, skip `ExecAssignExprContext` with a comment saying why, and copy the child's slot ops when it returns the child's slots unchanged. | local |
| PGQUERY-API-021 | Have every Path constructor fill each field of the common Path header and cost the node in the same call, and keep Plan-node builders (`make_<kind>`) free of costing: they take bare parts and the caller copies costs from the Path. | local |
| PGQUERY-API-022 | Pass a caller's private data to callbacks and hooks as an opaque `void *` (an argument, or a field kept beside the callback pointer) whose real type is a struct the caller declares. | core |
| PGQUERY-API-023 | When a context or location argument is used only to place an error cursor, say so in the function comment and accept NULL and -1 for "not available". | local |

**ERR: Error handling**

| ID | Rule | Strength |
|---|---|---|
| PGQUERY-ERR-001 | Report can't-happen internal failures with a bare `elog(ERROR, ...)` and a terse untranslated message, and every failure a user can reach with `ereport(ERROR, errcode(...), errmsg(...))`, adding a cursor position with `parser_errposition` wherever source text exists. | core |
| PGQUERY-ERR-002 | End every switch (or if-chain) over a node tag or another module's enum with `elog(ERROR, "unrecognized <thing>: %d", (int) value)`, and after a non-returning error on a path that still needs a value, assign or return a dummy marked `/* keep compiler quiet */`. | core |
| PGQUERY-ERR-003 | Write user messages as fixed translatable templates: lower-case `errmsg` without a final period, full-sentence capitalised `errdetail` and `errhint` ending in a period, names quoted as `\"%s\"`, and whole alternative strings (or a `/* translator: */`-commented keyword) rather than words spliced into one format. | core |
| PGQUERY-ERR-004 | Around a call into code that cannot be given the parse context, set up a stack-allocated parser (or scanner) error-position callback, and cancel it right after the call. | local |
| PGQUERY-ERR-005 | When a user-supplied name cannot be resolved, work out why and say it in `errdetail` or `errhint`: no object of that name, present but outside the search path, wrong argument types, a near-miss spelling, or a forward reference. | local |
| PGQUERY-ERR-006 | Reject valid but unsupported combinations with `ERRCODE_FEATURE_NOT_SUPPORTED`, naming the feature, and add an `errhint` with the alternative where one exists. | core |
| PGQUERY-ERR-007 | Attach the affected object to constraint-violation errors with `errtable`, `errtablecol` or `errtableconstraint`, and add the offending values as a conditional `errdetail` built by a value-description helper. | local |
| PGQUERY-ERR-008 | Write no cleanup code for the error path: leave memory to context deletion and other resources to transaction abort, and have cleanup entry points that run callbacks take an `isCommit` flag so the abort path releases memory without calling them. | core |
| PGQUERY-ERR-009 | When an expression is compiled for soft evaluation (an `ErrorSaveContext` is present), compile the soft variant: a `_SAFE` opcode or a step carrying the escontext, reporting through `errsave`, with a jump past later checks once `error_occurred` is set. | local |
| PGQUERY-ERR-010 | Before pointing process-wide "current" variables at a portal, save each in a `save<Name>` local; under `PG_TRY`, on error mark the portal failed, restore every saved variable and re-throw, restore the same set on the normal path, and clear an owner's pointer to a resource before tearing the resource down. | local |

**MEM: Memory and ownership**

| ID | Rule | Strength |
|---|---|---|
| PGQUERY-MEM-001 | Allocate everything that lives for an operation in the memory context that owns it (`palloc`, never `malloc`), free it all by deleting or resetting that context, and write no destroy functions: end routines release only non-memory resources. | core |
| PGQUERY-MEM-002 | Run per-row work in a short-lived per-tuple context and reset it at the start of each row cycle and again when a candidate row is rejected, never by freeing results individually. | core |
| PGQUERY-MEM-003 | Pair each `oldcxt = MemoryContextSwitchTo(x)` with `MemoryContextSwitchTo(oldcxt)` on every exit of the same function, and build data that must outlive the current context explicitly in the named longer-lived context. | core |
| PGQUERY-MEM-004 | Copy a node tree or Bitmapset that may be shared (relcache, plan cache, another candidate, the caller's input) before changing it, and say so in the header comment of any function that does change its input in place. | core |
| PGQUERY-MEM-005 | Make tuple and descriptor ownership explicit: store calls take `shouldFree`, fetch calls report it through `*shouldFree`, and anything that must survive the producer's next call or a cache invalidation is copied into storage the consumer owns. | core |
| PGQUERY-MEM-006 | Give each structure that grows with the input, or whose memory use must be measured, its own memory context (or context tree), allocate its contents there, and free it by resetting or deleting that context. | core |
| PGQUERY-MEM-007 | Grow a contiguous array by doubling, and hold no pointer into it while it is being built; keep anything its elements point at in separately allocated storage and patch elements by index. | local |
| PGQUERY-MEM-008 | Free a rejected candidate's top node at once, never its substructure, and exempt node types that other live candidates may point to. | local |
| PGQUERY-MEM-009 | Strip planner-only data before handing structures on to the executor or the plan cache. | local |

**TYP: Types and data layout**

| ID | Rule | Strength |
|---|---|---|
| PGQUERY-TYP-001 | Start every node struct with its `NodeTag`, build a subtype by embedding the parent struct as its first member, and annotate node structs with `pg_node_attr(...)` where their generated support needs guidance. | core |
| PGQUERY-TYP-002 | Downcast a tagged node only where its tag is established: after an `IsA`/`nodeTag` test, or through `castNode`, `lfirst_node` or `linitial_node`, which assert the tag. | local |
| PGQUERY-TYP-003 | Record a node's source location as one `int` byte offset of the construct's first token, with -1 meaning unknown, and give a node synthesised by code -1 or a location copied from an input node. | core |
| PGQUERY-TYP-004 | Keep externally visible numbering (range-table index, attribute number) 1-based with 0 meaning "none", and convert only where an array is indexed. | core |
| PGQUERY-TYP-005 | Define bit flags as named constants, one per line, documented by a trailing comment or a block comment over the set, with named masks for frequent combinations and predicate macros where callers test them. | core |
| PGQUERY-TYP-006 | Give a lazily computed field whose valid result may be NULL an explicit "computed" flag, and give lazily filled run-time caches a sentinel initial value plus a revalidation by identifier on every use. | local |
| PGQUERY-TYP-007 | Represent an interpreter instruction as one fixed-size struct holding the opcode, result pointers and a union of per-opcode operands, cap its size with a static assertion, and move operands that do not fit out of line behind a pointer. | local |
| PGQUERY-TYP-008 | Carry every SQL value as a `Datum` paired with a separate `bool` null flag (in parallel arrays or `NullableDatum`), never with an in-band sentinel. | core |
| PGQUERY-TYP-009 | Name a non-node struct that is handled by reference `XxxData`, give its pointer the typedef `Xxx`, and pass the pointer type around. | core |
| PGQUERY-TYP-010 | Reuse one node struct with a discriminator field for variants that carry no extra data, and represent special states with existing node types rather than new ones. | local |
| PGQUERY-TYP-011 | Use the named scalar typedefs (`Cost`, `Cardinality`, `Selectivity`, `Index`, `Relids`) for planner quantities rather than bare `double`, `unsigned` or `Bitmapset *`. | local |
| PGQUERY-TYP-012 | Carry "where in the query are we" as one enum in the parse context (`ParseExprKind`), set by the caller of transformExpr, and derive per-clause restrictions and messages from it. | local |

**MAC: Macros and preprocessor**

| ID | Rule | Strength |
|---|---|---|
| PGQUERY-MAC-001 | Keep function-like macros in headers to a single expression or a `do { } while (0)` statement wrapper, and write any helper that needs locals, branches with statements, or asserts as a `static inline` function. | core |
| PGQUERY-MAC-002 | Keep a table that several modules need as an X-macro list file with no include guard, where each includer defines the row macro to extract its own column and `#undef`s it after. | local |
| PGQUERY-MAC-003 | Declare a tree-walker callback with its own context struct type and pass it to the generic walker without a cast; the generic walker is exposed through a macro that does the cast, the real function named `<name>_impl`. | core |
| PGQUERY-MAC-004 | Define a helper macro for a repeated step inside the one function that uses it, right where it is needed. | local |
| PGQUERY-MAC-005 | Hide the interpreter's dispatch mechanism behind a small macro set (`EEO_SWITCH`, `EEO_CASE`, `EEO_DISPATCH`, `EEO_OPCODE`, `EEO_NEXT`, `EEO_JUMP`) defined once per mechanism, so each opcode body is written once. | local |
| PGQUERY-MAC-006 | Instantiate a type-specialised container by defining the `SH_*` parameters and including `lib/simplehash.h`, with a DECLARE instantiation where the types must be visible and a DEFINE instantiation where the code is generated. | local |
| PGQUERY-MAC-007 | Define a node's state-machine states and tuning constants as file-local upper-case `#define`s under a comment, with the states prefixed by the node's name and every macro argument parenthesised. | local |

**PRT: Portability and configuration**

| ID | Rule | Strength |
|---|---|---|
| PGQUERY-PRT-001 | Mark every variable exported from a header `PGDLLIMPORT`, express compiler attributes and hints only through the project's wrappers (`pg_noreturn`, `pg_always_inline`, `pg_fallthrough`, `pg_assume`, `PG_USED_FOR_ASSERTS_ONLY`), and fence backend-only inline code in headers that frontend programs include with `#ifndef FRONTEND`. | core |
| PGQUERY-PRT-002 | Use a compiler extension (computed goto) only behind a configure symbol, mapped to a file-local symbol that can be switched off for testing, with a standard-C fallback that keeps the compiler's missing-case warnings. | local |

**INV: Invariants and assertions**

| ID | Rule | Strength |
|---|---|---|
| PGQUERY-INV-001 | Open functions with `Assert`s of the state and arguments they depend on (including node kinds they do not handle and a repeated call), close phases with `Assert`s on the state they leave, and in hot paths assert what setup or compile time guaranteed instead of testing it. | core |
| PGQUERY-INV-002 | Keep in release builds, as `elog(ERROR)` or `ereport`, any check whose failure would silently corrupt data or give wrong answers, and recheck at run time the semantic promises of earlier stages (types the plan was built for, limits, input order, legality) instead of trusting them; leave plan-shape assumptions to `Assert`. | core |
| PGQUERY-INV-003 | Compile verification that exists only for debugging under `USE_ASSERT_CHECKING`, preferably inside a checking function whose body vanishes so call sites stay unconditional, and mark variables used only in Asserts `PG_USED_FOR_ASSERTS_ONLY`. | core |
| PGQUERY-INV-004 | Switch over a small closed enum owned by the same subsystem by listing every value with no `default:`, so the compiler warns when a value is added, saying so in a comment and following the switch with `pg_unreachable()` or a fallback where control can reach the end. | local |
| PGQUERY-INV-005 | Make the build enforce the grammar's shape: bison `%expect 0` for zero conflicts, and a flex scanner that must never back up, checked automatically. | local |
| PGQUERY-INV-006 | Keep a query's summary flags (`hasSubLinks`, `hasRowSecurity`, `hasRecursive`, `hasModifyingCTE`, `hasTargetSRFs`) in step with its contents whenever code adds to it or merges another query into it. | local |
| PGQUERY-INV-007 | Where a decision gates a safety property, make the default the safe answer (deny, take a snapshot, treat as read/write, not parallel-safe) and enumerate only the cases that may skip it. | core |
| PGQUERY-INV-008 | Keep a table that mirrors an enum in sync by a comment at both ends, a terminating sentinel member, and a static assertion on the table length. | local |
| PGQUERY-INV-009 | Validate schema assumptions once per compiled expression, on its first evaluation, through a checking entry point that runs the checks and then replaces itself with the real evaluator. | local |
| PGQUERY-INV-010 | Mark a compiled expression with the evaluator it was built for (`EEO_FLAG_IS_QUAL`), and have each evaluator assert that the mark is set or absent as it requires. | local |

**CTL: Function shape and control flow**

| ID | Rule | Strength |
|---|---|---|
| PGQUERY-CTL-001 | Dispatch on a node's type with one `switch (nodeTag(x))` per operation, one case per type that casts to the concrete type in the call, cases grouped under category comments, types needing no action listed explicitly, and a `default` that raises "unrecognized node type". | core |
| PGQUERY-CTL-002 | When nested work needs a different value in a shared context field, save the field in a local (`sv_*`, `save_*`), set it, do the work, and restore it before returning; fields only one module writes are labelled as that module's workspace and initialised at its entry. | core |
| PGQUERY-CTL-003 | Shape a tree walker as: return early on NULL, handle the node types it cares about (each block either returning or commenting that it falls through to the children), and hand all other recursion to the shared `*_tree_walker` or `*_tree_mutator`; recursion into a subquery adjusts the context, calls `query_tree_walker`, and restores it. | core |
| PGQUERY-CTL-004 | Call `CHECK_FOR_INTERRUPTS()` in every loop or recursion that can run long, at a point where no inconsistent state is held, either directly or through a choke point every long path passes, and mark inner loops `/* allow this loop to be cancellable */`. | core |
| PGQUERY-CTL-005 | Detect unbounded recursion through user-defined objects with an explicit list of active items: check membership before pushing, push, recurse, pop with `list_delete_last`, and report "infinite recursion detected in ... for relation \"%s\"". | local |
| PGQUERY-CTL-006 | Use `goto` only to jump back to a restart label at the top of a computation or forward to a shared continuation, error or cleanup label near the end. | core |
| PGQUERY-CTL-007 | Mark every deliberate fall-through between switch cases with `pg_fallthrough;`, which the build enforces, adding a comment where what the earlier case contributes is not obvious. | core |
| PGQUERY-CTL-008 | Write a node that must suspend and resume across calls as an explicit state machine: keep the state in the state node, dispatch on it with `for (;;) { switch (node->xx_JoinState) ... }`, and set the next state before returning a tuple or continuing. | local |
| PGQUERY-CTL-009 | Defer expensive or parameter-dependent one-time setup to the first call, guarded by a NULL pointer, a done flag, an initial state, or a first-call function pointer that replaces itself, rather than doing it at initialisation. | core |
| PGQUERY-CTL-010 | Emit a forward jump with a placeholder target of -1, record the step's index in an `adjust_jumps` list, and patch the targets once the skipped code is emitted, asserting the placeholder (and opcode) before patching. | local |

**STA: State and reentrancy**

| ID | Rule | Strength |
|---|---|---|
| PGQUERY-STA-001 | Keep pipeline state in explicit context objects, one per invocation and one per query level linked to the enclosing level, passed as arguments; limit file-scope mutable variables to settings, hook pointers and a few named per-backend caches and registries. | core |
| PGQUERY-STA-002 | Treat plan and expression trees as read-only during execution, and keep every value that changes while running, and every value derived from plan fields at init, in a parallel tree of state nodes sharing one per-query EState. | core |
| PGQUERY-STA-003 | Build the scanner and parser reentrant, with all their state in an extra struct passed through the calls, and copy configuration into that struct at initialisation so callers can override it. | local |
| PGQUERY-STA-004 | Decide each relation's lock mode once during parse analysis and record it in the range table entry; later stages re-acquire that mode or open with `NoLock` trusting it, and every stage closes relations with `NoLock` so the locks last to end of transaction. | core |

**LIM: Limits and input validation**

| ID | Rule | Strength |
|---|---|---|
| PGQUERY-LIM-001 | Call `check_stack_depth()` at the top of every function whose recursion depth follows the input's nesting, and say in a comment when a recursive function deliberately omits it. | core |
| PGQUERY-LIM-002 | Check hard limits on user and client input where it enters, against named constants, and reject a violation with a specific SQLSTATE (and the limit in the message) before the value is used. | core |
| PGQUERY-LIM-003 | Treat trees loaded from the catalogs, and indexes that come from outside a compiled program, as possibly stale: refresh volatile facts when the object is opened, and range-check each stored index before using it, raising an error on impossible values. | core |
| PGQUERY-LIM-004 | Put row values into error details only after row-security and permission checks, truncate each value to a fixed length, and omit the detail when nothing may be shown. | local |
| PGQUERY-LIM-005 | Sanitise estimates before they size memory (NaN and non-positive values to 1, clamped to the target type and the memory budget), and guard size arithmetic on data-derived or estimated values against overflow. | core |
| PGQUERY-LIM-006 | Bound exponential searches with configurable thresholds, and fall back to a cheaper strategy above them. | local |

**PRF: Performance idioms**

| ID | Rule | Strength |
|---|---|---|
| PGQUERY-PRF-001 | Do set-up work once at initialisation, and specialise the per-row path for the node's or expression's configuration so it carries no tests for features it does not use. | core |
| PGQUERY-PRF-002 | Avoid materialising or copying rows: pass slots between nodes, decode columns lazily only up to the highest one needed, and skip projection when the target list matches the input. | core |
| PGQUERY-PRF-003 | Put cheap tests before expensive work: test summary flags before whole-tree searches, and give hot transforms a fast path that returns or works in place when nothing would change. | core |
| PGQUERY-PRF-004 | Spend optimisation only on hot paths: keep cold or complex cases simple or out of line, and say in a comment why. | core |
| PGQUERY-PRF-005 | Mark rare branches in hot code (cache misses, first-time initialisation, type mismatches, disabled paths) with `unlikely()`, and the expected outcome of a lopsided test with `likely()`. | core |
| PGQUERY-PRF-006 | In the interpreter's function-call opcodes, store a call's result in a local before writing it through a pointer (`d = fn(fcinfo); *op->resvalue = d;`). | local |
| PGQUERY-PRF-007 | Keep hash bucket and batch counts powers of two, assert it, and grow them only by doubling, so bucket and batch numbers are computed by masking and shifting. | local |
| PGQUERY-PRF-008 | Prune dominated alternatives as they are generated, and keep candidate lists sorted so most rejections need only a few comparisons. | local |
| PGQUERY-PRF-009 | Keep shared descriptors canonical, built once by one constructor, so that equality checks are pointer comparisons. | local |
| PGQUERY-PRF-010 | Make objects that need no per-use state static const singletons, instead of allocating and freeing one per use. | local |
| PGQUERY-PRF-011 | Store only cheap byte offsets for source positions on the normal path, and convert them to character positions only when an error is reported. | core |
| PGQUERY-PRF-012 | Cache expensive name resolution in a backend-local hash keyed by everything the answer depends on, zero-fill the key, and flush the cache from invalidation callbacks. | local |

**DOC: Comments and documentation**

| ID | Rule | Strength |
|---|---|---|
| PGQUERY-DOC-001 | Open every source file with the standard banner: a dashed comment box giving the file name, a one-line purpose, the copyright lines and the file's path, with design notes or an `INTERFACE ROUTINES` list where useful. | core |
| PGQUERY-DOC-002 | Head each non-trivial function with a comment that names it and states its parameters, what may be NULL, the return value, ownership and memory context of results, side effects, and what the caller must do. | core |
| PGQUERY-DOC-003 | Where code must change together with code elsewhere, say so in a comment at the copy that can drift, naming the other (and at both copies where either can drift). | core |
| PGQUERY-DOC-004 | Record why in comments: rejected alternatives and failed earlier designs, why a step comes where it does, why sharing a location is safe, and what tempting change would be wrong. | core |
| PGQUERY-DOC-005 | Mark known compromises with `XXX` (or `hack`, `kluge`), saying what the current behaviour is and what a cleaner design would be. | core |
| PGQUERY-DOC-006 | Keep the design of a subsystem that spans many files in a README in its source directory, and refer to it from the code that depends on it. | core |
| PGQUERY-DOC-007 | Document each struct field where it is declared, with a tab-aligned trailing comment for a short note and a comment above the field for a longer one. | core |
| PGQUERY-DOC-008 | When building a node or state struct, leave each field a later step fills at its zero or empty value, with a comment naming the step that fills it. | core |
| PGQUERY-DOC-009 | Divide long planner source files into sections with full-width asterisk banner comments, some of which state a convention for the whole section. | local |

**TST: Testing and debug support**

| ID | Rule | Strength |
|---|---|---|
| PGQUERY-TST-001 | Test query behaviour with golden files: a per-feature SQL script under `sql/` and its full echoed output under `expected/`, compared by diff, with alternate `_N.out` files only for legitimate environment variants. | local |
| PGQUERY-TST-002 | Check a plan with `EXPLAIN (COSTS OFF)`, or through a filter that replaces numbers, so the expected file holds only plan shape, and run the same query next to it so the test also shows the rows it returns. | local |
| PGQUERY-TST-003 | Force the plan shape under test by switching planner options inside the test, and undo every switch: `RESET` it, set it back, or use `BEGIN; SET LOCAL ...; ROLLBACK;`. | local |
| PGQUERY-TST-004 | Make output deterministic: tests pin environment-dependent settings, and code that chooses or orders among alternatives compares costs with a fuzz factor, sorts stably and settles ties by a fixed rule. | core |
| PGQUERY-TST-005 | Drop the roles and other installation-wide objects a test script creates before it ends, comment any object left on purpose with its consumer, and start with `DROP ... IF EXISTS` where a failed earlier run could have left them. | local |
| PGQUERY-TST-006 | Test an extension hook with a minimal module under `src/test/modules/` that installs it in `_PG_init`, saves and chains to any previous hook, stays inert until a GUC turns it on, and makes its firing visible in the expected output. | local |
| PGQUERY-TST-007 | When a component's correctness is hard to see end-to-end, expose it directly to SQL from a test module and cross-check each answer it gives against brute-force evaluation over every input. | local |
| PGQUERY-TST-008 | Test races between pipeline stages with a hook-controlled pause (take and release an advisory lock after planning) driven from an isolation-tester spec, never with sleeps. | local |
| PGQUERY-TST-009 | Install run-time instrumentation (EXPLAIN ANALYZE counts, timings, memory, per-worker statistics, executor stats and trace probes) only when it is requested, through the framework rather than each operator, so uninstrumented queries pay nothing. | core |
| PGQUERY-TST-010 | Put named injection points at rare or concurrency-sensitive branches so tests can pause there or force the branch, using `INJECTION_POINT` macros that compile to nothing without `USE_INJECTION_POINTS` and wrapping any extra test-only logic in that `#ifdef`. | local |
| PGQUERY-TST-011 | Keep developer trace output and walker self-tests behind a named compile-time symbol, so they compile to nothing in normal builds, and put every piece of such code, its includes and prototypes too, inside the same `#ifdef`. | core |
| PGQUERY-TST-012 | Provide settings that force rarely used machinery into ordinary query runs, with a regress variant that keeps expected output unchanged. | local |
| PGQUERY-TST-013 | Keep in the final plan the information only EXPLAIN and debugging use: realistic targetlists on nodes that do not project, estimated costs, and records of nodes removed during fix-up. | local |
| PGQUERY-TST-014 | When an optimisation rewrites runtime data into an opaque form, provide one exported accessor that maps it back to its readable form, and make checkers and other evaluators use it instead of the raw field. | local |

## MOD: Module structure

### PGQUERY-MOD-001: Give each `.c` file a header that declares only its extern functions and the types their signatures need (or, where many small files share one header, a section per defining file), and declare the file's static functions in one prototype block after the includes.

- **Rationale:** the header is the module's whole interface, so helpers cannot leak and a reader sees the public surface in one place. The prototype block at the top lists the file's private surface and lets definitions follow in reading order (entry points first, helpers after) without forward references scattered through the file. Where a directory has many small files, one header with a section comment per defining file keeps that link visible.
- **Evidence:**
  - `src/include/parser/parse_oper.h:3-4`: header named after its file ("parse_oper.h / handle operator things for parser"); `src/include/parser/parse_relation.h:4` "prototypes for parse_relation.c."
  - `src/backend/parser/parse_oper.c:69`, `src/backend/parser/parse_target.c:33`, `src/backend/parser/parse_clause.c:51`, `src/backend/parser/parse_expr.c:48`: static prototype block straight after the includes (parse_expr.c's is about 60 `transform*` prototypes).
  - `src/include/rewrite/rewriteManip.h:44` onward: externs only, matching the public functions of rewriteManip.c.
  - `src/backend/rewrite/rewriteManip.c:59-72`, `src/backend/rewrite/rewriteDefine.c:40-43`, `src/backend/rewrite/rowsecurity.c:51`, `src/backend/rewrite/rewriteHandler.c:67`: static prototype blocks.
  - `src/backend/executor/execMain.c:78-79`: "decls for local routines only used within this module" then the static prototypes; `src/include/executor/nodeHashjoin.h:4` "prototypes for nodeHashjoin.c".
  - `src/include/executor/executor.h:102`, `:114`, `:122`, `:234`: one header for the executor framework, sectioned "prototypes from functions in execAmi.c", "... execCurrent.c", "... execGrouping.c", "... execMain.c".
  - `src/include/optimizer/planmain.h:4` "prototypes for various files in optimizer/plan", with sections at `:29` (plan/planmain.c), `:40` (plan/createplan.c), `:66` (plan/initsplan.c), `:117` (plan/setrefs.c); `src/include/optimizer/paths.h:4` with sections at `:21` (allpaths.c), `:79` (indxpath.c), `:100` (joinpath.c); `src/include/optimizer/pathnode.h:4`, `:51`, `:341`.
  - `src/backend/optimizer/plan/planner.c:155-156` "/* Local functions */" then the block; `src/backend/optimizer/plan/setrefs.c:133`, `src/backend/optimizer/path/allpaths.c:95`, `src/backend/optimizer/plan/createplan.c:75`: static prototype blocks before the first definition.
  - `src/backend/optimizer/plan/setrefs.c:3662` and `:3696`: an exported helper says why it is exported ("This is exported so that SS_finalize_plan can use it ...", "... so that the function-inlining code can record ...").
  - `src/include/tcop/pquery.h:4` "prototypes for pquery.c."; `src/include/tcop/utility.h:4`; `src/include/commands/explain.h:4`; `src/include/commands/portalcmds.h:4`.
  - `src/backend/tcop/pquery.c:39`, `src/backend/tcop/utility.c:73` ("local function declarations"), `src/backend/commands/explain.c:67` (over a hundred static prototypes), `src/backend/commands/prepare.c:51`, `src/test/modules/test_oat_hooks/test_oat_hooks.c:51`: static prototype blocks.
  - Areas reached: A, B, C, E, F, G.
- **Check:** for each `.c` file, every non-static function is declared in the header named after it, or under a section comment naming the file in a shared directory header; the header declares nothing from other files outside such sections. Static functions are prototyped in one block near the top, after the includes and file-scope variables. Violations: an extern function with no header declaration, a declaration filed under the wrong file's section, helper prototypes scattered mid-file, or definitions reordered to avoid prototyping.
- **Applies when:** C code organised as one implementation file per concern, with more than a handful of private helpers per file.
- **Don't apply when:** single-file programs, header-only libraries, or languages with module-level visibility and no declaration-before-use.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGQUERY-MOD-002: Split a subsystem into one file per syntactic area, pipeline phase or node type, say in each file's header which job it does, and keep all per-node-type dispatch switches for one family of operations in one file.

- **Rationale:** the pipeline is large; one file per concern makes the place for a change obvious, and each file works on one data structure (raw parse nodes, Paths, Plans, one executor node). Concentrating the dispatch switches means that adding a node type touches a short, known list of places, so no operation is forgotten.
- **Evidence:**
  - `src/backend/parser/README:10-25`: table mapping each parser file to its job ("parse_clause.c handle clauses like WHERE, ORDER BY, GROUP BY, ...", "parse_expr.c handle expressions ...").
  - `src/backend/executor/execProcnode.c:20-22`: "This used to be three files. It is now all combined into one file so that it is easier to keep the dispatch routines in sync when new nodes are added."
  - `src/backend/executor/execProcnode.c:161`, `:564`: the ExecInitNode and ExecEndNode switches, in the same case order.
  - `src/backend/executor/execAmi.c:139`, `:337`, `:386`: the ExecReScan, ExecMarkPos and ExecRestrPos switches in one file; `:418-423` ExecSupportsMarkRestore is a planner function kept here "to be adjacent to the routines above, which also must know which plan types support mark/restore".
  - `src/include/executor/nodeSort.h:20-24` exports only ExecInitSort, ExecEndSort, mark/restore and ExecReScanSort; the per-row `ExecSort` is `static` at `src/backend/executor/nodeSort.c:49-50` and installed by pointer at `:235`. Same for `src/backend/executor/nodeNestloop.c:60-61`/`:279`, `src/backend/executor/nodeLimit.c:39-40`/`:461`, `src/backend/executor/nodeAgg.c:2259-2260`/`:3329`, `src/backend/executor/nodeHashjoin.c:817-818`/`:874`. Search: all 14 plan-node files in scope (nodeSubplan.c is not a plan node) define their `Exec<Node>(PlanState *pstate)` routines `static` and assign `ps.ExecProcNode` in init.
  - `src/backend/optimizer/README:6-12`: plan/ makes the output plan, path/ the join paths, prep/ preprocessing, util/ utilities, geqo/ is separate; `:556` onward assigns each step of the call outline to its file.
  - `src/backend/optimizer/plan/planmain.c:6-10`: "What's in a name, anyway? The top-level entry point of the planner/optimizer is over in planner.c, not here ..."; `src/backend/optimizer/plan/createplan.c:4-6` "Planning is complete, we just need to convert the selected Path into a Plan."; `src/backend/optimizer/plan/setrefs.c:4-5` "Post-processing of a completed plan tree".
  - Areas reached: A, C, E, F.
- **Check:** each file's header names the construct, phase or node it handles, and its functions work on that phase's structures; a directory with many files has an index of them. For each operation over a closed family of node types, one switch per operation, all in one or two files with matching case order. Each executor node file exports only its lifecycle entry points and keeps its per-row routine static, reached through the pointer set at init. Violations: a file mixing phases, a header that only says "utilities", a dispatcher for one operation living apart from its siblings without a comment saying why, or a per-row routine called by name from other files.
- **Applies when:** a compiler-like pipeline with several intermediate representations, or a closed family of variants extended by editing core code where several operations must each cover every variant.
- **Don't apply when:** the transformation is a single pass, or variants are added by plugins at run time (use a method table instead).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-MOD-003: Include `postgres.h` first in every backend `.c` file, then system headers, then the project headers sorted by path.

- **Rationale:** `postgres.h` sets up configuration and the basic types every other header relies on, so it must come first. A fixed sorted order makes duplicate or missing includes easy to see and keeps merges free of conflicts.
- **Evidence:**
  - `src/include/postgres.h:6`: "This should be the first file included by PostgreSQL backend modules."
  - `src/backend/parser/parse_oper.c:16-32`: postgres.h, then access/ ... utils/ in order.
  - `src/backend/rewrite/rewriteManip.c:14-26`: postgres.h, blank line, access/attmap.h ... utils/lsyscache.h.
  - `src/backend/executor/execExpr.c:31-53`, `src/backend/executor/execMain.c:38-58`: same pattern.
  - `src/backend/executor/nodeSort.c:16-22`: same pattern.
  - `src/backend/optimizer/plan/planmain.c:21-30`: same pattern.
  - `src/backend/tcop/pquery.c:16-29`: postgres.h, then `<unistd.h>`, then project headers sorted.
  - `src/backend/parser/scan.l:33-45`: postgres.h, then `<ctype.h>`, `<unistd.h>`, then project headers.
  - Search: all 59 in-scope `.c`/`.l` files include `"postgres.h"` first. A sortedness check of the project-header block finds 3 near-misses (`src/backend/parser/scan.l:43-44` port/ before mb/; `src/backend/executor/execMain.c:49-50` and `src/backend/executor/execScan.c:21-22` executor.h before execPartition.h/execScan.h); the other 56 are in path order.
  - Areas reached: A, B, C, D, E, F, G.
- **Check:** the first `#include` of each backend `.c` file is `"postgres.h"`; system headers in angle brackets follow, then project headers in path order. Violations: any header before postgres.h, or an unsorted project-header block.
- **Applies when:** the project has a mandatory configuration or prelude header.
- **Don't apply when:** headers have order-dependent side effects that sorting would break.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-MOD-004: Keep headers light and boundaries opaque: forward-declare a struct used only by pointer with a comment naming the include it avoids, give outside callers one API header that treats internal structs as opaque typedefs, and keep private helper structs and low-level formats in the implementing file or a narrow header.

- **Rationale:** changing a big header should not rebuild everything that only passes its struct by pointer, and outside code (the executor, commands, extensions) should not grow dependencies on a subsystem's internals. Hiding a node's working structs and the expression instruction format lets them change freely.
- **Evidence:**
  - `src/include/rewrite/rewriteManip.h:20`: `typedef struct AttrMap AttrMap; /* avoid including attmap.h here */`.
  - `src/include/tcop/pquery.h:20`: `typedef struct PlannedStmt PlannedStmt; /* avoid including plannodes.h here */`; `src/include/commands/explain.h:20` `typedef struct ExplainState ExplainState; /* defined in explain_state.h */`.
  - `src/include/executor/executor.h:104`: `typedef struct Path Path; /* avoid including pathnodes.h here */`.
  - `src/include/optimizer/optimizer.h:6-13`: "everything that the core planner exposes for use by non-planner modules ... code outside the core planner should not need to include any optimizer/ header except this one"; `:28-35` PlannerInfo is typedef'd here without pathnodes.h "because non-planner code should generally treat PlannerInfo as an opaque typedef"; `src/include/optimizer/planner.h:6-9` the primary entry points are in optimizer.h, the declarations here "are meant for use by other planner modules".
  - `src/include/nodes/execnodes.h:2169-2170`: `/* private in nodeMergejoin.c: */ typedef struct MergeJoinClauseData *MergeJoinClause;` with the body at `src/backend/executor/nodeMergejoin.c:122`; `src/include/nodes/execnodes.h:1509-1510` forward-declares ParallelAppendState, defined at `src/backend/executor/nodeAppend.c:71-72`.
  - `src/backend/executor/nodeIndexscan.c:52-58` (`ReorderTuple`) and `src/backend/executor/nodeAgg.c:333-359` (`HashAggSpill`, `HashAggBatch`): working structs kept file-local.
  - `src/include/executor/execExpr.h:4`: "Low level infrastructure related to expression evaluation"; callers see only `ExecEvalExpr` at `src/include/executor/executor.h:401`, a one-line inline through `state->evalfunc`; `src/backend/executor/execGrouping.c:22` builds and runs ExprStates including only `executor/executor.h`. Search: in `src/backend`, `executor/execExpr.h` is included only by execExpr.c, execExprInterp.c, nodeAgg.c, the two LLVM JIT files and two utils/adt subscripting files.
  - Areas reached: B, C, D, E, F, G.
- **Check:** in headers, a struct used only through pointers is forward-declared with a comment naming where it is defined or which include is avoided. Outside a subsystem's directory, only its external header is included. Struct bodies that only one `.c` file dereferences live in that file. Violations: a header including a large header only to name a pointer type, executor or command code including an internal planner header for something the external header could expose, or a full struct definition in a widely included header when one module alone touches its fields.
- **Applies when:** C headers with deep include graphs, or a large subsystem with a small set of callers and a large private surface.
- **Don't apply when:** the struct's fields or size are needed in the header (inline functions, embedded members), or several modules legitimately read the fields.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-MOD-005: Keep the knowledge of which node fields hold sub-trees in one generic traversal module, and have every tree pass call its walker or mutator for the node types it does not handle itself.

- **Rationale:** hand-written recursion repeated in many routines was hard to maintain and caused bugs whenever one routine forgot a node type. With one traversal module, a new node type is taught to the walker once and every pass picks it up.
- **Evidence:**
  - `src/backend/nodes/nodeFuncs.c:2012-2021` (the traversal module, outside this set's scope; shape of the shared service): "We used to have near-duplicate code in many different routines ... a pain to maintain, and we frequently had bugs due to some particular routine neglecting to support a particular node type ... we now provide generic tree-walking logic".
  - `src/backend/parser/analyze.c:3756`: `test_raw_expression_coverage` hands every node to `raw_expression_tree_walker`; `src/backend/parser/parse_expr.c:4829` falls back to `expression_tree_walker`.
  - `src/backend/rewrite/rewriteManip.c:133`, `src/backend/rewrite/rewriteDefine.c:633`, `src/backend/rewrite/rewriteHandler.c:328`: walkers fall back to `expression_tree_walker`; `src/backend/rewrite/rewriteManip.c:1336` a mutator falls back to `expression_tree_mutator`.
  - `src/backend/executor/execProcnode.c:779` (`planstate_tree_walker` for shutdown), `src/backend/executor/execIndexing.c:1178`.
  - `src/backend/executor/execExpr.c:3046` (`expr_setup_walker`).
  - `src/backend/executor/nodeAgg.c:1460` (`find_cols_walker`).
  - `src/backend/optimizer/plan/setrefs.c:554`, `:2454`, `:3388`, `:3879`; `src/backend/optimizer/plan/planner.c:1711`; `src/backend/optimizer/plan/createplan.c:5010`.
  - `src/backend/commands/explain.c:1248`: `planstate_tree_walker(planstate, ExplainPreScanNode, rels_used)`.
  - Search: 83 calls to the shared walkers/mutators across the in-scope files (A 5, B 52, C 3, D 1, E 2, F 19, G 1).
  - Areas reached: A, B, C, D, E, F, G.
- **Check:** a function that recurses through a tree handles the node types it cares about and passes everything else to the shared walker or mutator. Violation: a `switch (nodeTag(node))` outside the traversal module that recurses into child fields of many node types by hand. Translators that must handle every node type (raw-to-analysed transformation in parse_expr.c, expression compilation in execExpr.c) are not tree passes in this sense.
- **Applies when:** a large heterogeneous tree or IR that many passes visit.
- **Don't apply when:** the tree has few node types or only one pass.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-MOD-006: Keep the raw lexer and grammar free of catalog access and changeable state, and defer everything that depends on them to parse analysis.

- **Rationale:** the raw parser must work inside an aborted transaction (to find the next COMMIT or ROLLBACK), and a multi-statement string is parsed whole before any `SET` in it runs, so a grammar that looked at the catalogs or at settings would fail or do the wrong thing. The split yields a "raw" tree that analysis turns into a Query at the right time, with locks held.
- **Evidence:**
  - `src/backend/parser/gram.y:25-35`: "nothing in this file should initiate database accesses nor depend on changeable state (such as SET variables)", with the aborted-transaction and multi-statement reasons.
  - `src/backend/parser/parser.c:6-10`: the grammar may not access tables, hence "raw" parsetrees that analyze.c must still process.
  - `src/backend/parser/scan.l:62-68`: the one GUC the scanner reads is called "a DIRECT violation of the warning given at the head of gram.y" and justified because it "cannot change non-error results".
  - `src/backend/parser/analyze.c:6-14`: analysis is where locks are taken and semantic work is done; utility statements are left untransformed for the same reason.
  - Areas reached: A only (the parser is the only area with a raw grammar).
- **Check:** the tokenizer and grammar layer does not open tables, call catalog lookups or read runtime settings. Any exception carries a comment arguing why it cannot change non-error results. Violation: a grammar action that resolves names or types against live state.
- **Applies when:** a language front end parses text that may run later, in a different state, or in a session that cannot touch storage.
- **Don't apply when:** the language is small enough that parsing and evaluation are one pass with no separate execution phase.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGQUERY-MOD-007: Keep expression compilation independent of the evaluation technology, and ready every compiled program through one function that chooses the evaluator.

- **Rationale:** the same step program can be run by a switch interpreter, a computed-goto interpreter or JIT code. Putting the "how to run" choice in one place lets a new evaluator be added without touching the compiler or any caller, and keeping complex steps in shared out-of-line helpers lets every evaluator reuse them.
- **Evidence:**
  - `src/backend/executor/execExpr.c:13-15`: the compilation logic "is independent of the specific execution technology we use (switch statement, computed goto, JIT compilation, etc)".
  - `src/backend/executor/execExpr.c:902-908`: `ExecReadyExpr` tries `jit_compile_expr` and falls back to `ExecReadyInterpretedExpr`; the comment at `:893-899` says to use it "instead of directly calling ExecReadyInterpretedExpr()". Search: `ExecReadyInterpretedExpr` is called only from `execExpr.c:907` in the whole backend.
  - `src/backend/executor/execExprInterp.c:40-46`: complex instructions are out of line because they "are intended to be shared between different expression evaluation approaches ... a JIT compiler would generate calls to them".
  - `src/include/executor/execExpr.h:841`, `:847-850`: the interpreter exports `ExecReadyInterpretedExpr` and the non-fast-path helpers, "externs instead of statics ... because that allows them to be used by other methods of expression evaluation".
  - Areas reached: D only.
- **Check:** find where an intermediate representation is made runnable: there is one "ready" entry point that picks the back end. Violations: a compiler that calls one back end directly, or callers that branch on the back end themselves.
- **Applies when:** a program representation (bytecode, plan, template) may be run by more than one engine, now or later.
- **Don't apply when:** there is one evaluator and no plan for another; the indirection buys nothing.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-MOD-008: Make each test module a self-contained directory holding its C source, a README, a Makefile and a meson.build that list the same tests and options, and its test inputs with expected output.

- **Rationale:** the module builds and runs in-tree or out of tree (PGXS) under either build system, and a reader sees what it tests without reading the code.
- **Evidence:**
  - `src/test/modules/test_rls_hooks/Makefile:9` (`REGRESS = test_rls_hooks`) mirrored in `src/test/modules/test_rls_hooks/meson.build:23-27`.
  - `src/test/modules/test_oat_hooks/Makefile:9-15` (two tests, `NO_INSTALLCHECK`, UTF8, no locale) mirrored in `src/test/modules/test_oat_hooks/meson.build:23-30` (`'regress_args': ['--no-locale', '--encoding=UTF8']`, `'runningcheck': false`).
  - `src/test/modules/delay_execution/Makefile:10-11` (`ISOLATION = partition-addition partition-removal-1`) mirrored in `src/test/modules/delay_execution/meson.build:23-28`.
  - `src/test/modules/test_predtest/Makefile:14-23`: the `USE_PGXS` / in-tree split.
  - Directory listing: test_rls_hooks, test_oat_hooks, test_predtest and test_parser each hold Makefile, README, meson.build, source, and sql/ with expected/; delay_execution holds specs/ with expected/ and has no README (the exception).
  - Areas reached: G only.
- **Check:** every test module directory has a README, Makefile, meson.build, source and test inputs with expected output; the test lists and run options in the two build files match. Violation: a test registered in one build system only, or run options that differ between them.
- **Applies when:** a project supports more than one build system or out-of-tree extension builds.
- **Don't apply when:** there is one build system with auto-discovered tests.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## NAM: Naming

### PGQUERY-NAM-001: Pass each pipeline context under one fixed name everywhere (`pstate`, `root`, `estate`, `econtext`, `es`), and make the parser's and planner's context the first parameter of every function that takes it.

- **Rationale:** a context argument that is always present and always named the same carries the range table, planner state or execution state to any helper without globals, and makes every signature read the same way and greppable. Functions that do not need the context leave it out, which documents that too.
- **Evidence:**
  - `src/include/nodes/pathnodes.h:285`: "This struct is conventionally called "root" in all the planner routines."
  - Search over the 59 in-scope `.c` files: `ParseState *` parameters are named `pstate` 307 times and `parentParseState` twice (the constructors `src/backend/parser/parse_node.c:39` `make_parsestate` and `src/backend/parser/analyze.c:237` `parse_sub_analyze`, which take the parent level); `pstate` is the first parameter in all 307.
  - Same search: `PlannerInfo *` parameters are `root` 363 times (first parameter in 361), with one `alternative_root` and one walker taking it as its `context` (`src/backend/optimizer/plan/setrefs.c:3817`). Examples: `src/backend/optimizer/plan/planmain.c:54` `query_planner(PlannerInfo *root, ...)`, `src/backend/optimizer/util/pathnode.c:1026` `create_seqscan_path(PlannerInfo *root, ...)`, `src/backend/optimizer/plan/createplan.c:394`.
  - Same search: `EState *` parameters are `estate` 73 times and `parentestate` once (`src/backend/executor/execMain.c:2755`, the parent level); e.g. `src/backend/executor/nodeSort.c:221`, `src/backend/executor/execUtils.c:197`.
  - Same search: `ExprContext *` parameters are `econtext` all 77 times; e.g. `src/backend/executor/execExprInterp.c:146`, `src/backend/executor/execSRF.c:43`.
  - Same search: `ExplainState *` parameters are `es` all 95 times; e.g. `src/backend/commands/explain.c:68`, `:70`.
  - Position differs by context: `estate`, `econtext` and `es` usually follow the object being worked on (`es` is first in 21 of 95, `econtext` in 10 of 77), so the first-parameter part holds for `pstate` and `root` only.
  - Areas reached: A, C, D, E, F, G.
- **Check:** grep parameters of each context type: they carry the fixed name, or a qualified variant for a different level (`parentParseState`, `subroot`, `parentestate`); parser and planner functions take the context first. Violations: a context parameter under another name, or `pstate`/`root` in a later position where no callback signature forces it.
- **Applies when:** many functions share a per-invocation context object.
- **Don't apply when:** functions are few or the context is a true global for the process.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-NAM-002: Name per-node-type functions by one verb template per phase: `transform<X>` in analysis, `ExecInit<Node>`/`Exec<Node>`/`ExecEnd<Node>`/`ExecReScan<Node>` in the executor, `create_<kind>_path`, `create_<kind>_plan` and `make_<kind>` in the planner, and `ExecInit*`/`ExecPrepare*`/`ExecBuild*`/`ExecEval*`/`ExecJust*` for expressions.

- **Rationale:** each phase has one function per node type, and the central dispatch switches call them. A fixed template makes the switches read as tables, lets a reader jump from a node type to its handler in every phase, and tells which phase and which lifetime contract a call belongs to (for example, `create_*_plan` takes a Path while `make_*` builds a bare Plan node from parts; `ExecInit*` assumes the per-query memory context while `ExecPrepare*` switches to it).
- **Evidence:**
  - `src/backend/parser/parse_expr.c:150` (`case T_ColumnRef: transformColumnRef`) and the rest of that switch; `src/backend/parser/analyze.c:366` (`T_InsertStmt` -> `transformInsertStmt`); `src/backend/parser/parse_clause.c:112` `transformFromClause`, `:1856` `transformWhereClause`. Search for definitions starting `transform[A-Z]`: parse_expr.c 48, analyze.c 22, parse_clause.c 21.
  - `src/backend/executor/execProcnode.c:166-168` `ExecInitResult`, `:569-570` `ExecEndResult`, `:505-518` `MultiExecHash` and the bitmap nodes, `:783-799` `ExecShutdownGather`, `ExecShutdownHash`, ...; `src/backend/executor/execAmi.c:141-142` `ExecReScanResult`, `:339-340` `ExecIndexMarkPos`.
  - `src/include/executor/nodeSort.h:20-29` (Init, End, MarkPos, RestrPos, ReScan, Estimate, InitializeDSM, InitializeWorker, RetrieveInstrumentation); `src/include/executor/nodeAppend.h:20-26` (Init, End, ReScan, Estimate, InitializeDSM, ReInitializeDSM, InitializeWorker); `src/include/executor/nodeSeqscan.h:20-22`.
  - `src/backend/executor/execExpr.c:143` `ExecInitExpr`, `:229` `ExecInitQual`, `:370` `ExecBuildProjectionInfo`, `:4491` `ExecBuildGroupingEqual`; `:757-759` ExecPrepareExpr "differs from ExecInitExpr in that we don't assume the caller is already running in the EState's per-query context"; `src/backend/executor/execExprInterp.c:159-178` the `ExecJust*` fast paths, `:3000` `ExecEvalFuncExprFusage`; `src/backend/executor/execSRF.c:58`/`:103` `ExecInitTableFunctionResult`/`ExecMakeTableFunctionResult` and `:475`/`:528` `ExecInitFunctionResultSet`/`ExecMakeFunctionResultSet`.
  - `src/backend/optimizer/util/pathnode.c:1026`, `:1092`, `:2907` (`create_seqscan_path`, `create_index_path`, `create_sort_path`); `src/backend/optimizer/plan/createplan.c:2050`, `:2723`, `:2784` (`create_sort_plan`, `create_limit_plan`, `create_seqscan_plan`), `:5556` `make_seqscan`; `src/backend/optimizer/path/allpaths.c:632`, `:828`, `:2956` (`set_plain_rel_size`, `set_plain_rel_pathlist`, `set_function_pathlist`); `src/backend/optimizer/plan/setrefs.c:1385`, `:1459`, `:1889` (`set_*_references`). Search: 44 `create_*_path` in pathnode.c, 44 `create_*_plan` and 43 `make_*` in createplan.c, 20 `set_*_pathlist`/`_size` in allpaths.c.
  - Areas reached: A, C, D, E, F.
- **Check:** for each node type, find its function in each phase and check that the name follows the template, with the node's own state or path type as argument. Violations: a phase function under a different verb (`build_sort_plan`, `SortCleanup`, `ResetFoo`), a `make_*` builder that takes a Path, or a node lifecycle function that takes the generic base type.
- **Applies when:** a closed family of node types each needs one function per phase, called from central dispatch.
- **Don't apply when:** there are few node types or a single phase.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-NAM-003: Name tree-pass callbacks `<purpose>_walker` (read-only, returns bool) or `<purpose>_mutator` (returns a rebuilt copy), and in the rewriter and planner name the pass's state struct `<purpose>_context` and its public entry `<purpose>`.

- **Rationale:** the suffix says whether the callback only inspects the tree or rebuilds it, which decides whether its input can be shared. Where a pass has a context struct and an entry point, the matching names let a reader find all three pieces from any one of them.
- **Evidence:**
  - `src/backend/rewrite/rewriteManip.c:383-387` `OffsetVarNodes_context`, `:390` `OffsetVarNodes_walker`, `:478` `OffsetVarNodes`; `:1569-1576` `map_variable_attnos_context`, `:1579` `map_variable_attnos_mutator`, `:1701` `map_variable_attnos`.
  - `src/backend/rewrite/rewriteDefine.c:618-624`: `setRuleCheckAsUser` calls `setRuleCheckAsUser_walker`.
  - `src/backend/optimizer/plan/setrefs.c:58-63` `fix_scan_expr_context`, `:2393` `fix_scan_expr_mutator`, `:2458` `fix_scan_expr_walker` (the read-only variant); `src/backend/optimizer/plan/planner.c:149-153` `preprocess_subquery_phvs_context`, `:1666` `preprocess_subquery_phvs_walker`.
  - `src/backend/executor/execProcnode.c:779` `ExecShutdownNode_walker`; `src/backend/executor/execIndexing.c:1178` `index_expression_changed_walker`.
  - `src/backend/executor/execExpr.c:3046` `expr_setup_walker` (its state struct is `ExprSetupInfo`).
  - `src/backend/executor/nodeAgg.c:405` `find_cols_walker` (state struct `FindColsContext`, `:362`).
  - Search: of the 34 distinct callbacks passed to the shared walkers and mutators in the in-scope files, 28 carry the suffix. The exceptions are `acquireLocksOnSubLinks`, `fireRIRonSubLink`, `contains_multiexpr_param` (rewriter), `convert_combining_aggrefs` (`src/backend/optimizer/plan/setrefs.c:2770`), `ValidJsonBehaviorDefaultExpr` (parse_expr.c) and `ExplainPreScanNode` (explain.c). Context structs outside the rewriter and planner use other names (`ExprSetupInfo`, `FindColsContext`), and `having_grouping_ctx` (`src/backend/optimizer/plan/planner.c:146`) shortens the suffix.
  - Areas reached: B, C, D, E, F for the callback suffix; B and F for the `_context` and entry-point names.
- **Check:** every function passed to `expression_tree_walker`, `_mutator`, `query_tree_walker` or `planstate_tree_walker` ends in `_walker` or `_mutator` to match what it does; in rewriter and planner code its state struct is `<purpose>_context`. Violations: callbacks named `visit_node` or `helper2`, a mutator named `_walker`, or an unrelated context struct name.
- **Applies when:** a codebase has a generic tree walker and many passes built on it.
- **Don't apply when:** there is no shared walker, or the language has closures that make named callbacks unnecessary.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-NAM-004: Give the members of each enum and flag family a common upper-case prefix naming the family.

- **Rationale:** C enumerators and `#define` flags share one global namespace. A per-family prefix avoids clashes and shows at the use site which type or argument a value belongs to.
- **Evidence:**
  - `src/include/parser/parse_node.h:40-41`: `EXPR_KIND_NONE`, `EXPR_KIND_OTHER`, ... (ParseExprKind).
  - `src/include/rewrite/rewriteManip.h:39-41`: `REPLACEVARS_REPORT_ERROR`, `REPLACEVARS_CHANGE_VARNO`, `REPLACEVARS_SUBSTITUTE_NULL`; `src/include/rewrite/rewriteDefine.h:21-24` `RULE_FIRES_ON_ORIGIN` ... `RULE_DISABLED`; `src/include/nodes/nodeFuncs.h:22-34` `QTW_*` flags for query_tree_walker.
  - `src/include/executor/executor.h:67-69`: `EXEC_FLAG_EXPLAIN_ONLY`, `EXEC_FLAG_EXPLAIN_GENERIC`, `EXEC_FLAG_REWIND`.
  - `src/include/executor/execExpr.h:66-69` `enum ExprEvalOp`, every member `EEOP_*`; `:29`, `:31` `EEO_FLAG_INTERPRETER_INITIALIZED`, `EEO_FLAG_DIRECT_THREADED`; each instruction-union member is preceded by a comment naming its opcodes and named after them (`:321` "for EEOP_INNER/OUTER/SCAN/OLD/NEW_FETCHSOME" then `} fetch;` at `:332`; `:377` "for EEOP_CONST" then `} constval;` at `:383`); `src/backend/executor/execExprInterp.c:120` `#define EEO_CASE(name) CASE_##name:` derives jump labels from opcode names.
  - `src/include/nodes/pathnodes.h:142-154` `UPPERREL_*`, `:978-985` `RELOPT_*`, `:66-70` `PGS_*`; `src/backend/optimizer/plan/setrefs.c:35-39` `NRM_*`; `src/backend/optimizer/util/pathnode.c:34-39` `COSTS_*`; `src/backend/optimizer/plan/createplan.c:69-72` `CP_*`; `src/backend/optimizer/plan/planner.c:87-90` `EXPRKIND_*`.
  - Areas reached: A, B, C, D, F.
- **Check:** every enumerator and flag `#define` in a family starts with the same tag, distinct from other families. Violations: a bare `EQUAL` or `IGNORE`, or one family with mixed prefixes.
- **Applies when:** a language without scoped enums, or any codebase where constants are used far from their definition.
- **Don't apply when:** the language scopes enum members by type name already (then the prefix is noise).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGQUERY-NAM-005: Prefix the fields of each major state struct with a short tag for that struct, and name the embedded parent state `ps`, `ss` or `js`.

- **Rationale:** state structs are reached through long pointer chains and embedded "base class" members (`node->js.ps.state`). The prefix shows at every use site which struct, and which level of the hierarchy, a field belongs to, and keeps greps for one struct's fields unambiguous.
- **Evidence:**
  - `src/include/parser/parse_node.h:188-196` `struct ParseState`: `p_sourcetext`, `p_rtable`, `p_rteperminfos`, ...; search: 33 of its 34 fields start `p_`, the exception being the stack link `parentParseState`.
  - `src/include/nodes/execnodes.h:673` `es_direction` (EState), `:286` `ecxt_scantuple` (ExprContext), `:491` `ri_RangeTableIndex` (ResultRelInfo), `:431` `jf_targetList` (JunkFilter); `src/include/executor/tuptable.h:124-143` every TupleTableSlot field is `tts_*`.
  - `src/include/nodes/execnodes.h:2172-2191` MergeJoinState: `js` then every own field `mj_`; `:2139-2144` NestLoopState: `js`, `nl_NeedNewOuter`, `nl_MatchedOuter`, `nl_NullInnerTupleSlot`; `:2233` `hj_HashTable`; `:1517` `as_nplans`; `:2746-2750` LockRowsState: `ps`, `lr_arowMarks`, `lr_epqstate`.
  - Exceptions in the executor nodes: `src/include/nodes/execnodes.h:1386` `ResultState.resconstantqual` beside `rs_done`, `rs_checkqual`; AppendState's `appendplans`. The planner's PlannerInfo and RelOptInfo (`src/include/nodes/pathnodes.h:302` onward) do not use field prefixes.
  - Areas reached: A, C, E.
- **Check:** in a long-lived state struct, fields other than the embedded parent share one short prefix unique to that struct, and the parent member is `ps`, `ss` or `js`. Violations: a new unprefixed field in a struct whose other fields have one, or two structs sharing a prefix.
- **Applies when:** state objects are embedded in one another and reached through pointer chains, in a language without namespaced member access.
- **Don't apply when:** structs are small and local, or the language gives fields an unambiguous owner at the use site.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGQUERY-NAM-006: Name paired lifecycle functions with fixed antonyms on the same noun: Create/Free, Create/Destroy, make/free, Open/Close, Start/End, Start/Stop, Register/Unregister.

- **Rationale:** the function that releases something is predictable from the name of the one that made it, and a reviewer can check that each acquire has its release.
- **Evidence:**
  - `src/include/parser/parse_node.h:345-346`: `make_parsestate` / `free_parsestate`.
  - `src/include/executor/executor.h:651-652` `CreateExecutorState` / `FreeExecutorState`, `:653`/`:656` `CreateExprContext` / `FreeExprContext`, `:752-753` `ExecOpenIndices` / `ExecCloseIndices`, `:721`/`:724` `RegisterExprContextCallback` / `UnregisterExprContextCallback`, `:236`/`:244` `ExecutorStart` / `ExecutorEnd`.
  - `src/include/executor/instrument.h:133-134` `InstrStart` / `InstrStop`, `:140-141` `InstrStartNode` / `InstrStopNode`; `src/include/executor/tuptable.h:336-338` `MakeSingleTupleTableSlot` / `ExecDropSingleTupleTableSlot`.
  - `src/backend/executor/nodeHash.c:471` `ExecHashTableCreate` / `:981` `ExecHashTableDestroy`.
  - `src/backend/tcop/pquery.c:68` `CreateQueryDesc` / `:107` `FreeQueryDesc`.
  - Areas reached: A, C, E, G.
- **Check:** for each acquiring function, the release function uses the matching antonym and the same noun. Violations: an acquire with no named release (unless its comment says cleanup is by memory-context reset), or one object kind released under two different verbs.
- **Applies when:** a codebase manages resources by explicit acquire and release calls.
- **Don't apply when:** resources are released by scope or a garbage collector and no release function exists.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-NAM-007: Name the static body shared by several public wrappers with an `Internal`, `_internal` or `Impl` suffix.

- **Rationale:** the suffix marks the function that does the work, while the thin entry points (differing only in one flag, slot, memory context or optional argument) delegate to it.
- **Evidence:**
  - `src/backend/parser/parse_target.c:1753` `FigureColnameInternal`, static, called by the wrappers at `:1718` and `:1737`; `src/backend/parser/parse_func.c:2234` `LookupFuncNameInternal`, called from `:2336`, `:2457`, `:2503`.
  - `src/backend/executor/execUtils.c:242` `CreateExprContextInternal`, behind `CreateExprContext` (`:314`) and `CreateWorkExprContext` (`:339`); `src/backend/executor/execTuples.c:2298` `ExecTypeFromTLInternal`, behind `ExecTypeFromTL` (`:2282`) and `ExecCleanTypeFromTL` (`:2294`).
  - `src/backend/executor/execGrouping.c:521` `TupleHashTableHash_internal` and `:569` `LookupTupleHashEntry_internal`, shared by the public lookup functions (`:416-417`, `:444`, `:470`); `src/backend/executor/execExprInterp.c:2556` `ExecJustVarImpl`, wrapped by `ExecJustInnerVar`/`OuterVar`/`ScanVar` (`:2575`, `:2582`, `:2589`). `ExecEvalRowNullInt` (`:3325`) uses a shortened `Int` suffix.
  - `src/backend/executor/nodeHashjoin.c:227` `ExecHashJoinImpl(PlanState *pstate, bool parallel)`, behind `ExecHashJoin` (`:824`) and `ExecParallelHashJoin` (`:840`).
  - Areas reached: A, C, D, E.
- **Check:** where several public functions share a body, the shared function is static and carries one of these suffixes. Violations: a shared body under an unrelated name, or a public function that other public functions call as their implementation.
- **Applies when:** several entry points differ only in a parameter or setup step.
- **Don't apply when:** the language has default arguments or overloading that make the wrappers unnecessary.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-NAM-008: Name an extension hook `<thing>_hook`, its function-pointer type `<thing>_hook_type`, and the built-in behaviour a replacing hook stands in for `standard_<thing>`.

- **Rationale:** a plugin author finds the hook, its type and the function to chain to from one name, and the pattern is the same in the parser, rewriter, planner, executor and utility layers.
- **Evidence:**
  - `src/include/parser/analyze.h:22`, `:25`: `post_parse_analyze_hook_type`, `post_parse_analyze_hook`; defined at `src/backend/parser/analyze.c:68`.
  - `src/include/rewrite/rowsecurity.h:37`, `:40`, `:42`: one `row_security_policy_hook_type` for two hooks, `row_security_policy_hook_permissive` and `row_security_policy_hook_restrictive` (a suffixed variant).
  - `src/include/executor/executor.h:77-78` `ExecutorStart_hook_type`, `ExecutorStart_hook`, with `standard_ExecutorStart` at `:237`; the same for Run, Finish and End at `:81-92`.
  - `src/include/optimizer/planner.h:28`, `:33`, `:58`: `planner_hook_type`, `planner_hook`, `standard_planner`; `src/include/optimizer/paths.h:39`, `:43` `set_rel_pathlist_hook_type`, `set_rel_pathlist_hook`.
  - `src/include/tcop/utility.h:71`, `:78`, `:85`: `ProcessUtility_hook_type`, `ProcessUtility_hook`, `standard_ProcessUtility`; `src/include/commands/explain.h:23`, `:30`, `:56`: `ExplainOneQuery_hook_type`, `ExplainOneQuery_hook`, `standard_ExplainOneQuery`.
  - `src/test/modules/delay_execution/delay_execution.c:37` `static planner_hook_type prev_planner_hook`, `:53` chains to `standard_planner`.
  - Search: every `<x>_hook_type <x>_hook = NULL;` definition in the in-scope directories follows the pattern (analyze.c, planner.c, allpaths.c, execMain.c, utility.c, explain.c), apart from the two suffixed row-security hooks. Hooks that add to built-in behaviour rather than replace it (`post_parse_analyze_hook`, `set_rel_pathlist_hook`, `create_upper_paths_hook`, `ExecutorCheckPerms_hook`) have no `standard_` function.
  - Areas reached: A, B, C, F, G.
- **Check:** every global function pointer meant for plugins is `<thing>_hook` of type `<thing>_hook_type`, and every hook that replaces built-in behaviour has an exported `standard_<thing>` to chain to. Violations: a hook with an ad hoc name, or a replacing hook with no callable default.
- **Applies when:** a system exposes replaceable or decoratable steps to extensions through function pointers.
- **Don't apply when:** extensions are wired through a registry or interface objects rather than global pointers.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-NAM-009: Give every object a test creates a test namespace prefix (`regress_` roles, module-named settings), and enforce the role prefix in test builds.

- **Rationale:** test objects cannot collide with real objects in an installation the suite runs against (`installcheck`), and leftovers are easy to find and drop.
- **Evidence:**
  - `src/backend/commands/user.c:369-371` (outside this set's scope; the enforcing hook): under `ENFORCE_REGRESSION_TEST_NAME_RESTRICTIONS`, warns when a role name does not start with `regress_`.
  - `src/test/regress/sql/rowsecurity.sql:23-29`: `regress_rls_alice` ... `regress_rls_group2`.
  - `src/test/modules/test_rls_hooks/sql/test_rls_hooks.sql:46-47`: `regress_r1`, `regress_s1`.
  - `src/test/modules/test_oat_hooks/test_oat_hooks.c:29-34`: `REGRESS_`-prefixed C variables behind the module's settings; `:210` `MarkGUCPrefixReserved("test_oat_hooks")`; `src/test/modules/delay_execution/delay_execution.c:91` `MarkGUCPrefixReserved("delay_execution")`.
  - Search: of 283 `CREATE ROLE|USER|GROUP` lines in `src/test/regress/sql` and the two hook modules' sql/, none names a role without the `regress_` prefix (the only other matches are `CREATE USER MAPPING`).
  - Areas reached: G only.
- **Check:** roles created in tests start with `regress_`; module settings live under the module's name and the prefix is reserved. Violation: a test that creates a role or setting with a generic name.
- **Applies when:** tests run against shared or long-lived installations.
- **Don't apply when:** every test run gets a fresh, throwaway instance.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## API: Interface design

### PGQUERY-API-001: Expose each extension point as a NULL-initialised global hook of a named `<name>_hook_type` function-pointer type, declared `extern PGDLLIMPORT`, and make a replaceable stage `X()` a thin dispatcher that calls the hook if set and otherwise an exported `standard_X()` the hook can chain to.

- **Rationale:** extensions (statistics, auditing, plan advice, row security) can intercept a pipeline stage without patching core. The typedef plus the `PGDLLIMPORT` variable is the whole contract, a NULL pointer costs one test when unused, and exporting the default as `standard_X` lets a hook wrap the stage instead of copying it. Several extensions stack because each saves the previous hook value and calls it, or `standard_X` when there was none.
- **Evidence:**
  - `src/include/executor/executor.h:76-98`: one `typedef ... X_hook_type` and one `extern PGDLLIMPORT X_hook_type X_hook;` per executor hook; `:236-245` export `standard_ExecutorStart/Run/Finish/End`.
  - `src/backend/executor/execMain.c:69-76`: the hooks defined `= NULL`; `:117-119` states the convention ("a function hook variable that lets loadable plugins get control ... Such a plugin would normally call standard_ExecutorStart()"); `:136-139` the dispatcher.
  - `src/include/parser/analyze.h:21-25` and `src/backend/parser/analyze.c:67-68`, `:142-143`: `post_parse_analyze_hook`, typedef, NULL definition, called only when set.
  - `src/include/rewrite/rowsecurity.h:37-42` and `src/backend/rewrite/rowsecurity.c:77-87`: the two row-security hooks, documented and defined NULL; `:634-668` calls each only when set, after the built-in policies.
  - `src/include/optimizer/planner.h:27-33`, `:58-61` and `src/backend/optimizer/plan/planner.c:73-74`, `:344-349`: `planner_hook` and the exported `standard_planner`; `src/include/optimizer/paths.h:54-63` with `src/backend/optimizer/path/allpaths.c:3922-3927`: `join_search_hook` replacing the exported `standard_join_search`.
  - `src/backend/tcop/utility.c:70-71`, `:515-527` (`ProcessUtility_hook` or `standard_ProcessUtility`, with the same "Such a plugin would normally call" comment); `src/backend/commands/explain.c:51-52`, `:310-316` (`ExplainOneQuery_hook` or `standard_ExplainOneQuery`).
  - `src/test/modules/test_oat_hooks/test_oat_hooks.c:225-226`, `:401-409`: saves `next_ProcessUtility_hook` and chains to it or to `standard_ProcessUtility`; `src/test/modules/delay_execution/delay_execution.c:48-54`, `:94-95`: the same for `planner_hook`.
  - Search: the 24 `*_hook` variables declared in the in-scope headers (`parser/`, `rewrite/`, `executor/`, `optimizer/`, `tcop/`, `commands/explain*.h`) are all `extern PGDLLIMPORT` of a `*_hook_type`; none is declared without `PGDLLIMPORT`.
  - Hooks that only add to core's result rather than replace a stage (`post_parse_analyze_hook`, the row-security hooks, `set_rel_pathlist_hook`, `create_upper_paths_hook`) have no `standard_` function, by design.
  - Areas reached: A, B, C, F, G.
- **Check:** every hook has a `<name>_hook_type` typedef, a `<name>_hook` variable initialised to NULL with a "Hook for plugins to ..." comment, a `PGDLLIMPORT` extern, and a NULL test at its call. A replaceable stage's public function contains only the hook test and the two calls, and its default is exported. Hook installers store the previous value in a static `prev_`/`next_` variable and call it. Violations: a bare function pointer without a typedef, a hook called without the NULL test, a replaceable stage whose default is static, or an installer that overwrites the pointer without chaining.
- **Applies when:** a server or library supports loadable extensions that change built-in behaviour at defined points.
- **Don't apply when:** there is no plug-in model, or many extensions need ordered, independent callbacks; a registered handler list is then safer than hand-chained single pointers.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-002: Call a hook that may add alternatives after core has made its own candidates and before anything selects among them or depends on the final list.

- **Rationale:** an extension's alternatives must compete in the same `add_path` contest as core's, and must exist before gather paths are built or `set_cheapest` picks a winner; running the hook there also lets it inspect, delete or modify core's candidates.
- **Evidence:**
  - `src/backend/optimizer/path/allpaths.c:583-611`: `set_rel_pathlist_hook` "could add new paths ... It could also delete or modify paths added by the core code"; it runs before gathering ("We have to do this after calling the set_rel_pathlist_hook, else it cannot add partial paths") and before `set_cheapest`.
  - `src/backend/optimizer/plan/planner.c:4448-4462`: for `UPPERREL_GROUP_AGG`, the FDW's `GetForeignUpperPaths` and then `create_upper_paths_hook`, at the end of the stage's path building.
  - `src/backend/optimizer/plan/planner.c:2462-2477`: the same pair for `UPPERREL_FINAL`, followed by "we leave it to callers to do set_cheapest()".
  - The same FDW-then-hook pair at `planner.c:4893`/`4899` (WINDOW), `5134`/`5142` (DISTINCT), `5309`/`5317` (PARTIAL_DISTINCT) and `5784`/`5790` (ORDERED).
  - Local: the planner (F) is the only in-scope area that chooses among alternatives.
- **Check:** at each point where a stage's candidate list is complete, the extension call comes before selection or post-processing of the list, and FDW and generic hooks get the same input/output pair. Violations: a hook called after `set_cheapest`, or an upper stage with no hook where its siblings have one.
- **Applies when:** an optimiser makes alternatives and picks one, and extensions may contribute alternatives.
- **Don't apply when:** extensions only observe the final result.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-003: Give a function that can fail a boolean argument choosing between raising the error and returning a failure value (`missing_ok`, `noError`, `throwError`, `emitError`, `ereport_on_violation`, `violationOK`), and state in its comment what is returned on soft failure.

- **Rationale:** one implementation, with its error text in one place, serves callers that treat failure as fatal and callers that probe ("is this a type or a function?"); the raising path keeps ordinary callers free of error checks.
- **Evidence:**
  - `src/backend/parser/parse_oper.c:97-99` ("we return InvalidOid if noError is true, else raise an error"), `:368-370` (NULL if `noError`); `src/backend/parser/parse_type.c:232` (`LookupTypeNameOid(..., bool missing_ok)`); `src/backend/parser/parse_func.c:2319-2320` ("we return InvalidOid if missing_ok is true, else raise an error"). Search: `missing_ok` 20 times in `parse_func.c` and 9 in `parse_type.c`, `noError` 20 times in `parse_oper.c`; the spelling is consistent within each file.
  - `src/backend/rewrite/rewriteSupport.c:88-92`, `:104`: `get_rewrite_oid(..., bool missing_ok)` throws "if missing_ok is false".
  - `src/include/executor/executor.h:247-248` `ExecCheckPermissions(..., bool ereport_on_violation)`, `:267-268` `ExecPartitionCheck(..., bool emitError)`, `:278` `ExecFindRowMark(..., bool missing_ok)`, `:817-820` `ExecLookupResultRelByOid(..., bool missing_ok, ...)`; `src/backend/executor/execMain.c:636-642`: with the flag `aclcheck_error`, otherwise `return false`.
  - `src/backend/executor/execIndexing.c:694-696`: "If violationOK is true, we just report ... by returning 'false'. Otherwise we throw a descriptive error message here."
  - `src/backend/commands/prepare.c:436`, `:452`: `FetchPreparedStatement(const char *stmt_name, bool throwError)` raises only when `throwError`.
  - Areas reached: A, B, C, G.
- **Check:** a lookup or validation that callers sometimes probe takes such a flag, and its comment names the soft-failure value. Violations: paired near-duplicate functions (`FindX` / `TryFindX`) with copied bodies, a lookup that always raises so probing callers must catch the error, or one that always returns a sentinel and leaves every caller to word its own error.
- **Applies when:** errors are raised by non-local exit (exceptions, longjmp) and some callers must probe.
- **Don't apply when:** failure is always a bug (assert or raise an internal error), or the language returns result types everywhere.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-004: Set every out-parameter to its default at function entry, before any early return; let callers pass NULL for an optional out-parameter, say so in the function comment, write it only under `if (ptr)`, and where useful let NULL switch off the work that produces it.

- **Rationale:** callers can rely on outputs being defined on every path, including the many early returns. Several results are often computed together (sort and equality operators, a type and its typmod, a completion tag and a row count); optional pointers avoid one function per combination, and letting NULL disable the work lets one function serve lookup-only and lookup-or-insert callers.
- **Evidence:**
  - `src/backend/parser/parse_oper.c:176` ("Callers can pass NULL pointers for any results they don't care to get") with guarded stores at `:227-232`; `src/backend/parser/parse_type.c:59-60` (`typmod_p` may be NULL) with guarded stores at `:202-203` and `:213-214`; `src/backend/parser/parse_func.c:1592` (`argdefaults` "optional return value") with all outputs defaulted at `:1597-1605`, the optional one under `if (argdefaults)`.
  - `src/backend/parser/parse_relation.c:110-112`: if `sublevels_up` is NULL, only the current nesting level is searched (NULL changes the work).
  - `src/backend/rewrite/rowsecurity.c:110-114`: "Defaults for the return values" before early returns at `:121`, `:134` and `:150`; `:562-563` list outputs set to NIL first; `src/backend/rewrite/rewriteManip.c:1114-1115` (`if (subquery_ptr) *subquery_ptr = NULL;` before the early returns) and `:1714` (`*found_whole_row = false` before the walk).
  - `src/backend/executor/execGrouping.c:389-398`: "If isnew is NULL, we do not create new entries"; `:578` `if (isnew)` chooses insert or lookup; `:419-420` `*hash` written only when non-NULL. `src/backend/executor/execExprInterp.c:2478` (`changed: if not NULL, *changed is set`) with `:2517-2518`.
  - `src/backend/tcop/pquery.c:132` ("qc may be NULL if caller doesn't want a status string") with `:167`; `:678-679`, `:703-704`; `src/backend/commands/portalcmds.c:175`, `:215-217`; `src/backend/tcop/utility.c:484-485` ("May be NULL, but if not, then caller must have initialized it"), `:639-640`.
  - Areas reached: A, B, D, G.
- **Check:** in a function with pointer outputs, each mandatory `*out = default` precedes the first `return`; each output documented as optional is written only under a NULL test, and the comment says what NULL means. Violations: an output assigned only on the success path, an unconditional write to an out-parameter some caller passes as NULL, or a nullable parameter whose comment does not say so.
- **Applies when:** C-style APIs with output parameters whose callers want different subsets of the results.
- **Don't apply when:** the language has multiple or optional return values, or NULL would change semantics in a way callers can easily get wrong (use separate functions then).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-API-005: Implement each operation once as a full-parameter workhorse (`XExtended`, `XInternal`, `X_internal`) and expose the common cases as thin named wrappers that fix arguments or reshape the result.

- **Rationale:** the logic and its error messages live in one place, while callers get a short call for the usual case; the wrapper's name tells the reader which knob was fixed.
- **Evidence:**
  - `src/backend/parser/parse_type.c:33-39` (`LookupTypeName`, "Wrapper for typical case") over `LookupTypeNameExtended` at `:73-75`; `:286-291` (`typenameTypeId` returns only the OID of `typenameType`); `src/backend/parser/parse_oper.c:492-497` (`compatible_oper_opid`, "a convenience routine that extracts only the operator OID").
  - `src/backend/parser/parse_target.c:1713-1738`: `FigureColname` and `FigureIndexColname` both call `FigureColnameInternal` (`:1753-1754`, "internal workhorse"), differing only in the default result; `src/backend/parser/parse_func.c:2331` `LookupFuncName` over `LookupFuncNameInternal` at `:2234`.
  - `src/backend/executor/execUtils.c:238-243`: `CreateExprContextInternal`, "Internal implementation for CreateExprContext() and CreateWorkExprContext()", called at `:314` and `:339` with different allocation sizes; `src/backend/executor/execTuples.c:2279-2298`: `ExecTypeFromTL` and `ExecCleanTypeFromTL` call `ExecTypeFromTLInternal` with `skipjunk` false or true.
  - `src/backend/executor/execGrouping.c:417` and `:470`: `LookupTupleHashEntry` and `LookupTupleHashEntryHash` share `LookupTupleHashEntry_internal` (`:569`).
  - Areas reached: A, C, D.
- **Check:** families of near-identical functions share one implementation and differ only in fixed arguments or result shape. Violation: duplicated bodies with copied error text.
- **Applies when:** a function has several callers that each want a slightly different flavour.
- **Don't apply when:** there is one caller; a wrapper is then just indirection.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-006: Start a tree pass from a setup function that fills a stack-allocated context struct and hands its address to the walker; walkers return `false` for NULL and to continue, `true` only to abort the whole walk with a positive answer, and a utility that recurses into subqueries accepts either a Query or a bare expression through `query_or_expression_tree_walker/mutator`.

- **Rationale:** stated in nodeFuncs.c: the context "holds whatever context information the walker routine needs --- it can be used to return data gathered by the walker, too", and "true" aborts the walk "and immediately return[s] 'true' to the top-level caller". Passes stay reentrant, the walker signature stays fixed, and search walkers can short-circuit. Starting a Query at the query-level walker keeps the nesting-depth counter meaning "levels above the starting point".
- **Evidence:**
  - `src/backend/nodes/nodeFuncs.c:2046-2058` (generic walker, cited for its stated contract): setup routine fills the context, true aborts, false continues.
  - `src/backend/rewrite/rewriteManip.c:151-168`: `locate_agg_of_level` fills `context`, walks, returns `context.agg_location`; `:107-112` NULL returns false, a hit returns true "abort the tree traversal and return true"; `:309-313` the same in `checkExprHasSubLink_walker`.
  - `src/backend/rewrite/rewriteManip.c:93-100`, `:485-490` and `:1477-1484`: "Must be prepared to start with a Query or a bare expression tree; if it's a Query, we don't want to increment sublevels_up" (11 `query_or_expression_tree_walker/mutator` entry points in rewriteManip.c); `src/backend/rewrite/rewriteDefine.c:618-621`: the trivial case, the context is just `&userid`.
  - `src/backend/executor/execIndexing.c:1158-1180`: `index_expression_changed_walker` returns false for NULL, true to stop on an updated Var, otherwise the generic walker.
  - `src/backend/optimizer/plan/setrefs.c:2358-2364`: `fix_scan_expr` fills a stack `fix_scan_expr_context` before starting the mutator or walker; `src/backend/optimizer/plan/planner.c:1655-1662`: `preprocess_subquery_phvs` fills its context and starts the walker.
  - Areas reached: B, C, F.
- **Check:** walkers receive state only through the context argument and report through its fields or the boolean return; each begins `if (node == NULL) return false;`; a pass over a `Node *` that recurses into subqueries enters through `query_or_expression_tree_walker/mutator` or an explicit `IsA(node, Query)` branch. Violations: walkers carrying state in file-level statics, a walker returning true to mean "handled" rather than "stop", or a Query handed straight to the walker callback, which counts it as a sublevel.
- **Applies when:** visitor or callback traversal of a tree, especially one with nested scopes tracked by depth.
- **Don't apply when:** a closure-capable language already gives the callback its state, or an iterator API is available.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-007: Make tree edits with mutators that return a modified copy; when an edit is done in place through a walker instead, say so in the function's comment and make the caller supply a tree it may scribble on.

- **Rationale:** query trees are shared (relcache rule trees, the plan cache, the caller's original Query), so an in-place edit is a hidden side effect; the code marks every one and puts the copy duty on the caller.
- **Evidence:**
  - `src/backend/rewrite/rewriteManip.c:378-380`: "NOTE: although this has the form of a walker, we cheat and modify the nodes in-place. The given expression tree should have been copied earlier" (OffsetVarNodes); the same NOTE at `:556-558` (ChangeVarNodes), `:807-809` (IncrementVarSublevelsUp) and `:942-944` (SetVarReturningType); `src/backend/rewrite/rewriteHandler.c:1995-1997` (fireRIRonSubLink).
  - `src/backend/rewrite/rewriteHandler.c:1825-1829`: "Since ChangeVarNodes scribbles on the tree in-place, copy the RETURNING list first".
  - `src/backend/rewrite/rewriteManip.c:1290-1293`: a mutator copies the Var before changing it.
  - `src/backend/optimizer/plan/setrefs.c:2366-2388`: `fix_scan_expr` uses the copying mutator, and uses the in-place walker only in the case where it says "it's OK to just scribble on the input node tree instead of copying"; `src/backend/optimizer/plan/planner.c:1650` "We modify the PHVs in place".
  - Local: B and F; the executor never edits these trees.
- **Check:** any bool-returning walker that assigns into node fields has a comment saying so, and its callers pass a fresh `copyObject` result or a tree they own. Violations: a walker writing node fields without the note, or a caller passing a cached tree to it.
- **Applies when:** trees may be shared between owners.
- **Don't apply when:** trees are always uniquely owned, built and consumed by one pass.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-008: When failing a check is a normal outcome and the message depends on the caller, return a reason (an untranslated `gettext_noop` string, or an output flag) instead of raising, and let the caller word and raise the error.

- **Rationale:** stated: the helper "doesn't know exactly what wording for the error message would be most appropriate"; returning the reason lets INSERT, UPDATE, DELETE and MERGE callers give the right message, translated once at report time.
- **Evidence:**
  - `src/backend/rewrite/rewriteHandler.c:2655-2660`: returns NULL or a reason; "The returned string has not been translated; if it is shown as an error message, the caller should apply _() to translate it"; `:2680-2691` four `return gettext_noop("...")` reasons.
  - `src/backend/rewrite/rewriteHandler.c:3362-3369`: the caller turns the reason into an error through `error_view_not_updatable`, which reports it with `errdetail_internal("%s", _(detail))` at `:3214`.
  - `src/backend/rewrite/rewriteManip.c:1555-1562`: `map_variable_attnos` sets `*found_whole_row`; callers "should report an error ... we don't do that here because we don't know exactly what wording for the error message would be most appropriate".
  - Search: 19 `gettext_noop` uses in `src/backend/rewrite/`. Local: the rewriter.
- **Check:** predicate helpers whose result feeds an `ereport` mark the reason with `gettext_noop` at its source and the report translates it with `_()`. Violations: a helper raising a generic message itself, or a caller translating a string never marked for extraction.
- **Applies when:** a reusable check is reported in several contexts, or messages are translated.
- **Don't apply when:** there is exactly one caller and one wording.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-009: Pass the caller's requirements down a recursive builder as a bitmask of named capability flags; each level strips what its children need not honour, adds what it needs from them, and states (by `Assert` in the executor) what it cannot do.

- **Rationale:** a node can skip expensive support (backward scan, mark/restore, cheap rewind, a full target list) when no ancestor needs it, and the requirement is computed once while building rather than discovered at run time. A node that buffers its input satisfies those demands itself and shields its child.
- **Evidence:**
  - `src/include/executor/executor.h:26-34` states that eflags "will get modified as they are passed down the plan tree", with MergeJoin adding MARK and Materialize shielding BACKWARD as examples; `:46-56` defines REWIND, BACKWARD and MARK as caller promises.
  - `src/backend/executor/execMain.c:984-987`: subplans have REWIND/BACKWARD/MARK stripped, REWIND added back for rewindable subplans.
  - `src/backend/executor/nodeSort.c:257-263` and `src/backend/executor/nodeMaterial.c:208-214`: "We shield the child node from the need to support REWIND, BACKWARD, or MARK/RESTORE"; `src/backend/executor/nodeNestloop.c:288-302` adds REWIND for the inner child when there are no parameters and removes it otherwise; `src/backend/executor/nodeMergejoin.c:1491-1494` adds `EXEC_FLAG_MARK` for the inner child unless mark/restore is skipped.
  - `src/backend/executor/nodeNestloop.c:267-268`, `nodeHashjoin.c:859-860`, `nodeUnique.c:118-119`, `nodeLimit.c:452-453`, `nodeAgg.c:3320-3321`: `/* check for unsupported flags */` then `Assert` on eflags. Search: the comment appears in 10 of the 15 in-scope node files.
  - `src/backend/optimizer/plan/createplan.c:47-72`: `CP_EXACT_TLIST`, `CP_SMALL_TLIST`, `CP_LABEL_TLIST`, `CP_IGNORE_TLIST`, each described; `:2055-2061` Sort asks for `flags | CP_SMALL_TLIST` ("Otherwise, since Sort doesn't project, tlist requirements pass through"); `:2732-2733` "Limit doesn't project, so tlist requirements pass through"; `:620-621` a gating Result clears the flags.
  - Areas reached: C, E, F.
- **Check:** recursive init or build routines take a flags argument and adjust it explicitly, with a reason, before each recursive call; executor nodes assert on the flags they do not support. Violations: a node that discovers at run time a mode it was never told about at init, a buffering node that forwards BACKWARD to its child, or a recursive call that drops or hard-codes the flags without explanation.
- **Applies when:** a tree of composable operators where optional capabilities are costly, or where each node's output depends on what its parent needs.
- **Don't apply when:** every operator supports every mode cheaply, or each node's output is fixed whatever the parent.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-010: Give every node's per-tuple routine the signature `TupleTableSlot *(PlanState *pstate)`, cast to the concrete state with `castNode()` on its first line, and signal end of stream by returning NULL or an empty slot, which callers test only with `TupIsNull()`.

- **Rationale:** one demand-pull signature lets any node be any other node's child; `castNode` checks the tag in assert builds; accepting both NULL and an empty slot lets a node return its own cleared result slot (keeping the right descriptor) without a special case in callers.
- **Evidence:**
  - `src/backend/executor/README:6-11`: each node "will produce the next tuple in its output sequence, or NULL if no more tuples are available".
  - `src/include/nodes/execnodes.h:1157-1165`: `ExecProcNodeMtd` "returns NULL, or an empty TupleTableSlot, if no more tuples are available"; `src/include/executor/tuptable.h:325-326`: `#define TupIsNull(slot) ((slot) == NULL || TTS_EMPTY(slot))`.
  - `src/backend/executor/execMain.c:1532-1533`, `:1744-1745`: the top-level loops end on `TupIsNull(slot)`; `src/include/executor/execScan.h:204-209` returns the projection slot cleared "so it has correct tupleDesc".
  - `src/backend/executor/nodeSort.c:50-52`, `nodeUnique.c:46-48`, `nodeLimit.c:40-42`, `nodeMergejoin.c:596-598`: `castNode(XState, pstate)` first. Search: 13 of the 15 in-scope node files open their per-tuple routine this way (HashJoin in its inline `ExecHashJoinImpl`); Hash is driven through `MultiExecProcNode` and SubPlan is not a per-tuple node.
  - `src/backend/executor/nodeUnique.c:72-77` returns NULL after clearing its result slot; `nodeAppend.c:322-323` and `nodeMaterial.c:157` return `ExecClearTuple(...)`; `nodeSort.c:137`, `nodeNestloop.c:114`, `nodeLimit.c:96` callers test with `TupIsNull`.
  - Local: C and E; no other in-scope area consumes per-tuple results directly.
- **Check:** every operator's next-row function has the common signature and starts with a checked downcast; callers never compare a returned slot to NULL alone. Violations: `if (slot == NULL) break;`, or a node whose end is signalled through an out-parameter or a flag on the parent.
- **Applies when:** a pull-based iterator tree of heterogeneous operators returning reusable buffers.
- **Don't apply when:** push-based or vectorised engines whose unit of exchange carries its own end marker.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-011: Make each extensible implementation a struct of function pointers that callers reach only through the pointers; leave optional operations NULL and test them before every call.

- **Rationale:** new slot types, FDWs, custom paths and output destinations can be added without touching core; NULL makes "not supported" explicit and lets generic code choose a fallback or a clear error.
- **Evidence:**
  - `src/include/executor/tuptable.h:203-217`: `TupleTableSlotOps` callbacks documented, "If the slot can not 'own' a heap tuple, it should not implement this callback and should set it as NULL"; `src/backend/executor/execTuples.c:1313-1386`: four `const TupleTableSlotOps` tables with designated initializers and commented NULLs (`:1323-1329`); `:2003-2014` falls back to `copy_heap_tuple` when `get_heap_tuple` is NULL.
  - `src/backend/executor/execMain.c:1134-1140`: `fdwroutine->ExecForeignInsert == NULL` raises "cannot insert into foreign table"; `IsForeignRelUpdatable != NULL` tested before use.
  - `src/backend/optimizer/util/pathnode.c:4228-4233`: `cpath->methods->ReparameterizeCustomPathByChild` called only when non-NULL.
  - `src/include/tcop/dest.h:30-50`, `:115-130`: `DestReceiver` is four callbacks plus the destination code, with "Private fields might appear beyond this point"; type-specific parameters are set after creation by a separate call, as at `src/backend/tcop/pquery.c:1002-1008` and `src/backend/commands/portalcmds.c:422-428` (`CreateDestReceiver(DestTuplestore)` then `SetTuplestoreDestReceiverParams`).
  - Exception: `src/backend/tcop/dest.c:70-88` fills its four static `const DestReceiver`s with positional initializers.
  - Areas reached: C, F, G.
- **Check:** in-tree method tables are `const`, and every optional entry is NULL-checked at each call. Violations: stub functions standing in for NULL on optional operations, unconditional calls through optional pointers, or code that switches on the implementation type to call type-specific functions directly.
- **Applies when:** C plug-in interfaces, or one producer feeding several interchangeable consumers.
- **Don't apply when:** every operation is mandatory (a NULL is then a bug and should be asserted), or the language has interfaces or traits.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-API-012: Support an "initialise only" mode (`EXEC_FLAG_EXPLAIN_ONLY`) in which startup performs every validity and permission check but has no side effects.

- **Rationale:** EXPLAIN must build the full state tree to print it, and must fail where execution would fail, but must not fire triggers, allocate large work areas or run anything.
- **Evidence:**
  - `src/include/executor/executor.h:36-39`: "no side-effects of startup should occur. However, error checks (such as permission checks) should be performed."
  - `src/backend/executor/execMain.c:266-267`: AFTER-trigger setup skipped; `:862` `ExecCheckPermissions` runs unconditionally in InitPlan; `:333` and `:437`: ExecutorRun and ExecutorFinish assert they are never reached in this mode.
  - `src/backend/executor/execUtils.c:780-786`: the unpopulated-materialized-view error is suppressed only "when the query won't actually be run".
  - `src/backend/executor/nodeIndexscan.c:974-979`: "If we are just doing EXPLAIN ... stop here", so an index-advisor plugin can explain plans with hypothetical indexes; `src/backend/executor/nodeAgg.c:3730-3732`: "Skip massive memory allocation if we are just doing EXPLAIN".
  - `src/backend/commands/explain.c:563-566`: plain EXPLAIN starts the executor with `EXEC_FLAG_EXPLAIN_ONLY`.
  - Exception: `src/backend/executor/execMain.c:170-172` skips the read-only-transaction check under this flag, since nothing will be written.
  - Areas reached: C, E, G.
- **Check:** the dry-run flag is tested by every init path with side effects or heavy setup and by none of the permission or validity checks. Violations: a check skipped in dry-run mode without a reason, or a side effect (trigger setup, write, notification, large allocation) performed in it.
- **Applies when:** a system offers plan, preview or dry-run modes.
- **Don't apply when:** there is no preview mode.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-013: Have every expression-compile routine take the caller's result location (`Datum *resv, bool *resnull`), and compile sub-expressions straight into the slots their consumer reads, such as `fcinfo->args[i]`.

- **Rationale:** a value never needs copying between steps: a function's argument is written straight into its call frame. The compiler, not the runtime, decides the data flow.
- **Evidence:**
  - `src/backend/executor/execExpr.c:919-930`: `ExecInitExprRec(Expr *node, ExprState *state, Datum *resv, bool *resnull)`, "Step's output location is always what the caller gave us".
  - `src/backend/executor/execExpr.c:2780-2782`: function arguments compiled into `&fcinfo->args[argno].value`; `:1331-1333` the scalar of a hashed ScalarArrayOpExpr "directly into left function argument".
  - `src/include/executor/execExpr.h:309-311`: every step carries `resvalue`/`resnull` pointers.
  - `src/backend/executor/README:126-133`: Var steps point "directly to the appropriate args[].value .isnull elements ... thus avoiding extra work to copy the result values around".
  - Local: expression compilation (D).
- **Check:** each emit routine is told where to put its result rather than returning a temporary the caller must move.
- **Applies when:** building a register- or slot-addressed instruction stream.
- **Don't apply when:** the target is a stack machine, where the result location is implied.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-014: Represent an empty compiled qual as a NULL `ExprState` that means "always true" at both ends: builders return NULL for an empty input, evaluators accept NULL and return true, each end citing the other, and hot callers test the pointer to skip the call.

- **Rationale:** empty qual lists are very common; representing them as NULL skips allocation and lets the hot path avoid a function call entirely.
- **Evidence:**
  - `src/backend/executor/execExpr.c:148-150`: `ExecInitExpr` returns NULL for a NULL node; `:235-237` `ExecInitQual` "short-circuit (here and in ExecQual) for empty restriction list"; `:877-879` `ExecCheck` returns true for a NULL state "(here and in ExecInitCheck)"; `:4505-4510` `ExecBuildGroupingEqual` returns NULL when no columns are compared ("See special case in ExecQual()").
  - `src/backend/executor/execGrouping.c:72-73`: `execTuplesMatchPrepare` returns NULL for `numCols == 0`.
  - `src/include/executor/executor.h:532-534`: `ExecQual` "short-circuit (here and in ExecInitQual)" returns true for NULL.
  - `src/include/executor/execScan.h:172-179` skips all qual and projection work when both are NULL; `:220-224` tests `qual == NULL ||` "to avoid a function call to ExecQual()".
  - `src/backend/executor/nodeNestloop.c:183`, `src/backend/executor/nodeMergejoin.c:788`: `otherqual == NULL || ExecQual(...)`; `src/backend/executor/nodeSeqscan.c:276-290` picks a qual-free `ExecSeqScan` variant when `qual == NULL`.
  - Areas reached: C, D, E.
- **Check:** for each builder/evaluator pair the empty case is handled the same way at both ends and each end names the other. Violation: a builder that returns NULL while its evaluator dereferences it.
- **Applies when:** an empty compiled object has an obvious neutral result.
- **Don't apply when:** NULL also means "error" or "not yet built", which would make it ambiguous.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-015: Give every out-of-line expression step function the signature `void (ExprState *state, ExprEvalStep *op[, ExprContext *econtext])`, writing its result through `op->resvalue`/`op->resnull`, and never let it dispatch steps or evaluate sub-expressions.

- **Rationale:** a uniform signature lets the interpreter and JIT-generated code call any helper the same way; forbidding dispatch inside helpers keeps control flow in the caller, whose dispatch method differs between evaluators.
- **Evidence:**
  - `src/include/executor/execExpr.h:33-36`: `typedef void (*ExecEvalSubroutine) (ExprState *state, struct ExprEvalStep *op, ExprContext *econtext)`.
  - `src/include/executor/execExpr.h:852-918`: search finds 37 `ExecEval*` externs taking `(ExprState *state, ExprEvalStep *op ...)`, 35 of them returning void; the exceptions are `ExecEvalStepOp` (an opcode accessor, not a step) and `ExecEvalJsonExprPath`, which returns the index of the next step to jump to.
  - `src/backend/executor/execExprInterp.c:3000-3010`: `ExecEvalFuncExprFusage` computes the call and writes `*op->resvalue`/`*op->resnull`.
  - `src/backend/executor/README:206-215`: helpers "are not allowed to perform expression step dispatch themselves ... all subexpression results they need must be computed by earlier steps".
  - Local: expression evaluation (D).
- **Check:** every helper called from the dispatch loop has the same parameter list, and none calls back into the evaluator to run part of the same program. Running a separate nested program (as `ExecEvalSubPlan` runs another plan) is not a violation.
- **Applies when:** a VM's helpers are shared between several execution engines.
- **Don't apply when:** there is only one engine.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-016: Fill an expression step in a zero-initialised stack scratch (`ExprEvalStep scratch = {0}`) and push a copy of it; helpers that prepare a step leave the push to the caller and say so.

- **Rationale:** pushing copies the struct, so one scratch variable is reused for consecutive steps; leaving the push to the caller lets function-like nodes (DISTINCT, NULLIF) reuse the function-call setup and swap only the opcode.
- **Evidence:**
  - `src/backend/executor/execExpr.c:922`: `ExprEvalStep scratch = {0};` (14 occurrences in the file); `:2692` `ExprEvalPushStep` copies the step with `memcpy`.
  - `src/backend/executor/execExpr.c:2700-2701`: ExecInitFunc "*scratch is not pushed here, so that callers may override the opcode"; `:1218-1232` DistinctExpr calls ExecInitFunc, sets `scratch.opcode = EEOP_DISTINCT`, then pushes.
  - `src/backend/executor/execExpr.c:3161-3162`: "Prepare step for the evaluation of a whole-row variable. The caller still has to push the step."
  - Local: expression compilation (D).
- **Check:** instruction emitters work on a value-initialised local and push by copy; helper comments say whether they push.
- **Applies when:** emitting many fixed-size instructions into a growable array.
- **Don't apply when:** instructions are variable-sized or individually heap-allocated.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-API-017: Check EXECUTE permission and call `InvokeFunctionExecuteHook` at executor initialisation, for every function the compiled expression or node will call.

- **Rationale:** doing the ACL check once at startup keeps it off the hot path, and every path that installs a function call (generic calls, array ops, hash probes, grouping equality, SRFs, aggregate support functions) passes through the same security and audit gate.
- **Evidence:**
  - `src/backend/executor/execExpr.c:2714-2718`: ExecInitFunc runs `object_aclcheck(... ACL_EXECUTE)`, `aclcheck_error`, `InvokeFunctionExecuteHook(funcid)`; `:1294-1311` ScalarArrayOpExpr checks both the comparison and the hash function; `:4561-4566` ExecBuildGroupingEqual checks each equality function. Search: five `object_aclcheck` calls in execExpr.c, each followed by `InvokeFunctionExecuteHook`.
  - `src/backend/executor/execSRF.c:733-737`: init_sexpr does the same for set-returning functions.
  - `src/backend/executor/nodeAgg.c:3817-3822`: the aggregate itself, and `:3884-3907`, `:3982-3986` its final, serial, deserial and transition functions, checked against the aggregate owner.
  - Exception, stated: `src/backend/executor/execExpr.c:1635-1636` "We don't check permissions here as a type's input/output function are assumed to be executable by everyone."
  - Local: D and E.
- **Check:** every place a callable is resolved for later invocation has a permission check and the execute hook before the call frame is built. Violation: an `fmgr_info` lookup with no ACL check nearby and no comment explaining why.
- **Applies when:** user-defined callables are invoked on behalf of a user with privileges.
- **Don't apply when:** the callables are fixed internal routines with no privilege model.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-API-018: Write `ExecInit<Node>` in one fixed order: `makeNode` the state, set `ps.plan`, `ps.state` and `ps.ExecProcNode`, create the expression context if needed, initialise children with `ExecInitNode`, then the result slot and projection, then quals and other expressions, then node-specific state.

- **Rationale:** later steps depend on earlier ones (the result type depends on child types; quals may contain SubPlans that must attach to an existing parent state), and a common order makes each init routine a fill-in-the-blanks exercise reviewers can scan.
- **Evidence:**
  - `src/backend/executor/nodeNestloop.c:277-317`: create state, set plan/state/ExecProcNode, `ExecAssignExprContext`, both children, result slot and projection, quals.
  - `src/backend/executor/nodeResult.c:192-231`: the same order, ending `return resstate;`.
  - `src/backend/executor/nodeSeqscan.c:235-275`: the same for a scan, with the relation and scan slot in place of children; `ExecProcNode` is set last because the variant is chosen from the qual and projection.
  - `src/backend/executor/nodeHashjoin.c:966-971` states the dependency: "must build the ExprStates before ExecHashTableCreate() so we properly attribute any SubPlans".
  - Local: executor nodes (E).
- **Check:** in each init routine, `ps.plan` and `ps.state` are set straight after allocation, and `ExecInitQual`/`ExecInitExpr` calls come after `ExecAssignExprContext` and the result slot. Violation: building quals before the state node is linked to its plan and estate.
- **Applies when:** building a runtime tree that mirrors a static plan tree.
- **Don't apply when:** nodes are constructed by a framework with its own lifecycle.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-019: Signal a parameter change by adding the parameter to the child's `chgParam` set before rescanning it, and in `ExecReScan<Node>` reset the node's own state to exactly what init left and rescan a child only when its `chgParam` is NULL.

- **Rationale:** parameter changes propagate lazily: a child whose `chgParam` is set is rescanned by its next `ExecProcNode`, so an eager rescan would do the work twice; the child learns which inputs changed and can choose between a cheap rewind and a full recompute; resetting to the init values makes a rescanned node behave like a fresh one.
- **Evidence:**
  - `src/backend/executor/README:22-26`: "a moderately intelligent scheme to avoid rescanning nodes unnecessarily".
  - `src/include/executor/executor.h:324` and `src/backend/executor/execProcnode.c:496`: a node with `chgParam` set is rescanned before its next tuple; `src/backend/executor/execAmi.c:85-100` propagates `chgParam` down in `ExecReScan`.
  - `src/backend/executor/nodeUnique.c:182-187`: "if chgParam of subnode is not null then plan will be re-scanned by first ExecProcNode" then `if (outerPlan->chgParam == NULL) ExecReScan(outerPlan);`. Search: the guard appears in every in-scope node file with a child (Sort, Material, Limit, Result, Append, NestLoop, HashJoin, Hash, MergeJoin, Agg, LockRows, Unique).
  - `src/backend/executor/nodeMergejoin.c:1661-1665` resets the same fields to the same values as init at `:1615-1619`; `src/backend/executor/nodeHashjoin.c:1765-1771` mirrors `:1059-1066`.
  - `src/backend/executor/nodeNestloop.c:143-152`: outer values stored into PARAM_EXEC slots, `innerPlan->chgParam = bms_add_member(...)`, then `ExecReScan(innerPlan)`; `:393-397` the inner plan "MUST NOT be re-scanned from here".
  - `src/backend/executor/nodeSubplan.c:226-240` marks `chgParam` for each `parParam` "otherwise the ExecReScan() below won't know"; `src/backend/executor/nodeAppend.c:455-459` passes its own `chgParam` to its subplans because "ExecReScan doesn't know about my subplans".
  - Local: C and E.
- **Check:** wherever code writes a runtime parameter that a subtree reads, it also marks that parameter changed on the subtree root; every rescan routine resets each state field init sets and guards child rescans with the `chgParam == NULL` test. Violations: an unconditional `ExecReScan(child)`, writing `ecxt_param_exec_vals[...]` without updating `chgParam`, or a rescan that forgets a done or position flag.
- **Applies when:** iterator trees re-run with new parameter values (correlated subqueries, nested loops) that hold cached results.
- **Don't apply when:** trees are always rebuilt rather than reset, or hold no cached state.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-020: When a node never projects or never evaluates expressions, say so in its init routine: set `ps_ProjInfo = NULL` with a comment, skip `ExecAssignExprContext` with a comment saying why, and copy the child's slot ops when it returns the child's slots unchanged.

- **Rationale:** the explicit statement keeps readers from hunting for a missing setup step, and copying the child's slot ops lets the parent optimise for the slot type the node actually returns.
- **Evidence:**
  - `src/backend/executor/nodeSort.c:250-255` ("Sort nodes don't initialize their ExprContexts because they never call ExecQual or ExecProject") and `:272-277` ("this node doesn't do projections", `ps_ProjInfo = NULL`).
  - `src/backend/executor/nodeMaterial.c:201-206`: the same statement for Material.
  - `src/backend/executor/nodeLockRows.c:309-314` (no ExprContext), `:326-329` ("node returns unmodified slots from the outer plan", copies `resultops`), `:331-335` (`ps_ProjInfo = NULL`).
  - `src/backend/executor/nodeLimit.c:465-471`: Limit never calls ExecQual or ExecProject "but they need an exprcontext anyway" for its limit expressions; `src/backend/executor/nodeUnique.c:139-144`; `src/backend/executor/nodeHash.c:428-433`.
  - Local: executor nodes (E).
- **Check:** every operator init either builds projection info or sets it to NULL with a comment; pass-through operators take their result slot type from their child. Violation: leaving the field to the zeroed allocation without saying so.
- **Applies when:** a base state struct carries optional machinery that many subtypes do not use.
- **Don't apply when:** every subtype uses the machinery.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-021: Have every Path constructor fill each field of the common Path header and cost the node in the same call, and keep Plan-node builders (`make_<kind>`) free of costing: they take bare parts and the caller copies costs from the Path.

- **Rationale:** `add_path` compares Paths the moment they exist, so a Path must never be returned uncosted or with a defaulted flag. Costs are worked out once, while Paths are built; recomputing them when building Plans would duplicate and could contradict those numbers, and builders that take only parts can be used where no matching Path exists.
- **Evidence:**
  - `src/backend/optimizer/util/pathnode.c:1026-1043`: `create_seqscan_path` assigns pathtype, parent, pathtarget, param_info, the three parallel fields and pathkeys, then calls `cost_seqscan`; `:1092-1123` `create_index_path` ends with `cost_index`; `:2915-2935` `create_sort_path` then `cost_sort`; `:3804-3834` `create_limit_path` copies the subpath's costs and adjusts them. Search: 44 `create_*_path` functions and 45 `makeNode(*Path)` calls in pathnode.c.
  - `src/backend/optimizer/plan/createplan.c:5541-5551`: plan builders "are not passed the original Path ... Under no circumstances should one of these functions do its own cost calculations"; `:5422-5436` `copy_generic_path_info` copies costs, rows, width and the parallel flags; `:2807-2811` `make_seqscan(...)` then `copy_generic_path_info`; `:5555-5569` `make_seqscan` fills only tlist, qual, children and scanrelid.
  - Local: the planner (F).
- **Check:** in each Path constructor every header field is assigned and a cost function or explicit cost copy runs before return; no `make_*` function calls a `cost_*` routine or takes a Path, and each `create_*_plan` copies costs onto the node it returns.
- **Applies when:** one representation is costed and compared as soon as it is built, and a second, executable one is derived from it.
- **Don't apply when:** objects are finished by a later pass, or there is only one representation.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-API-022: Pass a caller's private data to callbacks and hooks as an opaque `void *` (an argument, or a field kept beside the callback pointer) whose real type is a struct the caller declares.

- **Rationale:** a generic phase (query_planner, an upper-stage hook, a hash table, parse analysis) must call back into code whose data it does not know; a `void *` carries that data without making the phase depend on the caller's types or on globals, so several users can be active at once.
- **Evidence:**
  - `src/include/parser/parse_node.h:230-237`: ParseState's optional callback hooks share `void *p_ref_hook_state; /* common passthrough link for above */`; `src/backend/parser/parse_node.c:53-59` child ParseStates inherit the hooks and the link.
  - `src/include/optimizer/planmain.h:25-26`: `typedef void (*query_pathkeys_callback) (PlannerInfo *root, void *extra);`; `src/backend/optimizer/plan/planmain.c:44-45`, `:306`: "qp_extra is optional extra data to pass to qp_callback", `(*qp_callback) (root, qp_extra)`; `src/backend/optimizer/plan/planner.c:129-136`: `standard_qp_extra`, "Passthrough data for standard_qp_callback"; `src/include/optimizer/planner.h:50-54`: `create_upper_paths_hook_type (..., void *extra)`.
  - `src/backend/executor/execGrouping.c:524` and `:624`: the simplehash callbacks recover their table from `tb->private_data`, after `:411-414` stored the per-call input slot and functions on the table.
  - Areas reached: A, D, F.
- **Check:** callbacks whose callers vary take or find a `void *` for caller data, and what a caller passes is a named struct, not a cast scalar or a global set before the call.
- **Applies when:** C callbacks from a generic routine to specific callers.
- **Don't apply when:** the language has closures or generics.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PGQUERY-API-023: When a context or location argument is used only to place an error cursor, say so in the function comment and accept NULL and -1 for "not available".

- **Rationale:** lookup helpers are called both from parse analysis, which has a ParseState and a location, and from DDL or internal code, which has neither; making the error-position arguments optional lets one function serve both.
- **Evidence:**
  - `src/backend/parser/parse_oper.c:98-99` ("pstate and location are used only to report the error position; pass NULL/-1 if not available"), `:369-370`, `:1006-1007`.
  - `src/backend/parser/parse_type.c:70` ("pstate is only used for error location info, and may be NULL"), `:537`.
  - `src/backend/parser/parse_oper.c:150-158`: LookupOperWithArgs passes `NULL` and `-1`.
  - `src/backend/parser/parse_node.c:110-115`: `parser_errposition` is a no-op for `location < 0` or a NULL pstate.
  - Local: parse analysis (A).
- **Check:** a parameter named like a context or a location that the body uses only for an error position is documented as such, and the error helper tolerates the absent value. Violations: dereferencing such an argument unconditionally, or callers inventing fake contexts to call the function.
- **Applies when:** error reporting wants a source position but the function is also useful where no source text exists.
- **Don't apply when:** the context is needed for the result, not just for diagnostics.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

## ERR: Error handling

### PGQUERY-ERR-001: Report can't-happen internal failures with a bare `elog(ERROR, ...)` and a terse untranslated message, and every failure a user can reach with `ereport(ERROR, errcode(...), errmsg(...))`, adding a cursor position with `parser_errposition` wherever source text exists.

- **Rationale:** `elog` is `ereport` with `errmsg_internal`: the SQLSTATE defaults to internal error and the message is not translated, which is right for bugs and keeps internal checks cheap enough to write. User errors need a specific SQLSTATE clients can act on, a translatable message, and (in analysis) a pointer into the query text. The choice of call makes the audience visible at the call site.
- **Evidence:**
  - `doc/src/sgml/sources.sgml:416-432`: states that `elog` defaults the SQLSTATE, is not translated, "should be used only for internal errors", and is preferred for "cannot happen" checks.
  - `src/backend/parser/parse_type.c:270-274` `ereport` with `ERRCODE_UNDEFINED_OBJECT` and `parser_errposition`, against `parse_type.c:208-209` `elog(ERROR, "cache lookup failed for type %u")` marked "should not happen".
  - `src/backend/rewrite/rewriteSupport.c:65` `elog` "cache lookup failed for relation" against `:106-109` `ereport` `ERRCODE_UNDEFINED_OBJECT` "rule ... does not exist"; `src/backend/rewrite/rewriteHandler.c:1771-1774` `elog` on a malformed stored rule against `:2178-2181` `ereport` `ERRCODE_INVALID_OBJECT_DEFINITION` for user-caused rule recursion.
  - `src/backend/executor/execCurrent.c:62-63` `elog` cache lookup failure next to `:67-70` `ereport` `ERRCODE_UNDEFINED_CURSOR`; `src/backend/executor/execIndexing.c:656-657` `elog` "unexpected failure to find arbiter index" against `:606-611` `ereport` `ERRCODE_OBJECT_NOT_IN_PREREQUISITE_STATE`.
  - `src/backend/executor/execExprInterp.c:2412-2414` `elog` for an attnum beyond natts ("should never happen") next to `:2423-2426` `ereport` `ERRCODE_UNDEFINED_COLUMN` for a dropped column; `src/backend/executor/execSRF.c:316-318` `ereport` `ERRCODE_DATATYPE_MISMATCH`.
  - `src/backend/executor/nodeLimit.c:370-373` `ereport` `ERRCODE_INVALID_ROW_COUNT_IN_RESULT_OFFSET_CLAUSE` against `:335-336` `elog` "impossible LIMIT state"; `src/backend/executor/nodeSubplan.c:292-294` `ERRCODE_CARDINALITY_VIOLATION` against `:74-77` `elog` "CTE subplans should not be executed via ExecSubPlan".
  - `src/backend/optimizer/plan/planner.c:4442-4446` `ereport` `ERRCODE_FEATURE_NOT_SUPPORTED` "could not implement GROUP BY" with errdetail, against `src/backend/optimizer/plan/createplan.c:377-378` `elog` "failed to assign all NestLoopParams to plan nodes".
  - `src/backend/commands/prepare.c:294-300` `ereport` `ERRCODE_SYNTAX_ERROR` for a wrong parameter count against `:171-172` `elog` "EXECUTE does not support variable-result cached plans"; `src/backend/tcop/pquery.c:393-396` `ereport` `ERRCODE_UNDEFINED_CURSOR` against `:266` `elog` "unrecognized node type".
  - Search, `ereport(ERROR` / `elog(ERROR` in the in-scope files: A 429/74, B 73/38, C 55/48, D 45/33, E 19/59, F 8/72, G 26/26. In the six planner files every one of the 8 `ereport(ERROR` calls carries an `errcode`. `parser_errposition` appears in every in-scope parser analysis file (e.g. 73 times in `parse_expr.c`, 48 in `parse_func.c`).
  - Areas reached: A, B, C, D, E, F, G.
- **Check:** every error a valid or invalid SQL statement can trigger carries an `errcode` and, in parse analysis, a `parser_errposition`; every `elog(ERROR` describes a state only a bug, a corrupt catalog or a broken extension can produce. A violation is `elog` for bad user input, an `ereport` without `errcode` for a user error, or a user SQLSTATE dressed onto an internal invariant.
- **Applies when:** the system has both end-user diagnostics with error codes and translation, and internal consistency checks that survive into release builds.
- **Don't apply when:** all errors go to one audience (a developer tool or a library with return codes only).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-ERR-002: End every switch (or if-chain) over a node tag or another module's enum with `elog(ERROR, "unrecognized <thing>: %d", (int) value)`, and after a non-returning error on a path that still needs a value, assign or return a dummy marked `/* keep compiler quiet */`.

- **Rationale:** a node type or enum value that reaches code not updated for it fails loudly with a recognisable message naming the value, instead of being silently ignored. Compilers that cannot see that `elog(ERROR)` does not return would warn about an uninitialised variable or a missing return; the fixed comment tells readers the line is dead and exists only for the compiler.
- **Evidence:**
  - `src/backend/parser/parse_expr.c:377-378` "unrecognized node type" then `result = NULL; /* keep compiler quiet */`; `src/backend/parser/parse_node.c:465-467`; `src/backend/parser/parse_relation.c:535-536` `return NULL; /* keep compiler quiet */` after "nsitem not found (internal error)".
  - `src/backend/rewrite/rewriteHandler.c:1848-1850` "unrecognized commandType: %d"; `:1984-1986` "unrecognized node type: %d" on `nodeTag`; `:3464-3466` "unrecognized CmdType"; `src/backend/rewrite/rowsecurity.c:603-605`; `src/backend/rewrite/rewriteHandler.c:2583-2584` and `src/backend/rewrite/rewriteManip.c:1157-1158` (`/* not reached */`) dummy returns.
  - `src/backend/executor/execProcnode.c:385-388` default with `result = NULL; /* keep compiler quiet */`; `src/backend/executor/execAmi.c:309-311`; `src/backend/executor/execMain.c:928-931` "unrecognized markType" then `relation = NULL; /* keep compiler quiet */`.
  - `src/backend/executor/execExpr.c:2664-2666` default of the main node switch; `:1072-1074` "unrecognized paramkind".
  - `src/backend/executor/nodeMergejoin.c:1429-1431` "unrecognized mergejoin state"; `src/backend/executor/nodeHashjoin.c:804-806`; `src/backend/executor/nodeNestloop.c:338-340` "unrecognized join type"; `src/backend/executor/nodeLimit.c:334-338` and `src/backend/executor/nodeLockRows.c:175-178` with keep-compiler-quiet assignments.
  - `src/backend/optimizer/plan/createplan.c:540-543`; `src/backend/optimizer/path/allpaths.c:3895-3897`; `src/backend/optimizer/plan/planner.c:2862-2863` `return ROW_MARK_EXCLUSIVE; /* keep compiler quiet */`; `src/backend/optimizer/plan/setrefs.c:1355-1357`.
  - `src/backend/tcop/pquery.c:798-801` "unrecognized portal strategy" then `result = false; /* keep compiler quiet */`; `src/backend/tcop/utility.c:392-395` (`return 0; /* silence stupider compilers */`); `src/backend/commands/portalcmds.c:198-201` (`return; /* keep compiler happy */` after `ereport`).
  - Search, `unrecognized ...: %d` messages / keep-compiler-quiet, not-reached or silence-compiler comments in the in-scope files: A 15/27, B 11/3, C 9/2, D 8/1, E 7/4, F 11/8, G 15/6.
  - Exceptions, stated in the code: a switch that deliberately handles a subset says so, e.g. `src/backend/rewrite/rewriteHandler.c:282-284` ("ignore other types of RTEs") and `src/backend/executor/execAmi.c:363-366` (only `elog(DEBUG2)` "unless caller asks to restore"). Switches over small closed enums inside the parser and tcop list every value with no default instead (PGQUERY-INV-004).
  - Areas reached: A, B, C, D, E, F, G.
- **Check:** each switch on a node tag or on an enum owned by another module ends in a default (or final `else`) that raises an internal error printing the value as `%d` with an `(int)` cast; code after a non-returning error that a compiler would flag carries the "keep compiler quiet" comment. A violation is a silent `default: break;` where every value should be handled, a missing default on an open-ended tag set, or an uncommented dummy return.
- **Applies when:** C code dispatches on open-ended or growing tag sets, and the error routine is not reliably seen as non-returning by every compiler.
- **Don't apply when:** the language enforces exhaustive matching, or the switch is over a closed enum where the compiler's missing-case warning is wanted (PGQUERY-INV-004).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGQUERY-ERR-003: Write user messages as fixed translatable templates: lower-case `errmsg` without a final period, full-sentence capitalised `errdetail` and `errhint` ending in a period, names quoted as `\"%s\"`, and whole alternative strings (or a `/* translator: */`-commented keyword) rather than words spliced into one format.

- **Rationale:** messages are translated, so translators must see whole sentences that each language can reorder; a uniform grammar (short primary fact, sentence-style detail and hint) lets clients embed the primary message anywhere and reads consistently in logs.
- **Evidence:**
  - `doc/src/sgml/sources.sgml:566-576` (primary messages: no capital, no final period; detail and hint: complete sentences ending in a period), `:601-603` (lower case), `:537` (quote user-supplied identifiers), `:896-898` (texts are translated).
  - `src/backend/parser/parse_oper.c:642-645` errmsg "operator is not unique: %s" with sentence-style errdetail and errhint; `src/backend/parser/parse_relation.c:1484-1488` errmsg with `\"%s\"`, then errdetail and errhint sentences.
  - `src/backend/parser/parse_clause.c:1933` and `src/backend/parser/parse_func.c:2862` `/* translator: %s is name of a SQL construct */` before a keyword substitution; `src/backend/parser/parse_func.c:2709-2713` states the two schemes (custom message, or a context name only when it is "just a SQL keyword") "to avoid creating translation problems"; `src/backend/parser/parse_expr.c:584` `err = _("...")` then `:598-601` `errmsg_internal("%s", err)`.
  - `src/backend/rewrite/rewriteDefine.c:293-295` errmsg "rule actions on OLD are not implemented", errhint "Use views or triggers instead."; `:554-557` errmsg with `\"%s\"` and errdetail sentence.
  - `src/backend/rewrite/rewriteDefine.c:518-520` and `:564-575` choose with `isSelect ?` between complete errmsg and errdetail strings; `src/backend/rewrite/rewriteHandler.c:3438-3463` one complete message per command type rather than a spliced verb.
  - `src/backend/tcop/pquery.c:940-941` errmsg "cursor can only scan forward", errhint "Declare it with SCROLL option to enable backward scan."; `src/backend/commands/prepare.c:299-300` errdetail "Expected %d parameters but got %d."; `src/backend/commands/prepare.c:332-336`.
  - Areas reached: A, B, G.
- **Check:** errmsg strings start lower-case and do not end in `.`; errdetail and errhint strings are capitalised sentences ending in `.`; object names are quoted; a `%s` that inserts an SQL keyword carries a translator comment; no format takes a verb, noun or clause chosen in code (`errmsg("cannot %s view \"%s\"", cmdname, ...)` is a violation).
- **Applies when:** user-visible messages have separate primary, detail and hint parts and are localised.
- **Don't apply when:** messages are English-only internal logs, or their format is fixed by an external protocol.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-ERR-004: Around a call into code that cannot be given the parse context, set up a stack-allocated parser (or scanner) error-position callback, and cancel it right after the call.

- **Rationale:** type input functions, namespace lookups and table opens know nothing about the query text, yet their errors should still point at the right token. The callback attaches the cursor position to any error raised inside without threading a ParseState through unrelated modules.
- **Evidence:**
  - `src/backend/parser/parse_node.c:123-137` states the purpose and the usage pattern (local `ParseCallbackState`, setup, call, cancel); `:170-176` the callback skips query-cancel errors.
  - `src/backend/parser/parse_node.c:417-422` around `numeric_in`; `src/backend/parser/parse_type.c:416-422` around the type's typmodin function.
  - `src/backend/parser/parse_oper.c:1032-1034` around `LookupExplicitNamespace`; `src/backend/parser/parse_relation.c:1464` and `:1496` around `table_openrv_extended`; `src/backend/parser/parse_func.c:268-278` around `func_get_detail`.
  - `src/backend/parser/scan.l:1154-1161` the scanner's twin with the same stated pattern, used at `src/backend/parser/parser.c:409-410`.
  - Search: the setup calls occur only in `src/backend/parser/` (9 in-scope files plus `parse_coerce.c`, `parse_utilcmd.c`); none in the rewriter, executor, planner or tcop.
  - Local: parser only.
- **Check:** every setup call is paired with a cancel on the normal path in the same function and block; the state struct is a local; the code between them is a call into another module. A violation is an error raised from a foreign module during analysis with no position, where a location was available.
- **Applies when:** errors exit non-locally through layers that do not share a context object, and an outer layer can add useful context.
- **Don't apply when:** errors propagate as return values the caller can decorate.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-ERR-005: When a user-supplied name cannot be resolved, work out why and say it in `errdetail` or `errhint`: no object of that name, present but outside the search path, wrong argument types, a near-miss spelling, or a forward reference.

- **Rationale:** a bare "does not exist" has, in the code's own words, "proven remarkably unhelpful"; the analyser already has the information to tell the user what to change, so it spends extra effort on the failure path.
- **Evidence:**
  - `src/backend/parser/parse_oper.c:659-696` `oper_lookup_failure_details` distinguishes no such name, not in search_path, and wrong argument types (with a cast hint).
  - `src/backend/parser/parse_func.c:984-996` `func_lookup_failure_details`, the same for functions and procedures.
  - `src/backend/parser/parse_relation.c:38-51` fuzzy column-matching state "for building diagnostic messages", used at `:3852-3861` for the "Perhaps you meant to reference the column" hint.
  - `src/backend/parser/parse_relation.c:1477-1488` a not-yet-visible CTE gets a specific errdetail and errhint, with the "remarkably unhelpful" comment.
  - Local: parser only.
- **Check:** for each "not found" error on a user-supplied name, look for a diagnosis step that picks a detail or hint; a bare "X does not exist" where the code could tell schema-path, argument-type or spelling problems apart is a violation.
- **Applies when:** users type names resolved against overloaded, schema-scoped or nested scopes.
- **Don't apply when:** the namespace is flat and unambiguous.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-ERR-006: Reject valid but unsupported combinations with `ERRCODE_FEATURE_NOT_SUPPORTED`, naming the feature, and add an `errhint` with the alternative where one exists.

- **Rationale:** users can tell "you wrote something wrong" from "this is not done (yet)", clients can branch on the code, and the hint redirects them to a working approach. An internal `elog` would misreport a reachable limitation as a bug.
- **Evidence:**
  - `src/backend/parser/analyze.c:596-597` "WHERE CURRENT OF on a view is not implemented".
  - `src/backend/rewrite/rewriteDefine.c:292-295` "rule actions on OLD are not implemented" with hint "Use views or triggers instead."; `src/backend/rewrite/rewriteManip.c:1191-1193` and `:1203-1205` conditional utility and set-operation statements "are not implemented"; `:1919-1925` "treat it as an unimplemented feature"; `src/backend/rewrite/rewriteHandler.c:4053-4055` "DO INSTEAD NOTIFY rules are not supported for data-modifying statements in WITH".
  - `src/backend/executor/execMain.c:1136-1138` "cannot insert into foreign table" when the FDW lacks the routine; `src/backend/executor/execTuples.c:145-147` "cannot retrieve a system column in this context".
  - `src/backend/executor/nodeMergejoin.c:1574-1576` "RIGHT JOIN is only supported with merge-joinable join conditions"; `src/backend/executor/nodeLockRows.c:131-136` "cannot lock rows in foreign table".
  - `src/backend/optimizer/plan/planner.c:4442-4446` "could not implement GROUP BY" with errdetail.
  - `src/backend/tcop/utility.c:1894-1895` "only a single relation is allowed in CREATE STATISTICS".
  - Search, `ERRCODE_FEATURE_NOT_SUPPORTED` in the in-scope files: A 98, B 33, C 13, D 6, E 3, F 7, G 3. The wording "not implemented" / "not supported" in errmsg is the parser's and rewriter's habit (29 and 16 hits); the executor, planner and tcop phrase the same code as "cannot ..." or "could not implement ...".
  - Areas reached: A, B, C, E, F, G.
- **Check:** errors for legal-but-unsupported input use `ERRCODE_FEATURE_NOT_SUPPORTED`, with a message naming the construct. A violation is an `elog` or a `SYNTAX_ERROR` for a user-reachable unsupported case.
- **Applies when:** the system has known gaps users can hit with legal input.
- **Don't apply when:** none.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-ERR-007: Attach the affected object to constraint-violation errors with `errtable`, `errtablecol` or `errtableconstraint`, and add the offending values as a conditional `errdetail` built by a value-description helper.

- **Rationale:** clients get machine-readable schema, table, column and constraint fields; people get the failing values when they are allowed to see them (the helper returns NULL otherwise, so the detail is omitted or replaced by a generic one).
- **Evidence:**
  - `src/backend/executor/execMain.c:2098-2108` `ExecBuildSlotValueDescription`, then `val_desc ? errdetail("Failing row contains %s.", val_desc) : 0` and `errtableconstraint`.
  - `src/backend/executor/execMain.c:2235-2246` the same for not-null, with `errtablecol`.
  - `src/backend/executor/execPartition.c:328-338` `ExecBuildSlotPartitionKeyDescription`, conditional errdetail, `errtable(rel)`.
  - `src/backend/executor/execIndexing.c:940-964` `BuildIndexValueDescription` for both keys, a generic errdetail when either is unavailable, `errtableconstraint`.
  - Search: `errtable*` calls in the in-scope files occur only in `execMain.c` (3), `execIndexing.c` (3) and `execPartition.c` (1).
  - Local: executor framework only.
- **Check:** constraint-violation `ereport`s carry an object-identity call and a conditional errdetail. A violation is values formatted straight into errmsg, or a detail emitted unconditionally.
- **Applies when:** errors report data-integrity failures to clients that may act on them.
- **Don't apply when:** the error is internal (PGQUERY-ERR-001).
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-ERR-008: Write no cleanup code for the error path: leave memory to context deletion and other resources to transaction abort, and have cleanup entry points that run callbacks take an `isCommit` flag so the abort path releases memory without calling them.

- **Rationale:** errors unwind by `longjmp`, so per-function error cleanup would be unreliable and everywhere. One abort mechanism releases memory, locks, pins and executor state. Callbacks may touch state that is no longer consistent after an error, so they run only on the normal path, and teardown that might fail again is skipped during abort.
- **Evidence:**
  - `src/backend/executor/execMain.c:15-17` states that `ExecutorEnd` must always be called "unless it is aborted due to error".
  - `src/backend/executor/execUtils.c:412-415` "If isCommit is false, we are being called in error cleanup, and should not call callbacks but only release memory"; `:981-986` shutdown callbacks "will *not* be called in the event that execution is aborted by an error"; `:1042-1046` `ShutdownExprContext(econtext, isCommit)` clears the list without calling.
  - `src/backend/executor/execGrouping.c:176-181` no `DestroyTupleHashTable`; the table goes away with its context.
  - `src/backend/commands/portalcmds.c:285-287` and `:292-296` skip `ExecutorEnd` during error abort because "other mechanisms will take care of releasing executor resources".
  - Search: no `PG_TRY` in any in-scope file of areas A to F (52 files); all 7 uses are in G (`pquery.c` 3, `utility.c` 3, `portalcmds.c` 1), and each exists to restore process-wide pointers or event-trigger state, not to free memory (PGQUERY-ERR-010).
  - Areas reached: C, D, G stated or shown in code; the absence of error-path cleanup verified by search across A, B, E and F.
- **Check:** functions that acquire per-query resources have no `PG_TRY` or `goto cleanup` for the error case unless they hold something the abort machinery does not track, or must restore global state. Cleanup entry points that run callbacks take a commit/abort flag. A violation is a try/catch block that only frees memory, or a callback invoked during error cleanup.
- **Applies when:** errors unwind by non-local exit and a central abort releases tracked resources.
- **Don't apply when:** resources are not tracked by any owner; then explicit cleanup is required.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-ERR-009: When an expression is compiled for soft evaluation (an `ErrorSaveContext` is present), compile the soft variant: a `_SAFE` opcode or a step carrying the escontext, reporting through `errsave`, with a jump past later checks once `error_occurred` is set.

- **Rationale:** constructs such as soft casts and JSON ON ERROR must turn errors into values. Choosing the soft path at compile time keeps the common hard path free of tests, and skipping later checks stops a second error from overwriting the saved one or escalating to a hard error.
- **Evidence:**
  - `src/backend/executor/execExpr.c:1638-1641` `EEOP_IOCOERCE` or `EEOP_IOCOERCE_SAFE` chosen by `state->escontext`.
  - `src/backend/executor/execExpr.c:3585-3598` CoerceToDomain pushes `EEOP_JUMP_IF_NULL` on `&state->escontext->error_occurred` so remaining constraints are not checked against a discarded result.
  - `src/backend/executor/execExprInterp.c:4484-4491` `ExecEvalConstraintNotNull` reports with `errsave` on the step's escontext.
  - `src/backend/executor/execExprInterp.c:3180-3191` `ExecEvalCoerceViaIOSafe` asserts the ErrorSaveContext, tests `SOFT_ERROR_OCCURRED` and yields NULL.
  - Local: expression evaluation only.
- **Check:** code that can run in "return an error as a value" mode decides so at setup, not with a mode test inside each hot step; its error calls go through `errsave`. A violation is an `ereport(ERROR` reachable from a step compiled for soft evaluation.
- **Applies when:** some callers need errors as values and others need them thrown.
- **Don't apply when:** every error should abort.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-ERR-010: Before pointing process-wide "current" variables at a portal, save each in a `save<Name>` local; under `PG_TRY`, on error mark the portal failed, restore every saved variable and re-throw, restore the same set on the normal path, and clear an owner's pointer to a resource before tearing the resource down.

- **Rationale:** portals nest (a cursor FETCH inside a function inside a query), so the active portal, resource owner and portal context must always return to the outer values. The abort machinery cleans up the executor only if the portal is flagged failed, so later cleanup does not touch half-built state. Clearing the owner's pointer first means that if teardown itself errors, abort processing will not shut the same executor down twice; during abort, fragile teardown is skipped.
- **Evidence:**
  - `src/backend/tcop/pquery.c:437-439` and `:450-458` (save locals, then redirect), `:590-601` (`MarkPortalFailed`, restore, `PG_RE_THROW`), `:604-608` (normal-path restore).
  - `src/backend/tcop/pquery.c:718-737` saves `TopTransactionResourceOwner` and the memory context too, because VACUUM-like commands replace them ("Ain't that ugly?"), restored accordingly in the catch at `:805-823` and after at `:826-835`; `:1399-1407`, `:1440-1451`, `:1459-1461` the same in `PortalRunFetch`.
  - `src/backend/commands/portalcmds.c:330-332`, `:367-377`, `:475-486`, `:494-496` the same in `PersistHoldablePortal`.
  - `src/backend/tcop/utility.c:1693-1702` `PG_TRY`/`PG_FINALLY` to undo `EventTriggerInhibitCommandCollection`.
  - `src/backend/commands/portalcmds.c:269-271` (if the portal is `PORTAL_FAILED`, avoid "anything that is likely to fail again"), `:292-300` (reset `queryDesc` "before anything else" so the executor is not shut down twice; skip when failed), `:439` `portal->queryDesc = NULL; /* prevent double shutdown */`.
  - `src/backend/commands/prepare.c:201-203` "DO NOT add any logic that could possibly throw an error between GetCachedPlan and PortalDefineQuery, or you'll leak the plan refcount."
  - Local: portals and utility dispatch (G); these are the only `PG_TRY` blocks in the in-scope files.
- **Check:** every assignment to `ActivePortal`, `CurrentResourceOwner` or `PortalContext` in these paths is preceded by a `save...` local and matched by a restore both in `PG_CATCH` and after `PG_END_TRY`; every catch calls `MarkPortalFailed` and ends with `PG_RE_THROW()`; cleanup routines NULL the owner's field before the shutdown calls and guard them with a failed-state test; nothing can throw between acquiring a counted reference and handing it to its owner. A violation is a catch that returns normally, a restore on only one path, or teardown that clears the pointer only after it succeeds.
- **Applies when:** code relies on ambient global state and unwinds with `longjmp` or exceptions, and cleanup can itself fail and be re-entered.
- **Don't apply when:** context is passed explicitly, or scoped guards restore state automatically.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

## MEM: Memory and ownership

### PGQUERY-MEM-001: Allocate everything that lives for an operation in the memory context that owns it (`palloc`, never `malloc`), free it all by deleting or resetting that context, and write no destroy functions: end routines release only non-memory resources.

- **Rationale:** an error can `longjmp` out at any point; with all memory in a context freed as a unit, nothing leaks and no error-path or retail-free code is needed. Deleting a context is one call and cannot miss anything. Non-memory resources (relations, buffer pins, tupdesc refcounts, tuplesorts, scans) still need explicit release, so end routines exist for those alone.
- **Evidence:**
  - `src/backend/parser/gram.y:85-91` bison uses `palloc`/`pfree` ("This prevents memory leaks if we error out during parsing"); `src/backend/parser/scan.l:140-142` `%option noyyalloc noyyrealloc noyyfree` so flex uses the project allocator; `src/backend/parser/parser.c:365` and `src/backend/parser/parse_oper.c:628` document returned strings as palloc'd.
  - `src/backend/executor/README:273-277` (one per-query context, "rather than messing with retail pfree's and probable storage leaks, we just destroy the memory context") and `:324-327` (ExecEndNode need not free memory but must close relations and drop pins).
  - `src/backend/executor/execUtils.c:103-109` the EState is made inside the context it creates, and `:230-234` one `MemoryContextDelete` frees everything; `src/backend/executor/execMain.c:1543-1547` and `:1570-1576` ExecEndPlan releases pins and refcounts only; `src/backend/executor/execIndexing.c:266-270` IndexInfo arrays left to FreeExecutorState.
  - `src/backend/executor/execExpr.c:125-128` "there is no ExecEndExpr function"; resources beyond memory register an ExprContext shutdown callback, once, guarded by a flag, as at `src/backend/executor/execSRF.c:680-687`; `src/backend/executor/execGrouping.c:176-181` no DestroyTupleHashTable.
  - `src/backend/executor/nodeSort.c:313-320` `tuplesort_end`, NULL the pointer, then end the child; `src/backend/executor/nodeMaterial.c:246-253` the same with `tuplestore_end`; `src/backend/executor/nodeHashjoin.c:1086-1110` tuplestores and hash table, each NULLed, then both children; `src/backend/executor/nodeLimit.c:533-537` and `src/backend/executor/nodeResult.c:239-246` only end their child; `src/backend/executor/nodeSeqscan.c:331-332` only closes its scan.
  - `src/backend/tcop/pquery.c:134-135` "Must be called in a memory context that will be reset or deleted on error"; `:116-117` "Only the QueryDesc itself need be freed"; `:1323-1328` `MemoryContextDeleteChildren` between statements; `src/backend/commands/prepare.c:267` "No need to pfree other memory, MemoryContext will be reset"; `src/backend/commands/portalcmds.c:500-506`.
  - Search: no `malloc(` or `free(` call in any in-scope `.c` file (the one hit is a comment at `scan.l:1397`).
  - Areas reached: A, C, D, E, G.
- **Check:** no `malloc`/`free` in pipeline code; generated code is configured to use the project allocator; end and close routines contain releases of non-memory resources (close, unpin, `tuplesort_end`, `table_endscan`) and end each child once, but no chains of `pfree` of query-lifetime state; functions that allocate freely state the context they must run in. A violation is a destroy function for per-query data, a long run of per-field `pfree`s in an end routine, or per-query data allocated in a longer-lived context.
- **Applies when:** the runtime has region or arena allocation with well-defined lifetimes and non-local error exits.
- **Don't apply when:** objects outlive any one region, memory must be returned early, or objects hold OS resources a region reset cannot release (those still need explicit close).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-MEM-002: Run per-row work in a short-lived per-tuple context and reset it at the start of each row cycle and again when a candidate row is rejected, never by freeing results individually.

- **Rationale:** expression evaluation and called functions allocate freely; one reset per row bounds memory for arbitrarily long scans without tracking allocations. Resetting at the top of the loop keeps the previous row's results valid while the caller still uses them. APIs that allocate during evaluation say which context they leak into and who resets it.
- **Evidence:**
  - `src/backend/executor/README:282-286` states that most processing is done in per-tuple contexts "reset to empty once per tuple".
  - `src/backend/executor/execMain.c:1732-1733` (ExecutePlan) and `:1527-1528` (ExecPostprocessPlan) `ResetPerTupleExprContext` at the top of the loop; `src/include/executor/execScan.h:182-186` reset before fetching and `:248-251` again when a tuple fails the qual; `src/backend/executor/execPartition.c:286-287` "use per-tuple context here to avoid leaking memory".
  - `src/backend/executor/execSRF.c:227` `ResetExprContext` before every call of the function; `src/backend/executor/execGrouping.c:170-172` lookups "may leak memory in the tempcxt. It is caller's responsibility to reset that context reasonably often, typically once per tuple".
  - `src/backend/executor/nodeNestloop.c:88-92` reset at entry and `:249-252` "Tuple fails qual, so free per-tuple memory and try again"; the same entry comment at `src/backend/executor/nodeResult.c:93-97`, `src/backend/executor/nodeMergejoin.c:624-628`, `src/backend/executor/nodeHashjoin.c:253-257`; `src/backend/executor/nodeHash.c:176` per input tuple while building.
  - Exception: `src/backend/executor/nodeAgg.c:2558-2559` resets its per-input-tuple context after advancing the aggregates, since nothing downstream reads those results.
  - Areas reached: C, D, E.
- **Check:** every loop that evaluates expressions per row resets a per-row context once per iteration (normally at the top, and after a rejected candidate). A violation is per-row evaluation in the per-query context, manual frees of evaluation results, or a reset placed after the result has been handed to the caller.
- **Applies when:** row-at-a-time processing allocates per row and a region allocator exists.
- **Don't apply when:** results must survive across iterations (copy them out first, PGQUERY-MEM-005), or the runtime is garbage-collected.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-MEM-003: Pair each `oldcxt = MemoryContextSwitchTo(x)` with `MemoryContextSwitchTo(oldcxt)` on every exit of the same function, and build data that must outlive the current context explicitly in the named longer-lived context.

- **Rationale:** the current memory context is implicit global state; a switch without a restore leaks allocations into the wrong lifetime for everything that follows. Lazy creation can happen from a per-tuple or short-lived caller, so the target lifetime must be named, not inherited.
- **Evidence:**
  - `src/backend/executor/execMain.c:180` / `:274`, `:341` / `:399`, `:443` / `:459`: switch and restore in each executor entry point; `:521-524` "Must switch out of context before destroying it".
  - `src/backend/executor/execUtils.c:1235-1242` on-demand trigger slot built in `estate->es_query_cxt`; `:1372-1378` on-demand conversion map built there; `src/include/executor/executor.h:449-453` `ExecEvalExprSwitchContext` saves and restores.
  - `src/backend/executor/execExpr.c:770-776` `ExecPrepareExpr` builds the state in `es_query_cxt` and switches back.
  - `src/backend/executor/nodeSubplan.c:219-224` "We are probably in a short-lived expression-evaluation context. Switch to the per-query context", restored at `:430`, with the array result then built "in the caller's context" at `:434-435`; `:561-565` / `:631` and `:1151-1154` / `:1277` the same.
  - `src/backend/optimizer/util/pathnode.c:4333-4352` and `src/backend/optimizer/plan/planner.c:8729-8739` allocate in the context the RelOptInfo lives in (`GetMemoryChunkContext(rel)`) so GEQO's short-lived context does not trash it; `planner.c:8928-8931` restores before an early return.
  - `src/backend/commands/portalcmds.c:110-135` switch to `portal->portalContext`, copy plan, query text and parameters, switch back; `:349-357` copy the tupdesc into `holdContext` "since it was created in executor memory"; `src/backend/commands/prepare.c:193-195` `MemoryContextStrdup(portal->portalContext, ...)`; `src/backend/tcop/pquery.c:633-635` `MemoryContextAlloc(portal->portalContext, ...)`.
  - Search, `MemoryContextSwitchTo` in the in-scope files: C 69, D 55, E 53, F 5, G 25; none in A or B, which allocate only in the caller's context.
  - Areas reached: C, D, E, F, G.
- **Check:** each switch has a matching restore on every normal exit, including early returns; objects hung off long-lived structures (portals, RelOptInfos, ResultRelInfos) are allocated in or copied into that structure's context. A violation is an early return between switch and restore, lazy initialisation in whatever context happens to be current, or a long-lived object holding a pointer into a per-query or per-tuple context.
- **Applies when:** code uses an implicit "current allocator" with several lifetimes.
- **Don't apply when:** allocators are passed explicitly, or memory is garbage-collected.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-MEM-004: Copy a node tree or Bitmapset that may be shared (relcache, plan cache, another candidate, the caller's input) before changing it, and say so in the header comment of any function that does change its input in place.

- **Rationale:** mutators share unchanged substructure between input and output, cached trees are reused by every later query, and planner data is shared between alternatives. Editing a shared piece in place silently alters the original or corrupts a later execution; in-place edits are done only on freshly built, unshared nodes, and functions that do them warn their callers.
- **Evidence:**
  - `src/backend/rewrite/rewriteManip.c:783-788` "Ensure we have a modifiable copy" (`bms_copy`) before `bms_del_member`; `:1315-1318` PlaceHolderVar flat-copied, then the copy's field replaced; `:1592-1595` `*newvar = *var` before changes.
  - `src/backend/rewrite/rewriteHandler.c:367-372` rule action and qual copied ("the stored versions in the relcache; don't touch 'em!"); `:2374-2375`; `:2559-2560` `get_view_query` returns a relcache pointer that "must be treated as read-only", copied by callers as at `:3317-3320`; `:1825-1828` RETURNING list copied because ChangeVarNodes "scribbles on the tree in-place"; `src/backend/rewrite/rowsecurity.c:736`, `:762`, `:839` policy quals copied.
  - `src/backend/optimizer/plan/setrefs.c:288-291` Plan nodes changed in place because they "were just built by the planner and are not multiply referenced", expressions through a mutator; `src/backend/optimizer/plan/createplan.c:590-594` "For paranoia's sake, don't modify the stored baserestrictinfo list"; `src/backend/optimizer/plan/planner.c:1796-1798` copy processed_tlist "instead of modifying in-place"; `:4466-4469` "important that it not scribble on input"; `src/backend/optimizer/util/pathnode.c:2680-2684` `apply_projection_to_path` only when the path "isn't referenced elsewhere"; `src/backend/optimizer/path/allpaths.c:2702-2706` copy the subquery so planning does not mess up the RTE.
  - `src/backend/tcop/utility.c:563-572` "If the given node tree is read-only, make a copy"; `src/backend/tcop/pquery.c:1155` passes `readOnlyTree` as "protect tree if in plancache"; `src/backend/commands/prepare.c:306-310` "the parser is not cool about scribbling on its input, copy first"; `src/backend/commands/explain.c:405-406` and `:429`.
  - Areas reached: B, F, G.
- **Check:** in mutators and helpers that take shared input, each field assignment or destructive set operation on an object the function did not create is preceded by a copy, or the function's header says it changes its input in place; data read from caches (`rd_rules`, `rd_rsdesc`, `get_view_query`, plan cache) passes through `copyObject` before any edit. A violation is `bms_del_member` on an uncopied Var's bitmapset inside a mutator, or an in-place walker applied to cached nodes.
- **Applies when:** trees are shared by reference, cached, and freed in bulk rather than node by node.
- **Don't apply when:** data is immutable by construction, or always deep-copied on entry.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-MEM-005: Make tuple and descriptor ownership explicit: store calls take `shouldFree`, fetch calls report it through `*shouldFree`, and anything that must survive the producer's next call or a cache invalidation is copied into storage the consumer owns.

- **Rationale:** slots pass tuples between nodes without copying, and a child guarantees its returned tuple only until its next call; the flag is the only record of who frees the data, and getting it wrong is a leak or a use-after-free. Cached tuple descriptors can be replaced by invalidation and callee-built ones may live in a short context. Copying only when needed avoids both dangling references and needless copies.
- **Evidence:**
  - `src/include/executor/tuptable.h:80-82` and `:94-96` state that with `TTS_FLAG_SHOULDFREE` the tuple is owned by the slot; `src/backend/executor/execTuples.c:1650-1663` `shouldFree` false only when the lower node keeps ownership ("If you're not certain, copy"); `:1981-1983` and `:2003-2014` fetch sets `*shouldFree` true for a copy, false for a borrowed tuple; `:2078-2085` the caller frees only when told to.
  - `src/backend/executor/execSRF.c:795-796` "Must copy it out of typcache for safety"; `:927-928` "don't assume resultDesc is long-lived"; `:453-459` and `:958-959` free a dynamically allocated descriptor (`tdrefcount == -1`) once checked; `src/backend/executor/execGrouping.c:272-275` copies the input descriptor "just for safety"; `src/backend/executor/execExpr.c:1517-1518` `lookup_rowtype_tupdesc_copy`.
  - `src/backend/executor/nodeUnique.c:97-103` "We must copy it because the source subplan won't guarantee that this source tuple is still accessible after fetching the next source tuple"; `src/backend/executor/nodeSubplan.c:297-307`; `src/backend/executor/nodeAgg.c:2469-2473` copies the first tuple of a group and `:546-547` warns that the fetched slot is not valid past the next fetch; `src/backend/executor/nodeMergejoin.c:153-154` `MarkInnerTuple` copies; `src/backend/executor/nodeLimit.c:110-114` copies the last in-window tuple for WITH TIES.
  - `src/backend/executor/nodeAppend.c:374-379` returns the child's slot as is when nothing must outlive the call.
  - Areas reached: C, D, E.
- **Check:** every API returning a pointer that may or may not be a fresh allocation tells the caller which; whenever node state keeps a reference to a child's output across another fetch, or keeps a descriptor obtained from a cache or a callee, there is an explicit copy. A violation is a function that sometimes returns a copy and sometimes a borrowed pointer with no flag, or a pointer to a child's slot stored in node state before fetching again.
- **Applies when:** stages hand buffers to each other without copying and producers reuse output buffers.
- **Don't apply when:** values are garbage-collected or reference-counted, or producers hand over ownership of each result.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-MEM-006: Give each structure that grows with the input, or whose memory use must be measured, its own memory context (or context tree), allocate its contents there, and free it by resetting or deleting that context.

- **Rationale:** a dedicated context lets the owner measure memory per structure (to decide when to spill or batch, or to report it), drop a whole batch in one call, and never leak individual pieces.
- **Evidence:**
  - `src/backend/executor/execGrouping.c:163-168` tuple hash tables take separate `metacxt` and `tuplescxt` so the tuples can live in a bump context and several tables "are reset together".
  - `src/backend/executor/nodeHash.c:557-571` creates `hashCxt` with children `batchCxt` and `spillCxt`, documented at `src/include/executor/hashjoin.h:29-34`; `nodeHash.c:1001-1002` deletes `hashCxt` ("batchCxt is a child, so it goes away too"); `:2362` resets `batchCxt` per batch; `:2953-2969` `dense_alloc` packs tuples into chunks in `batchCxt`.
  - `src/backend/executor/nodeSubplan.c:936-942` a bump context "SubPlan hashed tuples"; `src/backend/executor/nodeAgg.c:1882-1888` measures per-context allocation to decide to spill; `:4461-4470` deletes the hash contexts in end.
  - `src/backend/commands/explain.c:340-351` a separate context "to measure planner's memory consumption accurately", read at `:367` with `MemoryContextMemConsumed`.
  - Areas reached: D, E, G.
- **Check:** structures that can grow with input size live in a dedicated context and are torn down by context reset or delete. A violation is growing a large structure in the per-query context with piecewise `pfree`, or measuring its memory by counting allocations by hand.
- **Applies when:** hierarchical arena allocators exist and a structure's lifetime is clearly bounded.
- **Don't apply when:** objects have independent lifetimes that do not nest.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-MEM-007: Grow a contiguous array by doubling, and hold no pointer into it while it is being built; keep anything its elements point at in separately allocated storage and patch elements by index.

- **Rationale:** `repalloc` may move the array, so interior pointers would dangle. Result slots, workspaces and caches that steps reference must therefore live outside it.
- **Evidence:**
  - `src/backend/executor/execExpr.c:2671-2692` `ExprEvalPushStep` "potentially re-allocates es->steps, therefore no pointer into that array may be used while the expression is still being built"; starts at 16, doubles, `repalloc`.
  - `src/backend/executor/README:163-168` states the same rule and its consequence for result locations.
  - `src/backend/executor/execExpr.c:1389-1391` the AND/OR `anynull` flag is a separate `palloc_object(bool)`; `:1754-1755` "cache structs must be out-of-line for space reasons".
  - Local: expression evaluation only.
- **Check:** while a growable array is being built, look for stored addresses of its elements, and for later patching done through a saved pointer rather than an index (`state->steps[idx]`); either is a violation.
- **Applies when:** building a contiguous array that can be reallocated.
- **Don't apply when:** the container has stable element addresses (linked chunks, individually allocated nodes).
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-MEM-008: Free a rejected candidate's top node at once, never its substructure, and exempt node types that other live candidates may point to.

- **Rationale:** join search makes huge numbers of Paths, so recycling rejected nodes keeps planner memory down. Substructure is shared, so only the top node is freed. The bottom-up search makes this safe, since no higher rel can yet point to a path of the current rel; IndexPaths are exempt because BitmapHeapPaths can point to them.
- **Evidence:**
  - `src/backend/optimizer/util/pathnode.c:438-451`: "discarded Path objects are immediately pfree'd"; "We dare not try to free the substructure"; IndexPaths are not freed.
  - `src/backend/optimizer/util/pathnode.c:630-631` and `:663-664`: `if (!IsA(..., IndexPath)) pfree(...)` for the old and the new path.
  - `src/backend/optimizer/util/pathnode.c:785-790`: `add_partial_path` does the same and says why no IndexPath exemption is needed there.
  - `src/backend/optimizer/README:174-182`: the dynamic-programming order means a path can be discarded safely; "Without this, memory management for paths would be much more complicated."
  - Local: planner only.
- **Check:** where candidates are pruned, the rejected object is freed shallowly and every type that can be shared is explicitly exempt. A violation is a deep free of shared structure, or freeing a type that other live objects point to.
- **Applies when:** a search makes many short-lived candidates in a region allocator and ownership of each top node is clear.
- **Don't apply when:** garbage collection or reference counting handles this, or memory pressure is low.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-MEM-009: Strip planner-only data before handing structures on to the executor or the plan cache.

- **Rationale:** a finished plan may be cached and copied many times, so fields only the planner needs waste storage and copy time. Paths and RelOptInfos never become executor structures; RTEs and AppendRelInfos flattened into the final plan lose their unneeded substructure.
- **Evidence:**
  - `src/backend/optimizer/plan/setrefs.c:561-565` and `:577-591`: "we zero out substructure pointers that are not needed by the executor; this reduces the storage space and copying cost for cached plans".
  - `src/backend/optimizer/plan/setrefs.c:344-348`: "Rather than adjust the translated_vars entries, just drop 'em. Neither the executor nor EXPLAIN currently need that data."
  - `src/backend/optimizer/README:20-26`: Path nodes "include info needed for planning that won't be needed by the executor".
  - `src/include/nodes/pathnodes.h:6`: "We don't support copying RelOptInfo, IndexOptInfo, or Path nodes."
  - Local: planner only.
- **Check:** at the boundary where planner output becomes executor input, planner-only fields are cleared and planner-only types are not reachable from the output. A violation is a Plan holding a pointer to a Path or RelOptInfo.
- **Applies when:** one stage's output is long-lived or copied (cached, serialised).
- **Don't apply when:** the output is used once, straight away, and then freed.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

## TYP: Types and data layout

### PGQUERY-TYP-001: Start every node struct with its `NodeTag`, build a subtype by embedding the parent struct as its first member, and annotate node structs with `pg_node_attr(...)` where their generated support needs guidance.

- **Rationale:** this is single inheritance in C. Because the tag always comes first, any node can be viewed as a `Node *` to test its type, and a pointer to a subtype is a valid pointer to every ancestor, so generic code takes `PlanState *` or `Path *` while node code sees its own type. Node support functions (copy, equal, read, write) are generated from the struct definitions, so attributes tell the generator which structs are abstract and which fields must be skipped or sized (back-links that would recurse forever, arrays).
- **Evidence:**
  - `src/include/nodes/nodes.h:127` states that the first field of every node is the NodeTag, hence any node can be cast to `Node`; `nodes.h:34` documents `pg_node_attr` as input to gen_node_support.pl, attached to a whole struct or to one field.
  - `src/include/nodes/execnodes.h:1385`, `:1640`, `:1652`, `:1730`, `:2141`: `PlanState ps;`, `ScanState ss;`, `JoinState js;` as first members, each commented `/* its first field is NodeTag */` (41 such comments in the header); `:2122-2124` JoinState itself embeds `PlanState ps` first.
  - `src/include/nodes/execnodes.h:1174-1176`: PlanState is marked `pg_node_attr(abstract)` because it is never instantiated; `src/include/executor/tuptable.h:263-298`: slot implementations embed `TupleTableSlot base`, and BufferHeapTupleTableSlot embeds HeapTupleTableSlot, all `pg_node_attr(abstract)`.
  - `src/backend/executor/nodeNestloop.c:81-86`: inherited fields reached through the chain (`node->js.ps.plan`, `node->js.joinqual`, `node->js.ps.qual`); `src/backend/executor/nodeSeqscan.c:234-236` and `src/backend/executor/nodeSort.c:232-235` set `ss.ps.plan` and `ss.ps.state`.
  - `src/include/nodes/pathnodes.h:1986-1993`: Path starts with `NodeTag type`; `:2075-2077` IndexPath and `:2557-2560` SortPath embed `Path path`; `:2442-2444` NestPath embeds `JoinPath jpath`; `:2569-2572` IncrementalSortPath embeds `SortPath spath`; `src/backend/optimizer/plan/createplan.c:2091-2099` uses `best_path->spath.path.pathkeys` and `&plan->sort.plan`.
  - `src/include/nodes/pathnodes.h:168-172`, `:302-306`, `:1012-1016`: PlannerGlobal, PlannerInfo and RelOptInfo start with `NodeTag type` under `pg_node_attr(no_copy_equal, no_read, no_query_jumble)`; `:318` `parent_root pg_node_attr(read_write_ignore)`; `:352` `simple_rel_array pg_node_attr(array_size(simple_rel_array_size))`; `:1996-2001` "We do NOT print the parent, else we'd be in infinite recursion" on `parent pg_node_attr(write_only_relids)`; `:1172-1173` `parent pg_node_attr(read_write_ignore)` "(dumping it would be too verbose)".
  - Executor state nodes are generated as tag-only nodes (gen_node_support.pl treats execnodes.h as `nodetag_only`), so in the executor headers `pg_node_attr` appears only to mark abstract bases (2 uses in execnodes.h, 4 in tuptable.h), while pathnodes.h has 122.
  - Areas: C executor framework (execnodes.h, tuptable.h), E executor nodes, F planner (pathnodes.h, createplan.c).
- **Check:** every struct allocated with `makeNode` starts with `NodeTag type` or an embedded parent node struct, never a pointer to the parent; inherited fields are reached through the embedded member. Every pointer field that is a back-link, cache or array in a struct with generated support carries the matching attribute with a comment giving the reason. A violation is a subtype whose parent is not the first member, a node-like struct without a tag, or a back-pointer without `read_write_ignore`.
- **Applies when:** C code needs tagged polymorphism over many related record types, especially when support code is generated from the declarations.
- **Don't apply when:** the language has real inheritance or sum types, or support code comes from reflection.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PGQUERY-TYP-002: Downcast a tagged node only where its tag is established: after an `IsA`/`nodeTag` test, or through `castNode`, `lfirst_node` or `linitial_node`, which assert the tag.

- **Rationale:** all tree nodes share a tag header, so a wrong assumption about a node's type would otherwise surface as silent memory misuse far from the cause; the checking macros turn it into an assertion failure at the cast in assert-enabled builds, and cost nothing in production builds.
- **Evidence:**
  - `src/include/nodes/nodes.h:178` and `:180`: `castNode` checks the tag through `castNodeImpl` in assert builds and is a plain cast otherwise; `src/include/nodes/pg_list.h:176`: `lfirst_node(type, lc)` is `castNode(type, lfirst(lc))`.
  - `src/backend/parser/parse_node.c:285` `lfirst_node(A_Indices, idx)`; `src/backend/parser/parse_oper.c:144` and `src/backend/parser/parse_type.c:762` `linitial_node(TypeName, ...)`; `src/backend/parser/analyze.c:1020` `lfirst_node(ResTarget, icols)`; `src/backend/parser/gram.y:13313` `castNode(CTESearchClause, $8)` in a grammar action; `src/backend/parser/parse_target.c:144-146` plain cast directly after `IsA(res->val, ColumnRef)`.
  - `src/backend/rewrite/rewriteManip.c:109-111` plain cast after `IsA(node, Aggref)`; `:359` `lfirst_node(RangeTblEntry, l)`; `src/backend/rewrite/rewriteDefine.c:171`, `:285`, `:664` `linitial_node`, `lfirst_node`, `castNode` on Query; `src/backend/rewrite/rewriteSearchCycle.c:230`, `:237`, `:240-241` `castNode` on assumed Query, SetOperationStmt and RangeTblRef.
  - `src/backend/executor/nodeSeqscan.c:121` `SeqScanState *node = castNode(SeqScanState, pstate);` at the node's entry point.
  - `src/backend/tcop/pquery.c:496` `linitial_node(PlannedStmt, portal->stmts)`, `:1215` `lfirst_node`; `src/backend/commands/portalcmds.c:48`, `:96`; `src/backend/commands/prepare.c:233`, `:659`; `src/backend/commands/explain.c:194`, `:228`, `:2212` (`castNode(AggState, planstate)`); `src/test/modules/test_predtest/test_predtest.c:144`, `:149-150`.
  - Exception: older code still casts list cells unchecked, e.g. `src/backend/rewrite/rewriteHandler.c:4075` `(Query *) lfirst(lc2)`. A search for plain casts of `lfirst`/`linitial`/`lsecond` against checked-macro uses gives 228 to 83 in `src/backend/parser/`, 198 to 103 in `src/backend/optimizer/plan/`, 120 to 115 in `src/backend/executor/`, 11 to 18 in `src/backend/tcop/` and 12 to 25 in `explain.c`; the checking macros are the form that new code uses in every area.
  - Strength is local: the checked macros are used in A parser, B rewriter, E executor nodes and G portals and utility, but plain casts still outnumber them in the parser, planner and executor, so the checked form is the direction for new code rather than the normal form.
- **Check:** where a node is taken from a list or field and its type is assumed rather than tested, the checking macro is used. A plain cast is fine directly after an `IsA` test or inside a `switch (nodeTag(...))` case. A violation is `(Query *) linitial(list)` with no test, where `linitial_node(Query, list)` would do.
- **Applies when:** a tree uses a common header tag and generic node pointers, and a debug-build tag check is available.
- **Don't apply when:** the language has checked downcasts or sum types built in.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### PGQUERY-TYP-003: Record a node's source location as one `int` byte offset of the construct's first token, with -1 meaning unknown, and give a node synthesised by code -1 or a location copied from an input node.

- **Rationale:** byte offsets are free to compute while lexing, and tracking only the start (not bison's line and column ranges) keeps nodes small. Error cursors must point only at text the user wrote, so synthesised nodes say "unknown" rather than invent a position, and every reader treats a negative value as "no position" without a separate flag.
- **Evidence:**
  - `src/include/nodes/nodes.h:241-248`: `typedef int ParseLoc;` "-1 is used for unknown", so the generator can treat location fields specially (106 `ParseLoc` fields in the node headers).
  - `src/include/parser/scanner.h:36-44`: byte offsets, not line/column; one location per construct; `#define YYLTYPE int`.
  - `src/backend/parser/gram.y:65-80`: custom `YYLLOC_DEFAULT` keeps only the start position, and nonterminals that reduce to empty get -1; `:13243` synthesised ColumnRef for `TABLE x` gets `location = -1`.
  - `src/backend/parser/parse_node.c:110-112` and `src/backend/executor/execUtils.c:966-968`: `parser_errposition` and `executor_errposition` are no-ops for `location < 0`; `execUtils.c:955-959` says offsets are converted to character positions only when reporting.
  - `src/backend/parser/parse_target.c:445-452`: location is documented as -1 in an INSERT without a column list, so callers prefer `exprLocation`.
  - `src/backend/rewrite/rewriteManip.c:1245` synthesised BooleanTest and `:1634` synthesised ConvertRowtypeExpr get `location = -1`; `src/backend/rewrite/rewriteSearchCycle.c:125`, `:166`, `:188` synthesised RowExpr and ArrayExprs; `src/backend/rewrite/rowsecurity.c:777` `makeBoolExpr(OR_EXPR, permissive_quals, -1)`; `rewriteManip.c:178-179` a reader requires `location >= 0`.
  - `src/backend/executor/execMain.c:2153`: a NullTest the executor builds for a virtual generated column gets `location = -1`.
  - `src/backend/optimizer/plan/createplan.c:5283`: a commuted copy of an OpExpr takes `location` from the clause it copies.
  - Areas: A parser, B rewriter, C executor framework, F planner.
- **Check:** every node built from source text sets its location field; a node built internally sets -1 or copies an input node's location; error helpers treat negative as "no position". A violation is leaving 0 (a real offset) on a synthesised node, or inventing a position.
- **Applies when:** a front end wants error cursors but must keep its tree compact.
- **Don't apply when:** tools need full ranges (formatters, refactoring), where start and end are both required.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-TYP-004: Keep externally visible numbering (range-table index, attribute number) 1-based with 0 meaning "none", and convert only where an array is indexed.

- **Rationale:** RT indexes and attribute numbers appear in Vars, plans and catalogs as 1-based, which leaves 0 free as an "absent" value for every index field (resultRelation, rtindex, exclRelIndex) with no separate flag. Converting only at the point of indexing avoids two numbering schemes in flight. The executor subtracts one in the subscript; the planner instead sizes its per-RTE array one larger and leaves entry 0 unused.
- **Evidence:**
  - `src/include/parser/parsetree.h:31-32`: `rt_fetch` is `list_nth(rangetable, (rangetable_index)-1)`.
  - `src/backend/rewrite/rewriteManip.c:506-513`: `if (qry->resultRelation)`, `if (qry->mergeTargetRelation)`, `exclRelIndex` tested as booleans; `:429` `if (j->rtindex && ...)`; `src/backend/rewrite/rewriteDefine.c:286-287` `if (query->resultRelation == 0) continue;`; `src/backend/rewrite/rewriteHandler.c:4115` `Assert(result_relation != 0)`; `rewriteHandler.c:160-171` the rtable loop counts `rt_index` from 1 (`++rt_index` before use).
  - `src/include/nodes/execnodes.h:677-681`, `:699-701`: per-range-table-entry arrays, NULL if not opened or not a target; `src/backend/executor/execMain.c:951-954` `es_rowmarks[erm->rti - 1]` after asserting `rti > 0`; `src/backend/executor/execUtils.c:855-860` `es_relations[rti - 1]`; `src/include/executor/executor.h:708-711` `exec_rt_fetch` uses `rti - 1`; `src/include/executor/tuptable.h:410`, `:425-427` `tts_isnull[attnum - 1]`, `tts_values[attnum - 1]`; `src/backend/executor/execJunk.c:295-296` `old_values[j - 1]`.
  - `src/include/nodes/pathnodes.h:345-354`: `simple_rel_array` "is indexed by rangetable index (so entry 0 is always wasted)"; `src/backend/optimizer/path/allpaths.c:218-220` loops `for (rti = 1; rti < root->simple_rel_array_size; rti++)`; `pathnodes.h:3254` `ojrelid` "outer join's RT index; 0 if none".
  - Areas: A parser, B rewriter, C executor framework, F planner.
- **Check:** variables holding RT indexes or attribute numbers are never stored 0-based; `- 1` appears only inside subscripts (or the array has an unused slot 0); code iterating the rtable keeps a 1-based counter. A violation is a loop variable used both ways, or `foreach_current_index(l)` used as a varno without adding one.
- **Applies when:** identifiers from an external numbering scheme index internal arrays and absence is common.
- **Don't apply when:** the numbering is internal only, or 0 is a valid id.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-TYP-005: Define bit flags as named constants, one per line, documented by a trailing comment or a block comment over the set, with named masks for frequent combinations and predicate macros where callers test them.

- **Rationale:** flags travel in plain integer masks. Named bits read clearly at call sites, comments make each bit a documented contract, named combinations keep callers from listing the bits again, and predicates avoid repeated mask arithmetic. Where one flag word has both public and implementation-private bits, the bit range is split between two headers that point at each other.
- **Evidence:**
  - `src/backend/rewrite/rewriteHandler.c:2954`: `ALL_EVENTS` as a named OR of event bits; `src/backend/rewrite/rewriteManip.c:303` and `src/backend/rewrite/rewriteDefine.c:670` pass the named mask `QTW_IGNORE_RC_SUBQUERIES`, which `src/include/nodes/nodeFuncs.h:24` defines as `0x03 /* both of above */` among the commented `QTW_*` bits at `:22-34`.
  - `src/include/executor/tuptable.h:90-114`: `TTS_FLAG_*` as `(1 << n)` with `TTS_EMPTY()`, `TTS_SHOULDFREE()` predicates and the named set `TTS_FLAGS_TRANSIENT`; `src/include/executor/executor.h:67-73` `EXEC_FLAG_*` hex values each with a trailing comment; `executor.h:755-758` `EIIT_*` under one block comment; `src/include/executor/instrument.h:60-69` `InstrumentOption` as an enum of `1 << n` values.
  - `src/include/nodes/execnodes.h:85-95`: public `EEO_FLAG_*` bits 0-4, headed "see also execExpr.h for private flag bits", and `:102` `uint8 flags; /* bitmask of EEO_FLAG_* bits, see above */`; `src/include/executor/execExpr.h:27-31`: private bits 5 and 6, headed "see also execnodes.h for public flag bits"; `src/backend/executor/execExpr.c:466` `state->flags |= EEO_FLAG_HAS_OLD`.
  - `src/include/nodes/pathnodes.h:66-84`: `PGS_*` hex bits under a block comment, and `:86-97` named combinations `PGS_SCAN_ANY`, `PGS_JOIN_ANY`; `src/backend/optimizer/plan/createplan.c:69-72` `CP_*` with trailing comments; `src/backend/optimizer/path/allpaths.c:54-58` `UNSAFE_*` as `(1 << n)`.
  - Areas: B rewriter, C executor framework, D expression evaluation, F planner.
- **Check:** flag sets are named, non-overlapping powers of two with a shared prefix and a comment (per flag or over the set); callers never test bare literals; a combination ORed in several places has a name; a flag word split across headers is cross-referenced at both ends. A violation is a magic number tested inline, overlapping bit values, or an undocumented flag list.
- **Applies when:** several independent booleans travel together in an integer.
- **Don't apply when:** the flags are mutually exclusive (use an enum), or the language offers typed flag sets.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGQUERY-TYP-006: Give a lazily computed field whose valid result may be NULL an explicit "computed" flag, and give lazily filled run-time caches a sentinel initial value plus a revalidation by identifier on every use.

- **Rationale:** NULL cannot double as "not computed yet" when NULL is a legitimate answer ("no conversion needed"), so a separate flag stops the work being repeated on every call. Metadata that can change while the holder lives (a composite type's descriptor) cannot be filled once; a sentinel set at compile time plus an identifier comparison keeps the lazy cache correct across type changes.
- **Evidence:**
  - `src/include/nodes/execnodes.h:608-621`: "A NULL map value indicates that no conversion is needed, so we must have a separate flag to show if the map has been computed" (`ri_ChildToRootMapValid`, `ri_RootToChildMapValid`); `:512-514` `ri_extraUpdatedCols_valid`; `:522-523` `ri_projectNewInfoValid`.
  - `src/backend/executor/execUtils.c:1329-1341` and `:1358-1380`: compute once, set the flag, return the possibly NULL map.
  - `src/backend/executor/execIndexing.c:1056-1058`: `ii_CheckedUnchanged` guards the cached `ii_IndexUnchanged`.
  - `src/include/executor/execExpr.h:418` "cached descriptor for composite type - filled at runtime"; `:615` "these three fields are filled at runtime"; `:624-625` `element_type` "InvalidOid if not yet filled".
  - `src/backend/executor/execExpr.c:1371` `element_type = InvalidOid`; `:1501` and `:2531` `rowcache.cacheptr = NULL` at compile time.
  - `src/backend/executor/execExprInterp.c:2485-2487` "we must be prepared to re-do this during any node execution"; `:2503-2516` the cache is reloaded when `tupDesc_identifier` differs.
  - Local: executor only (areas C executor framework and D expression evaluation).
- **Check:** every memoised field whose value set includes NULL or 0 has a companion validity flag; every lazily filled cache is set to a sentinel when the program is built and checked for staleness before use. A violation is `if (x == NULL) x = compute();` where `compute()` may return NULL, or a cache tested only for "filled yet" when its source can change.
- **Applies when:** memoising results where "empty" is a valid answer, or caching metadata that can change while the cache holder lives.
- **Don't apply when:** the result can never be NULL (the pointer itself is the flag), or the metadata is immutable for the holder's lifetime (fill it eagerly).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-TYP-007: Represent an interpreter instruction as one fixed-size struct holding the opcode, result pointers and a union of per-opcode operands, cap its size with a static assertion, and move operands that do not fit out of line behind a pointer.

- **Rationale:** a flat array of equal-sized steps is cache-friendly and can be indexed for jumps. The 64-byte cap keeps each step in one cache line, and the assertion makes exceeding it a build failure rather than a silent slowdown.
- **Evidence:**
  - `src/include/executor/execExpr.h:300-320`: ExprEvalStep holds `opcode`, `resvalue`/`resnull` and the union; `:313-318` "The union should be kept to no more than 40 bytes on 64-bit systems (so that the entire struct is no more than 64 bytes, a single cacheline".
  - `src/include/executor/execExpr.h:776-778`: `StaticAssertDecl(sizeof(ExprEvalStep) <= 64, ...)` "Enforce the size rule given in the comment above".
  - `src/include/executor/execExpr.h:566-567` "too big to have inline" for `SubscriptingRefState *`; `:821` "EEOP_JSON_CONSTRUCTOR state, too big to inline".
  - `src/backend/executor/execExpr.c:1754-1755`: row-type caches "must be out-of-line for space reasons".
  - Local: one area (D expression evaluation).
- **Check:** a variant-record instruction type has a size assertion, and each variant that does not fit holds a pointer with a comment saying why. A violation is a new inline operand that pushes the struct past the cap, or an out-of-line operand with no reason given.
- **Applies when:** writing an interpreter or another hot loop over a homogeneous record array.
- **Don't apply when:** the records are rare or not on a hot path.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-TYP-008: Carry every SQL value as a `Datum` paired with a separate `bool` null flag (in parallel arrays or `NullableDatum`), never with an in-band sentinel.

- **Rationale:** SQL NULL applies to every type, so it cannot be encoded in the value. Keeping the flag beside the Datum lets each step propagate nullness without knowing the type.
- **Evidence:**
  - `src/include/executor/execExpr.h:309-311`: every step has `Datum *resvalue; bool *resnull;`; `:480-481` `elemvalues` / `elemnulls`; `:607` `NullableDatum *iresult`.
  - `src/backend/executor/execSRF.c:879-881`: arguments stored as `fcinfo->args[i].value` with `&fcinfo->args[i].isnull`.
  - `src/backend/executor/execExprInterp.c:700-701`: `tts_values[attnum]` and `tts_isnull[attnum]` copied as a pair; `src/backend/executor/execGrouping.c:533-535`: even the hash value is fetched with an `&isnull` output.
  - `src/include/executor/tuptable.h:131`, `:133`: a slot holds `Datum *tts_values` and `bool *tts_isnull` side by side.
  - `src/include/executor/nodeAgg.h:253`, `:255`: aggregate state keeps `transValue` and `transValueIsNull`.
  - Areas: C executor framework, D expression evaluation, E executor nodes.
- **Check:** look for functions that return or store an SQL value with no null flag beside it, or for sentinel values standing in for NULL. A violation is a Datum-returning evaluation API with no `isnull` output.
- **Applies when:** the value domain has a universal "unknown" that every operation must handle.
- **Don't apply when:** the language has native option types; use those.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-TYP-009: Name a non-node struct that is handled by reference `XxxData`, give its pointer the typedef `Xxx`, and pass the pointer type around.

- **Rationale:** such structures are almost always handled by reference, so the bare name reads as the handle, and the `Data` suffix marks the few places that touch the storage itself (sizeof, allocation, arrays). The pointer typedef can also be declared in a shared header while the struct stays private to its module. Node structs are not named this way: they are typedef'd to their own name.
- **Evidence:**
  - `src/include/nodes/execnodes.h:2169-2170` `MergeJoinClauseData *MergeJoinClause` "private in nodeMergejoin.c"; `:2224-2226` `HashJoinTupleData *HashJoinTuple`, `HashJoinTableData *HashJoinTable` (structs in hashjoin.h); `:2404-2409` `AggStatePerAggData *AggStatePerAgg` and four more "private in nodeAgg.c".
  - `src/backend/executor/nodeMergejoin.c:189` allocates `nClauses * sizeof(MergeJoinClauseData)` and `:195` uses `MergeJoinClause`; `src/backend/executor/nodeHash.c:518` `palloc_object(HashJoinTableData)` assigned to a `HashJoinTable`.
  - `src/include/executor/execPartition.h:22` `typedef struct PartitionDispatchData *PartitionDispatch;` with the struct private at `src/backend/executor/execPartition.c:146-155` and allocated by `offsetof(PartitionDispatchData, indexes)` at `:1249`.
  - `src/include/nodes/pathnodes.h:725-741`: `PartitionSchemeData` and `typedef struct PartitionSchemeData *PartitionScheme;`.
  - Areas: C executor framework (execPartition), E executor nodes, F planner.
- **Check:** a non-node struct used mostly by pointer has a `...Data` tag and an unsuffixed pointer typedef, and `sizeof` uses the `Data` name. A violation is a pointer typedef with a `Ptr` or `_t` suffix, or a struct name and pointer name that do not pair up.
- **Applies when:** a C codebase has many reference-handled structs, some of them private to one module.
- **Don't apply when:** structs are mostly passed by value, or the language has references built in.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### PGQUERY-TYP-010: Reuse one node struct with a discriminator field for variants that carry no extra data, and represent special states with existing node types rather than new ones.

- **Rationale:** every new node type costs support code (copy, print, dispatch). Where variants differ only in which plan they will become, a `pathtype` field on plain `Path` covers them; special cases such as an empty relation or a FROM-less SELECT reuse an existing type, and the comments admit the "cheat".
- **Evidence:**
  - `src/include/nodes/pathnodes.h:1953-1961`: plain Path serves several simple plan types; `pathtype` is "partially redundant with the Path's NodeTag".
  - `src/backend/optimizer/README:620-630`: one Path node, many pathtypes (T_SeqScan, T_FunctionScan, T_ValuesScan and others).
  - `src/backend/optimizer/path/allpaths.c:2366-2367`: "Rather than inventing a special "dummy" path type, we represent this as an AppendPath with no members".
  - `src/backend/optimizer/plan/planmain.c:169-175`: "We cheat a bit here by using a GroupResultPath".
  - Local: one area (F planner).
- **Check:** for each new node type, ask whether it carries fields its nearest existing type lacks. A violation is a struct identical to an existing one apart from its name, or an `is_dummy` flag added where an existing representation would serve.
- **Applies when:** node types are expensive (generated support code, large dispatch switches).
- **Don't apply when:** type-level distinctions are cheap and catch real bugs, as in languages with sum types and exhaustive matching.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGQUERY-TYP-011: Use the named scalar typedefs (`Cost`, `Cardinality`, `Selectivity`, `Index`, `Relids`) for planner quantities rather than bare `double`, `unsigned` or `Bitmapset *`.

- **Rationale:** the typedefs record what a number means: a cost, a row estimate, a fraction, an RT index, a set of relids. C will not stop a mix-up, but it becomes visible in review.
- **Evidence:**
  - `src/include/nodes/nodes.h:258-260`: `typedef double Selectivity;`, `Cost`, `Cardinality`, each with a comment on its unit.
  - `src/include/nodes/pathnodes.h:99-103`: `typedef Bitmapset *Relids;` "Set of relation identifiers"; `:2027-2030` `Cardinality rows; ... Cost startup_cost; Cost total_cost;`; `:618-623` `Cardinality total_table_pages; Selectivity tuple_fraction; Cardinality limit_tuples;`.
  - `src/backend/optimizer/plan/setrefs.c:1616` `Cost initplan_cost;`; `src/backend/optimizer/util/pathnode.c:126-127` `Cost cost1, cost2;`.
  - Local: one area (F planner).
- **Check:** struct fields and locals holding costs, row counts, selectivities, RT indexes or relid sets use the typedef. A violation is a new `double rows` field or a `Bitmapset *relids` parameter.
- **Applies when:** several numeric quantities of different meaning share one machine type.
- **Don't apply when:** the language has distinct units or newtypes that are enforced; use those.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-TYP-012: Carry "where in the query are we" as one enum in the parse context (`ParseExprKind`), set by the caller of transformExpr, and derive per-clause restrictions and messages from it.

- **Rationale:** many constructs (column references, sublinks, set-returning functions, aggregates) are legal in some clauses and not others. One enum replaces a growing set of booleans and lets each check be a single switch that also names the clause in the error.
- **Evidence:**
  - `src/include/parser/parse_node.h:27-39`: the enum and its stated purpose, "so that context-specific error messages can be printed".
  - `src/backend/parser/parse_expr.c:120-133`: transformExpr takes the kind, saves the old one, stores it in the pstate and restores it.
  - `src/backend/parser/parse_expr.c:533` column-reference restriction switch on `p_expr_kind`; `src/backend/parser/parse_func.c:2717` set-returning-function placement switch.
  - `src/backend/parser/parse_expr.c:3144`: `ParseExprKindName` supplies the clause name for messages.
  - `src/backend/parser/parse_target.c:470-478`: assignment code sets the kind itself "because we can parse subscripts without going through transformExpr()".
  - Local: one area (A parser).
- **Check:** clause-dependent legality is decided from the one context value, not from ad hoc flags passed down; adding a context means one enum value plus the switches the compiler flags. A violation is a new boolean parameter threaded through transform functions to mean "inside clause X".
- **Applies when:** the same expression grammar is reused in many clauses with different rules.
- **Don't apply when:** there are only one or two contexts.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## MAC: Macros and preprocessor

### PGQUERY-MAC-001: Keep function-like macros in headers to a single expression or a `do { } while (0)` statement wrapper, and write any helper that needs locals, branches with statements, or asserts as a `static inline` function.

- **Rationale:** inline functions type-check their arguments and evaluate them once, so anything with real logic is a function. Macros remain for one-expression accessors and flag predicates, which read like fields, and for statements, where the do-while wrapper makes the macro behave as one statement after an `if`. An expression macro that evaluates its argument twice is passed simple variables, and says so where it matters.
- **Evidence:**
  - `src/include/executor/executor.h:320-329` `ExecProcNode`, `:399-401` `ExecEvalExpr`, `:525-527` `ExecQual`, `:708-711` `exec_rt_fetch`: static inline (13 static inline functions in the header); `src/include/executor/tuptable.h:375-379` and the slot accessors that follow are static inline (12 in the header).
  - `src/include/executor/executor.h:665-668` `GetPerTupleExprContext` as a one-expression macro; `:674-678` `ResetPerTupleExprContext` and `:637-645` `do_text_output_oneline` (with its own locals) wrapped in `do { ... } while (0)`; `:558` "inline ResetExprContext, to avoid ordering issue in this file".
  - `src/include/nodes/execnodes.h:1281-1295`: `InstrCount*` statement macros in `do { } while (0)`; `src/include/executor/tuptable.h:92`, `:96` `TTS_EMPTY()`, `TTS_SHOULDFREE()` one-expression predicates.
  - `src/include/nodes/pathnodes.h:992-1010`: `IS_SIMPLE_REL`, `IS_JOIN_REL`, `IS_UPPER_REL`, `IS_OTHER_REL` as one-expression predicates; `:2036-2038` `PATH_REQ_OUTER` commented "beware double eval"; `src/include/optimizer/extendplan.h:24-34`: `GetPlannerGlobalExtensionState`, which asserts and branches, is static inline.
  - `src/include/tcop/cmdtag.h:36-49`: `SetQueryCompletion`, `CopyQueryCompletion` as static inline; `src/include/tcop/utility.h:102-103` `CreateCommandName`.
  - `src/backend/parser/gram.y:72-80` `YYLLOC_DEFAULT` and `src/backend/executor/execExprInterp.c:133-143` `EEO_NEXT`, `EEO_JUMP`: statement macros in `do { } while (0)`.
  - A search of the in-scope source and headers for a function-like `#define` whose body opens with a bare `{` finds only an array initialiser (`src/backend/tcop/cmdtag.c:30-31`), no unwrapped statement macro.
  - Areas: C executor framework, F planner, G portals and utility (with A parser and D expression evaluation for the do-while wrapper).
- **Check:** a new function-like macro in a header is either one expression or a do-while statement; anything needing locals, loops, asserts or early returns is a static inline function. A violation is a multi-statement macro in bare braces, or an expression macro with side-effecting double evaluation where an inline function would serve.
- **Applies when:** C99 or later.
- **Don't apply when:** pre-C99 compilers, or languages with real inline functions and no preprocessor.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### PGQUERY-MAC-002: Keep a table that several modules need as an X-macro list file with no include guard, where each includer defines the row macro to extract its own column and `#undef`s it after.

- **Rationale:** one list yields the enum, the name table and the property tables, so they cannot drift; the list is kept in the order its consumers need (ASCII order for the keyword generator, alphabetical for bsearch) and stays parseable by tools.
- **Evidence:**
  - `src/include/parser/kwlist.h:5-8`: representation determined by `PG_KEYWORD`, "which is not defined in this file"; `:19` "there is deliberately not an #ifndef KWLIST_H here"; `:24` ASCII order required by gen_keywordlist.pl.
  - `src/backend/parser/scan.l:78-84`: defines `PG_KEYWORD` to `value,`, includes the list to build `ScanKeywordTokens`, then `#undef`s it; `src/common/keywords.c:27-33` and `:37` read the same list for the category and bare-label columns; `src/backend/parser/README:33-35` says the keyword table lives in src/common because frontend code needs it.
  - `src/include/tcop/cmdtaglist.h:6-9`, `:19`, `:21-22`, `:26`: the command-tag list in the same form, sorted for bsearch, with columns symbol, text, event_trigger_ok, table_rewrite_ok, rowcount; `src/include/tcop/cmdtag.h:19-27` expands it into the `CommandTag` enum and `#undef`s the macro; `src/backend/tcop/cmdtag.c:30-37` expands it into the behaviour table.
  - Local: the keyword list is area A parser; the command-tag list sits in tcop beside area G but its consumers (cmdtag.h, cmdtag.c) are not among G's files.
- **Check:** parallel tables keyed by the same set of names come from one list file; each consumer defines and then `#undef`s the row macro; the list file says it is meant to be included repeatedly. A violation is a hand-maintained enum plus a separate hand-maintained name array.
- **Applies when:** several arrays or enums must stay in step.
- **Don't apply when:** the table has one consumer, or the language can generate it by reflection or code generation more clearly.
- **Strength:** local
- **Basis:** stated
- **Transfer:** C-family

### PGQUERY-MAC-003: Declare a tree-walker callback with its own context struct type and pass it to the generic walker without a cast; the generic walker is exposed through a macro that does the cast, the real function named `<name>_impl`.

- **Rationale:** declaring the context as `void *` would let a caller pass the wrong context struct type unnoticed. The header deliberately departs from the C standard's view of `void *` compatibility and puts the one cast inside the macro wrappers, so callers and walkers keep their real types.
- **Evidence:**
  - `src/include/nodes/nodeFuncs.h:143-152`: the stated rationale, "Changing the callbacks' declarations to "void *" would create serious hazards of passing them the wrong context struct type"; `:154-176` `#define expression_tree_walker(n, w, c) expression_tree_walker_impl(n, (tree_walker_callback) (w), c)` and siblings; `:180-181` `planstate_tree_walker` likewise.
  - `src/backend/rewrite/rewriteManip.c:97-100` passes `contain_aggs_of_level_walker` and `&context` uncast, and `:104-105` declares it with `contain_aggs_of_level_context *context`; `src/backend/rewrite/rewriteHandler.c:301-302` the same for `acquireLocksOnSubLinks`.
  - `src/backend/optimizer/plan/setrefs.c:2458` `fix_scan_expr_walker(Node *node, fix_scan_expr_context *context)` and `:523` `flatten_rtes_walker(Node *node, flatten_rtes_walker_context *cxt)`, passed uncast at `:2466` and `:554`.
  - `src/backend/commands/explain.c:1190` `ExplainPreScanNode(PlanState *planstate, Bitmapset **rels_used)`, passed to `planstate_tree_walker` uncast at `:1248`.
  - A search of src/backend outside src/backend/nodes/ for `(tree_walker_callback)`, `(tree_mutator_callback)` or `planstate_tree_walker_callback)` casts finds none.
  - Exception: a walker that needs no context takes `void *context` and is passed NULL, e.g. `src/backend/rewrite/rewriteManip.c:229` `contain_windowfuncs_walker` and `src/backend/executor/execProcnode.c:759` `ExecShutdownNode_walker`.
  - Areas: B rewriter, F planner, G portals and utility (explain.c).
- **Check:** callers never write the callback cast themselves; walker definitions take `Foo_context *` (or another real type), not `void *`, unless they use no context. A violation is a walker declared `void *context` that immediately casts it to a struct.
- **Applies when:** C callbacks carry per-caller context types through a generic traversal.
- **Don't apply when:** the language has generics or closures.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PGQUERY-MAC-004: Define a helper macro for a repeated step inside the one function that uses it, right where it is needed.

- **Rationale:** the macro's scope matches its use, so it is not picked up elsewhere and its definition sits next to the code it shortens. A function-local macro can name the function's own locals and even `return`, which a helper function could not.
- **Evidence:**
  - `src/backend/rewrite/rowsecurity.c:823-826`: `QUAL_FOR_WCO(policy)` defined inside `add_with_check_options`, using its local `force_using`.
  - `src/backend/rewrite/rewriteHandler.c:2954`: `ALL_EVENTS` defined inside `relation_is_updatable`.
  - `src/backend/optimizer/util/pathnode.c:183-184`: `CONSIDER_PATH_STARTUP_COST(p)` defined inside `compare_path_costs_fuzzily` and `#undef`'d at its end (`:237`).
  - `src/backend/optimizer/util/pathnode.c:4103-4108`: `REPARAMETERIZE_CHILD_PATH(path)` inside `reparameterize_path_by_child`, a `do { } while(0)` body that uses the locals `root` and `child_rel` and may `return NULL`; `:4387-4397` `REJECT_IF_PATH_NOT_REPARAMETERIZABLE` in the same style inside `path_is_reparameterizable_by_child`.
  - The trailing `#undef` appears once (pathnode.c:237); the other function-local macros are left defined.
  - Local: areas B rewriter and F planner; a scan of the executor, parser and portal files finds no function-local macros.
- **Check:** a macro used by one function and touching its locals is defined within that function body, statement macros use `do { } while (0)`, and arguments are parenthesised. A violation is a file-scope macro used by one function that captures that function's locals.
- **Applies when:** per-case repetition touches local state or needs an early return.
- **Don't apply when:** a static inline function would do (no captured locals, no control flow), or the macro is used by several functions.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

### PGQUERY-MAC-005: Hide the interpreter's dispatch mechanism behind a small macro set (`EEO_SWITCH`, `EEO_CASE`, `EEO_DISPATCH`, `EEO_OPCODE`, `EEO_NEXT`, `EEO_JUMP`) defined once per mechanism, so each opcode body is written once.

- **Rationale:** the same opcode bodies compile either as a portable switch or as a computed-goto table, and readers see one implementation per opcode whichever mechanism is chosen.
- **Evidence:**
  - `src/backend/executor/execExprInterp.c:95-102`: a comment listing each macro's job.
  - `src/backend/executor/execExprInterp.c:119-122`: the computed-goto definitions; `:126-129` the switch definitions.
  - `src/backend/executor/execExprInterp.c:133-143`: `EEO_NEXT` and `EEO_JUMP` as `do { ... } while (0)`.
  - `src/backend/executor/execExprInterp.c:630`: `EEO_SWITCH()` followed by `EEO_CASE(...)` blocks.
  - The remaining `#if defined(EEO_USE_COMPUTED_GOTO)` blocks sit in the interpreter's setup (`:483` the dispatch table, `:626` the first dispatch), not in opcode bodies.
  - Local: one area (D expression evaluation).
- **Check:** where code supports two dispatch strategies, the strategy appears only in macro definitions and setup code, not in `#if` blocks inside the per-opcode bodies.
- **Applies when:** a hot loop must build under several compiler capabilities.
- **Don't apply when:** only one strategy is supported.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### PGQUERY-MAC-006: Instantiate a type-specialised container by defining the `SH_*` parameters and including `lib/simplehash.h`, with a DECLARE instantiation where the types must be visible and a DEFINE instantiation where the code is generated.

- **Rationale:** type-specialised hash tables avoid void-pointer indirection and generic callbacks in hot lookups, while the container logic lives in one place.
- **Evidence:**
  - `src/backend/executor/execGrouping.c:33-48`: `SH_PREFIX tuplehash` through `SH_DEFINE`, noting the interface is "*also* declared in execnodes.h"; `src/include/nodes/execnodes.h:875-880` the matching `SH_DECLARE`.
  - `src/backend/executor/execExprInterp.c:212-217`: `SH_DECLARE` for `saophash`; `:236-246` the matching `SH_DEFINE` with the same prefix, element and key types.
  - Local: one area (D expression evaluation; the execnodes.h declaration exists for execGrouping.c).
- **Check:** generic containers are instantiated through the template header, not written again per type; DECLARE and DEFINE use identical prefix, key and element parameters.
- **Applies when:** C code needs type-specialised containers.
- **Don't apply when:** the language has generics, or a void-pointer container is fast enough.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

### PGQUERY-MAC-007: Define a node's state-machine states and tuning constants as file-local upper-case `#define`s under a comment, with the states prefixed by the node's name and every macro argument parenthesised.

- **Rationale:** the constants are private to one node, so they stay out of headers; the prefix keeps one node's states from colliding with another's; parenthesised arguments keep predicates such as `HJ_FILL_OUTER(hjstate)` safe as expressions.
- **Evidence:**
  - `src/backend/executor/nodeMergejoin.c:104-117`: "States of the ExecMergeJoin state machine", `EXEC_MJ_INITIALIZE_OUTER` to `EXEC_MJ_ENDINNER`; `:153-154` `MarkInnerTuple(innerTupleSlot, mergestate)` with parenthesised arguments.
  - `src/backend/executor/nodeHashjoin.c:179-194`: `HJ_BUILD_HASHTABLE` to `HJ_NEED_NEW_BATCH`, and `HJ_FILL_OUTER(hjstate) ((hjstate)->hj_NullInnerTupleSlot != NULL)`, each predicate commented.
  - `src/backend/executor/nodeAgg.c:281-322`: `HASHAGG_PARTITION_FACTOR` and the other `HASHAGG_*` tuning constants, each block commented.
  - Exception: tuning constants are not always prefixed or commented: `src/backend/executor/nodeHash.c:679-680` `NTUP_PER_BUCKET` (commented, unprefixed), `src/backend/executor/nodeAppend.c:86-87` `INVALID_SUBPLAN_INDEX`, `EVENT_BUFFER_SIZE` (neither).
  - Local: one area (E executor nodes).
- **Check:** constants used by one module are defined in that module, upper case, under a comment; state-machine states carry the node prefix; function-like macros parenthesise each argument use. A violation is a bare magic number in the code, or a macro argument used unparenthesised.
- **Applies when:** C modules have private constants, state machines and simple predicates.
- **Don't apply when:** the language has scoped constants and inline functions.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

## PRT: Portability and configuration

### PGQUERY-PRT-001: Mark every variable exported from a header `PGDLLIMPORT`, express compiler attributes and hints only through the project's wrappers (`pg_noreturn`, `pg_always_inline`, `pg_fallthrough`, `pg_assume`, `PG_USED_FOR_ASSERTS_ONLY`), and fence backend-only inline code in headers that frontend programs include with `#ifndef FRONTEND`.

- **Rationale:** extensions are loaded as shared libraries and must be able to see core variables (hooks, settings, slot-ops tables) on every platform, so all exported variables are marked, not just the ones someone asked for. The wrappers expand to the right attribute on each supported compiler and to nothing elsewhere, so pipeline code asks for inlining, no-return, fall-through or assumptions without `#ifdef`s. Headers shared with client programs must not drag in backend-only code.
- **Evidence:**
  - A search of the area headers (`src/include/parser/`, `rewrite/`, `executor/`, `optimizer/`, the tcop headers `pquery.h`, `utility.h`, `dest.h`, `tcopprot.h` and `commands/explain.h`, `prepare.h`, `portalcmds.h`, plus execnodes.h and pathnodes.h) finds 97 single-line `extern` data declarations, all `extern PGDLLIMPORT`, and none without.
  - `src/include/parser/analyze.h:25` `post_parse_analyze_hook`; `src/include/parser/parser.h:56` `backslash_quote`; `src/include/parser/scanner.h:130` `ScanKeywordTokens[]`; `src/include/parser/parse_expr.h:19` `Transform_null_equals`.
  - `src/include/executor/executor.h:78`, `:84`, `:88`, `:92`, `:98`: the five executor hooks; `src/include/executor/tuptable.h:248-251` the `TTSOps*` tables; `src/include/executor/instrument.h:128-129` `pgBufferUsage`, `pgWalUsage`.
  - `src/include/optimizer/planner.h:33`, `:41`, `:47`, `:55`: the planner hooks; `src/include/optimizer/paths.h:23-26` and `src/include/optimizer/planmain.h:68-69`: planner settings.
  - `src/include/parser/scanner.h:145` `pg_noreturn extern void scanner_yyerror`; `src/include/parser/parse_relation.h:115-116` `errorMissingRTE`, `errorMissingColumn`.
  - `src/backend/executor/nodeSeqscan.c:51`, `:98` `static pg_always_inline`; `:143-148` `pg_assume(pstate->qual != NULL)` with the reason in a comment; `src/backend/executor/nodeHashjoin.c:226` `static pg_always_inline`; `:436`, `:550` `pg_fallthrough;`; `src/backend/executor/nodeLimit.c:71`, `:218`; `src/backend/executor/nodeMaterial.c:73` `int ptrno PG_USED_FOR_ASSERTS_ONLY;` used only in the Assert at `:77`.
  - `src/backend/optimizer/plan/planner.c:3696` `pg_fallthrough;`; `src/backend/optimizer/util/pathnode.c:2311-2312` and `src/backend/optimizer/plan/createplan.c:3897` `PG_USED_FOR_ASSERTS_ONLY`; `src/backend/executor/execExprInterp.c:2071` the same; `src/backend/tcop/utility.c:2021` and `src/backend/commands/explain.c:2022` `pg_fallthrough;`.
  - A search of the in-scope source files and headers for `__attribute__`, `__builtin_` and `#pragma` finds none; `src/include/c.h:157-161`, `:188-190`, `:303-311` show the wrappers mapping to each compiler's form.
  - `src/include/executor/executor.h:165`, `:224`, `:320`, `:399` (10 such fences in the header) and `src/include/executor/tuptable.h:369`: `#ifndef FRONTEND` around the static inline functions; the planner and tcop headers, which frontend code does not include, have no such fence.
  - Areas: A parser, B rewriter (`rowsecurity.h`), C executor framework, D expression evaluation, E executor nodes, F planner, G portals and utility.
- **Check:** grep the headers for `extern` data declarations without `PGDLLIMPORT`; grep pipeline code for raw `__attribute__`, `__builtin_` or `#pragma`; in a header that frontend code includes, inline functions using backend APIs sit inside `#ifndef FRONTEND`. Any hit is a violation.
- **Applies when:** a server loads extensions as shared libraries, builds on several compilers, and shares headers with client tools.
- **Don't apply when:** one statically linked binary built by one toolchain.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGQUERY-PRT-002: Use a compiler extension (computed goto) only behind a configure symbol, mapped to a file-local symbol that can be switched off for testing, with a standard-C fallback that keeps the compiler's missing-case warnings.

- **Rationale:** computed goto gives better branch prediction, but not every compiler has it. The fallback switch is plain C, and its exhaustiveness warnings catch an opcode added without an implementation; the local symbol lets a developer force the portable path in one file.
- **Evidence:**
  - `src/backend/executor/execExprInterp.c:16-28`: the trade-off between switch threading (plain C, "allowing the compiler to warn if implementation of a specific opcode has been forgotten") and direct threading through gcc's labels-as-values.
  - `src/backend/executor/execExprInterp.c:86-92`: `EEO_USE_COMPUTED_GOTO` derived from `HAVE_COMPUTED_GOTO` "so that it's easy to adjust locally in this file for development and testing".
  - `src/backend/executor/execExprInterp.c:481-484`: the dispatch table exists only `#if defined(EEO_USE_COMPUTED_GOTO)`, and must stay in the order of enum ExprEvalOp.
  - Local: one area (D expression evaluation).
- **Check:** non-standard compiler features appear only under a configure-detected macro, with a portable branch that still builds and keeps its compiler checks. A violation is an unguarded extension, or a fallback that drops a check the extension path relies on.
- **Applies when:** optimising with non-portable compiler features.
- **Don't apply when:** the codebase targets one compiler only.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

## INV: Invariants and assertions

### PGQUERY-INV-001: Open functions with `Assert`s of the state and arguments they depend on (including node kinds they do not handle and a repeated call), close phases with `Assert`s on the state they leave, and in hot paths assert what setup or compile time guaranteed instead of testing it.

- **Rationale:** pipeline functions depend on callers having set up context fields, on call order (Start, Run, Finish, End; Open once, Close once), and on decisions earlier code made on their behalf. Assertions document those contracts in code and catch misuse in assert-enabled builds, which the regression suite runs under, at no release cost.
- **Evidence:**
  - `src/backend/parser/analyze.c:128` `Assert(sourceText != NULL)`; `src/backend/parser/parse_target.c:127-128` no leftover multiassign items; `:1531-1533` "Check my caller didn't mess up"; `src/backend/parser/parse_relation.c:1620` the relation is already locked; `src/backend/parser/parse_expr.c:126`.
  - `src/backend/rewrite/rewriteManip.c:457-461` and `:1053-1059` `Assert(!IsA(node, PlanRowMark))` and similar for planner-only node kinds a walker does not handle; `src/backend/rewrite/rowsecurity.c:116`, `:267`; `src/backend/rewrite/rewriteHandler.c:4696-4697`; `src/backend/rewrite/rewriteDefine.c:500` an argument combination.
  - `src/backend/executor/execMain.c:148-153` queryDesc not yet started, snapshot active; `:439-440` "run once and only once"; `:503-508` Finish must precede End; `src/backend/executor/execIndexing.c:186-187` and `:253-254` "This Assert will fail if ExecOpenIndices [ExecCloseIndices] is called twice"; `src/include/executor/tuptable.h:546-549` `ExecCopySlot` preconditions.
  - `src/backend/executor/execExprInterp.c:693-699` "let's have an Assert to check that that did happen"; `:2697-2702` verifies that omitting the FETCHSOME step was right; `:257-260` the program ends in a DONE step; `src/backend/executor/execSRF.c:903-907` "Any previous result must have been released".
  - `src/backend/executor/nodeSeqscan.c:224-229` no child plans; `src/backend/executor/nodeHash.c:435` no qual and `:507-509` nbuckets a power of two; `src/backend/executor/nodeNestloop.c:136-139` each nest param an `OUTER_VAR`.
  - `src/backend/optimizer/plan/planmain.c:71-76` "These initial Asserts check that the state at entry is not too complex"; `src/backend/optimizer/plan/createplan.c:347-348`; `src/backend/optimizer/path/allpaths.c:652-662` three entry Asserts, each with its reason; `src/backend/optimizer/plan/planner.c:648-653` before `set_plan_references`; `src/backend/optimizer/path/allpaths.c:226` and `src/backend/optimizer/plan/setrefs.c:473` `/* sanity check on array */`.
  - `src/backend/tcop/pquery.c:444-445` portal valid and `PORTAL_DEFINED`; `:879-880` "Caller messed up if ..."; `src/backend/tcop/utility.c:510-513`; `src/backend/commands/portalcmds.c:281-282`; `src/backend/commands/explain.c:240` `Assert(es->indent == 0)` after output.
  - Search, `Assert(` in the in-scope files: A 158 (10 of 12 files), B 62 (5/6), C 160 (11/11), D 155 (4/4), E 192 (15/15), F 287 (6/6), G 60 (5/6).
  - Areas reached: A, B, C, D, E, F, G.
- **Check:** functions with non-obvious preconditions begin with Asserts naming them, with a comment where the reason is not obvious; init/cleanup pairs assert they are not repeated; walkers assert the absence of node kinds they skip; hot paths assert, rather than test, what their own setup established. A violation is a precondition stated only in a comment, an Assert with side effects, or an Assert guarding a condition user input can trigger (that needs a real error, PGQUERY-INV-002).
- **Applies when:** the build has an assertion mode and the test suite routinely runs in it.
- **Don't apply when:** the condition comes from untrusted input or can be violated by data outside the module's control.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-INV-002: Keep in release builds, as `elog(ERROR)` or `ereport`, any check whose failure would silently corrupt data or give wrong answers, and recheck at run time the semantic promises of earlier stages (types the plan was built for, limits, input order, legality) instead of trusting them; leave plan-shape assumptions to `Assert`.

- **Rationale:** some bugs (a wrong slot type, a pruned relation opened, unsorted merge input, a Var with no referent) give wrong results rather than crashes, and cached plans can outlive the catalog they were built against or reach the executor through hooks and extensions. A cheap check that always runs turns these into clean errors. Plan-shape properties produced by trusted code are only asserted, since checking them in production would cost time for nothing.
- **Evidence:**
  - `src/backend/executor/execTuples.c:1682-1683` `if (unlikely(!TTS_IS_HEAPTUPLE(slot))) elog(ERROR, ...)`; `src/backend/executor/execUtils.c:857-858` "trying to open a pruned relation"; `src/backend/executor/instrument.c:57-58`, `:83-84`, `:210-211` "InstrStart called twice in a row" and similar; `src/backend/executor/execIndexing.c:846-848` "should not happen" self-tuple check kept as `elog`.
  - `src/backend/executor/execMain.c:1048-1052` "Generally the parser and/or planner should have noticed any such mistake already, but let's make sure" (CheckValidResultRel), `:1186-1190` the same for rowmarks; `src/backend/executor/execCurrent.c:276-283` "safety check in case hook did something unexpected" raises `ERRCODE_DATATYPE_MISMATCH`. By contrast `src/backend/executor/execUtils.c:652-654` "if these Asserts fail, planner messed up" and `src/backend/executor/execProcnode.c:407-408` assert plan shape.
  - `src/backend/executor/execExprInterp.c:2388-2395` `CheckVarSlotCompatibility`: "Ideally the plan will get invalidated and not re-used, but just in case, we keep these defenses"; `src/backend/executor/execExpr.c:1550-1557` "Be paranoid about the plan and the current type definition having gotten out of sync"; `src/backend/executor/execExprInterp.c:3099-3106` hook-supplied parameter type checked; `src/backend/executor/execExpr.c:2720-2732` nargs rechecked against `FUNC_MAX_ARGS` ("parser should check sooner"); `:1148-1157` nested window functions "should have been caught earlier, but we defend against it here anyway"; `:1095-1096` "planner messed up".
  - `src/backend/executor/nodeMergejoin.c:903-904` and `:1146-1147` "mergejoin input data is out of order"; `:1568-1576` "This should have been caught by planner"; `src/backend/executor/nodeLockRows.c:131-136` "this should have been checked already, but let's be safe"; `src/backend/executor/nodeSubplan.c:861-867` "This check can fail if the planner mistakenly puts a parallel-unsafe subplan ..."; `src/backend/executor/nodeIndexscan.c:852-864` explains an assumption about callers, then "Verify the claim above" with an `elog`; `src/backend/executor/nodeLimit.c:206-211` "there should be one!" then `elog`.
  - `src/backend/optimizer/plan/planmain.c:379-382` "Check that we got at least one usable path"; `src/backend/optimizer/util/pathnode.c:278-279` empty pathlist; `src/backend/optimizer/plan/setrefs.c:3033-3055` "Verify that we kept all the nullingrels machinations straight" then `elog` "wrong varnullingrels"; `:3331-3332` "variable not found in subplan target lists"; `src/backend/optimizer/plan/createplan.c:376-378` all NestLoopParams assigned.
  - Areas reached: C, D, E, F.
- **Check:** for each invariant, ask whether a violation could give wrong results silently or comes from a stage, cache, hook or caller outside the module; if so it must not be Assert-only. Assumptions stated in comments about callers ("we assume no caller ...") are followed by a runtime check. A violation is a correctness-critical invariant behind `Assert` only, or a merge, lookup or column fetch that silently produces garbage if an upstream guarantee breaks.
- **Applies when:** release builds have assertions off, stages are developed separately, compiled artefacts are cached, and the check is cheap relative to the work.
- **Don't apply when:** the check would cost as much as the work on a hot path (use an assert-only check, PGQUERY-INV-003), or the condition is purely internal to the module.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-INV-003: Compile verification that exists only for debugging under `USE_ASSERT_CHECKING`, preferably inside a checking function whose body vanishes so call sites stay unconditional, and mark variables used only in Asserts `PG_USED_FOR_ASSERTS_ONLY`.

- **Rationale:** checks that walk whole structures or keep scanning after the answer is known are worth running in test builds but too costly for production; putting the `#ifdef` inside the checking function keeps hot call sites identical in all builds, and the marker keeps release builds free of unused-variable warnings.
- **Evidence:**
  - `src/backend/rewrite/rewriteHandler.c:4749-4756` `QueryRewrite` keeps scanning the results to assert there is exactly one original query, breaking early only `#ifndef USE_ASSERT_CHECKING`.
  - `src/backend/executor/execMain.c:599-628` verifies the rteperminfos-to-rangetable mapping only in assert builds; `src/backend/executor/execCurrent.c:221-231` fetches and checks tableoid only in assert builds; `src/include/executor/executor.h:429-433` `PG_USED_FOR_ASSERTS_ONLY Datum retDatum;` then `Assert(retDatum == (Datum) 0)`.
  - `src/backend/executor/execExprInterp.c:2442-2450` `CheckOpSlotCompatibility` body wrapped in `#ifdef USE_ASSERT_CHECKING`, called unconditionally from `EEOP_INNER_FETCHSOME` at `:646` and from a fast path at `:2561`.
  - `src/backend/executor/nodeMaterial.c:73-77` `int ptrno PG_USED_FOR_ASSERTS_ONLY;` then `Assert(ptrno == 1)`.
  - `src/backend/optimizer/util/pathnode.c:2311-2312` and `src/backend/optimizer/plan/createplan.c:3897-3901` assert-only variables so marked.
  - Areas reached: B, C, D, E, F.
- **Check:** loops or lookups whose only purpose is verification sit in an assert-only block or an assert-only function body; every variable read only by Asserts carries `PG_USED_FOR_ASSERTS_ONLY`. A violation is a verification loop compiled into release code, `#ifdef` blocks repeated at each hot call site, or an unused-variable warning in release builds.
- **Applies when:** the project has a debug-build symbol and tests run in that build.
- **Don't apply when:** the check guards against data corruption or wrong answers (PGQUERY-INV-002).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGQUERY-INV-004: Switch over a small closed enum owned by the same subsystem by listing every value with no `default:`, so the compiler warns when a value is added, saying so in a comment and following the switch with `pg_unreachable()` or a fallback where control can reach the end.

- **Rationale:** `ParseExprKind` and `CommandDest` grow over time; with no default, every switch that must consider the new value produces a compiler warning instead of silently taking a fallback. No-op values are listed rather than defaulted so they are seen when the enum changes.
- **Evidence:**
  - `src/backend/parser/parse_expr.c:590-595` "There is intentionally no default: case here, so that the compiler will warn if we add a new ParseExprKind", repeated at `:1876-1879` and `:3235-3238`, and at `src/backend/parser/parse_func.c:2846-2850`; `src/backend/parser/parse_expr.c:535-536` `case EXPR_KIND_NONE: Assert(false); /* can't happen */`.
  - `src/backend/parser/parse_target.c:355` and `:1582` switches over `RTEKind` listing the values with no default.
  - `src/backend/tcop/dest.c:120-161` all `CommandDest` values, then `/* should never get here */ pg_unreachable();`; `:176-201` and `:232-253` list the no-op destinations explicitly.
  - `src/backend/tcop/utility.c:371-388` every `TransactionStmtKind` case, then an `elog` after the switch.
  - Elsewhere in the pipeline the same kind of enum is switched with a default that raises an internal error (PGQUERY-ERR-002), e.g. `src/backend/executor/nodeNestloop.c:338-340` for `JoinType` and `src/backend/optimizer/path/allpaths.c:504` for `RTEKind`.
  - Local: parser and tcop.
- **Check:** in these subsystems, switches over project enums used for dispatch list every member, no-op members included, and have no default; the comment says why. A violation is `default: break;` hiding unlisted values.
- **Applies when:** the compiler warns on unhandled enum values and the enum is extended over time.
- **Don't apply when:** the switch is over an open set such as node tags, or values may come from outside the subsystem; then a default with an internal error is right (PGQUERY-ERR-002).
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-INV-005: Make the build enforce the grammar's shape: bison `%expect 0` for zero conflicts, and a flex scanner that must never back up, checked automatically.

- **Rationale:** an unnoticed shift/reduce conflict changes how SQL parses; scanner backup costs several percent of raw parse speed. Making both a build failure keeps them from creeping in. Multi-token lookahead cases are pushed into a token filter so the grammar stays LALR(1).
- **Evidence:**
  - `src/backend/parser/gram.y:216` `%expect 0`.
  - `src/backend/parser/scan.l:12-22` the scanner must never back up, verified with flex `-b` and `lex.backup`, "this check is made automatically by the Makefile".
  - `src/backend/parser/Makefile:61` `scan.c: FLEX_NO_BACKUP=yes`; `src/backend/parser/meson.build:33` flex run with `--no-backup`.
  - `src/backend/parser/parser.c:92-94` the lookahead filter exists "to keep the grammar LALR(1)".
  - Local: parser only.
- **Check:** the grammar declares its expected conflict count (zero) and the build fails on more; scanner generation runs with a no-backup check in every build system.
- **Applies when:** a hand-maintained grammar is fed to a parser generator.
- **Don't apply when:** the parser is hand-written recursive descent.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGQUERY-INV-006: Keep a query's summary flags (`hasSubLinks`, `hasRowSecurity`, `hasRecursive`, `hasModifyingCTE`, `hasTargetSRFs`) in step with its contents whenever code adds to it or merges another query into it.

- **Rationale:** later stages trust these flags to skip whole-tree searches and to drive replanning; a stale flag means a missed sublink or a missed row-security invalidation, which is a correctness or security bug.
- **Evidence:**
  - `src/backend/parser/parse_expr.c:1889` `pstate->p_hasSubLinks = true` when a SubLink is transformed; `src/backend/parser/parse_func.c:2766` `p_hasTargetSRFs`; copied into the Query at `src/backend/parser/analyze.c:629` (7 such assignments in `analyze.c`).
  - `src/backend/rewrite/rewriteManip.c:1219-1224` AddQual sets `hasSubLinks` for the added qual; `:1486-1493` an inserted SubLink is recorded or raises "has noplace to record it".
  - `src/backend/rewrite/rewriteHandler.c:507` and `:600-602` merge `hasRowSecurity`, `hasRecursive`, `hasModifyingCTE` ("don't forget about the associated flags"); `:2094`, `:2214`, `:2235`, `:2343-2346` propagate `hasRowSecurity`/`hasSubLinks` up from subqueries, CTEs, sublinks and policies.
  - `src/backend/rewrite/rowsecurity.c:93-95` the policy function reports `hasRowSecurity` and `hasSubLinks` for the caller to merge.
  - Local: parser and rewriter (A, B).
- **Check:** any code that splices expressions, CTEs or subqueries into a query also ORs the corresponding flag into it. A violation is adding a qual containing a SubLink without setting `hasSubLinks`.
- **Applies when:** a tree caches derived summary flags.
- **Don't apply when:** summaries are always recomputed on demand.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-INV-007: Where a decision gates a safety property, make the default the safe answer (deny, take a snapshot, treat as read/write, not parallel-safe) and enumerate only the cases that may skip it.

- **Rationale:** a missing policy must never mean open access, and a newly added statement type or relation kind gets the conservative treatment until someone deliberately exempts it. Mistakes then cost performance, not correctness or security.
- **Evidence:**
  - `src/backend/rewrite/rowsecurity.c:703-709` "If there are no policies controlling access to the table, then all access is prohibited --- i.e., an implicit default-deny policy is used"; `:784-792` adds an always-false security qual; `:907-922` adds an always-false WithCheckOption.
  - `src/test/modules/test_rls_hooks/test_rls_hooks.c:106-109` documents that a permissive policy must exist or the default-deny applies.
  - `src/backend/optimizer/path/allpaths.c:652-656` `consider_parallel` starts false and the function "can just return if it becomes clear that we can't safely set it"; every doubtful case returns, and `:820` sets it true only at the end.
  - `src/backend/tcop/pquery.c:1724-1749` "the default presumption about new ones should be that they do too. Hence, enumerate those that do not need one"; `src/backend/tcop/utility.c:112-114` "For now, treat all utility commands as read/write"; `src/backend/tcop/utility.c:392-395` the read-only classifier errors on an unknown statement, forcing each new one to be classified.
  - Areas reached: B, F, G.
- **Check:** classifiers and filters that gate a safety property either default to the restrictive answer or refuse unknown cases; restrictive rules only narrow an existing grant. A violation is an allow-by-default ("assume safe unless listed"), or an empty policy list yielding no filter.
- **Applies when:** the set of cases grows over time and mistakes are costly in one direction.
- **Don't apply when:** both directions are equally harmful, or the feature is opt-in filtering with no safety meaning.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-INV-008: Keep a table that mirrors an enum in sync by a comment at both ends, a terminating sentinel member, and a static assertion on the table length.

- **Rationale:** the computed-goto table is indexed by opcode, so a missing or misplaced entry would jump to the wrong code. The assertion catches length drift at compile time; the comments point maintainers at the ordering rule.
- **Evidence:**
  - `src/include/executor/execExpr.h:63-64` "The order of entries needs to be kept in sync with the dispatch_table[] array".
  - `src/include/executor/execExpr.h:295-296` `EEOP_LAST`, "non-existent operation, used e.g. to check array lengths".
  - `src/backend/executor/execExprInterp.c:481` "This array has to be in the same order as enum ExprEvalOp."
  - `src/backend/executor/execExprInterp.c:608-609` `StaticAssertDecl(lengthof(dispatch_table) == EEOP_LAST + 1, ...)`.
  - Search: these are the only enum-length static assertions in the in-scope files and headers.
  - Local: expression evaluation only.
- **Check:** every array indexed by an enum has a length assertion against a sentinel, and the enum's definition names the arrays that depend on its order.
- **Applies when:** parallel tables are indexed by enum values.
- **Don't apply when:** the table uses designated initialisers (`[EEOP_X] = ...`) that make order irrelevant; keep the length check even then.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-INV-009: Validate schema assumptions once per compiled expression, on its first evaluation, through a checking entry point that runs the checks and then replaces itself with the real evaluator.

- **Rationale:** type and dropped-column checks are needed once per plan execution, not per row, and cannot run at compile time because the slots are not known yet. A self-replacing function pointer gives check-once semantics with no flag test on the hot path.
- **Evidence:**
  - `src/backend/executor/execExprInterp.c:270-276` "setting up a callback that does checking on the first call, which then sets the evalfunc callback to the actual method of execution".
  - `src/backend/executor/execExprInterp.c:2297-2309` `ExecInterpExprStillValid` runs `CheckExprStillValid`, then swaps `state->evalfunc`.
  - `src/backend/executor/execExprInterp.c:2393-2395` "Fortunately it's sufficient to check once on the first time through."
  - Local: expression evaluation only.
- **Check:** per-plan validation is not repeated per row; it runs at setup, or on first use through a mechanism that leaves no per-call test behind.
- **Applies when:** a check is invariant for the lifetime of a compiled object but cannot be done at compile time.
- **Don't apply when:** the check can simply be done at compile time.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-INV-010: Mark a compiled expression with the evaluator it was built for (`EEO_FLAG_IS_QUAL`), and have each evaluator assert that the mark is set or absent as it requires.

- **Rationale:** `ExecQual` and `ExecCheck` treat NULL results oppositely; running a program built for one through the other gives silently wrong results, which the assertion catches.
- **Evidence:**
  - `src/backend/executor/execExpr.c:246-247` "mark expression as to be used with ExecQual()".
  - `src/backend/executor/execExpr.c:881-882` ExecCheck: `Assert(!(state->flags & EEO_FLAG_IS_QUAL))`.
  - `src/include/executor/executor.h:536-537` ExecQual: `Assert(state->flags & EEO_FLAG_IS_QUAL)`.
  - `src/backend/executor/execExpr.c:4513` `ExecBuildGroupingEqual` sets `EEO_FLAG_IS_QUAL` because it is evaluated with ExecQual.
  - Local: expression evaluation only.
- **Check:** where compiled objects of one type have incompatible evaluation modes, the builder records the mode and each evaluator asserts it.
- **Applies when:** one type serves several semantically different evaluators.
- **Don't apply when:** the type system can separate the modes (distinct types).
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## CTL: Function shape and control flow

### PGQUERY-CTL-001: Dispatch on a node's type with one `switch (nodeTag(x))` per operation, one case per type that casts to the concrete type in the call, cases grouped under category comments, types needing no action listed explicitly, and a `default` that raises "unrecognized node type".

- **Rationale:** one switch per operation is the central list of node types it supports and is easy to audit against `NodeTag`; the default turns a forgotten new node type into an immediate internal error rather than silent mishandling.
- **Evidence:**
  - `src/backend/parser/parse_expr.c:148` (transformExprRecurse switch) with the default at `:375-377`; `src/backend/parser/analyze.c:361` (transformStmt); `src/backend/parser/parse_node.c:370` (make_const) with the default at `:465-466`; `src/backend/parser/parse_target.c:1760` (FigureColnameInternal).
  - `src/backend/executor/execProcnode.c:161-389`: "control nodes", "scan nodes", "join nodes", "materialization nodes" groups, each case `result = (PlanState *) ExecInitX((X *) node, ...)`, default at `:385-388`; `:734-738` types with nothing to clean up listed under a comment; `src/backend/executor/execAmi.c:139-312`: the same shape for rescan.
  - `src/backend/executor/execExpr.c:932-933`: "cases should be ordered as they are in enum NodeTag", default at `:2664-2666`.
  - `src/backend/optimizer/plan/setrefs.c:658-1358` (`switch (nodeTag(plan))`, default at `:1355-1357`); `src/backend/optimizer/plan/createplan.c:401-545` (on `best_path->pathtype`); `src/backend/optimizer/path/allpaths.c:437`, `:504` (on `rtekind`, default "unexpected rtekind").
  - `src/backend/tcop/utility.c:131`, `:594` and six more `switch (nodeTag(parsetree))` dispatchers; `src/backend/commands/explain.c:1194`, `:1389` (`switch (nodeTag(plan))`).
  - Exception: `src/backend/parser/parse_clause.c:1063-1627` dispatches FROM items with an `IsA` if-chain ending in the same `elog`; short `IsA` chains are used where only a handful of types matter.
  - Areas reached: A, C, D, F, G.
- **Check:** full type dispatch is a switch on the tag with explicit cases; the default raises an internal error naming the tag; types needing no action are listed, not absorbed by the default. Violation: a default that silently breaks or returns.
- **Applies when:** code dispatches over a large, growing set of tagged node types.
- **Don't apply when:** the set is closed and the language checks matches for exhaustiveness, or the types are open-ended plug-ins (use method tables).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGQUERY-CTL-002: When nested work needs a different value in a shared context field, save the field in a local (`sv_*`, `save_*`), set it, do the work, and restore it before returning; fields only one module writes are labelled as that module's workspace and initialised at its entry.

- **Rationale:** ParseState, the expression compiler's ExprState and PlannerInfo are shared mutable context threaded through recursion; save and restore scopes a change to the sub-step without copying the whole state or adding globals, and keeps outer sibling work correct.
- **Evidence:**
  - `src/backend/parser/parse_expr.c:125-132`: "Save and restore identity of expression type we're parsing" around `transformExprRecurse`; `src/backend/parser/parse_target.c:477-478` and `:600` (the same in transformAssignedExpr); `src/backend/parser/parse_clause.c:382-388` (`p_namespace`); `src/backend/parser/analyze.c:2800-2801` and `:2829-2830` (`p_next_resno` and namespace length).
  - `src/backend/rewrite/rewriteManip.c:1529-1538`: `sublevels_up` and `inserted_sublink` saved, changed and restored around a subquery.
  - `src/backend/executor/execExpr.c:1587-1597`: FieldStore saves, sets and restores `innermost_caseval`/`innermost_casenull` around `ExecInitExprRec`; `:1840-1843` CaseExpr the same; `:4965-4969` JsonExpr saves, overrides and restores `state->escontext`.
  - `src/include/nodes/pathnodes.h:676-691`: "These fields are workspace for createplan.c" and "workspace for setrefs.c"; `src/backend/optimizer/plan/createplan.c:350-352` initialises the workspace, `:376-377` errors at exit if `curOuterParams` is not empty; `:4231`, `:4270` save and restore `curOuterRels` around the inner side of a nestloop.
  - Areas reached: A, B, D, F.
- **Check:** every temporary write to a shared context field is paired with a restore on the normal path in the same function; module workspace fields are commented as such and set at the module's entry point. Violations: a field left changed after return, or stale workspace from an earlier call.
- **Applies when:** a mutable context object is threaded through recursive processing.
- **Don't apply when:** context is immutable or passed as an explicit argument per call.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-CTL-003: Shape a tree walker as: return early on NULL, handle the node types it cares about (each block either returning or commenting that it falls through to the children), and hand all other recursion to the shared `*_tree_walker` or `*_tree_mutator`; recursion into a subquery adjusts the context, calls `query_tree_walker`, and restores it.

- **Rationale:** stated as the template in nodeFuncs.c. The generic walker knows every node type's children, so callbacks add only their special cases and cannot forget a child field as node types are added; the fixed order makes it obvious which types are special and whether their children are still visited.
- **Evidence:**
  - `src/backend/nodes/nodeFuncs.c:2028-2044`, `:2079-2086` (generic walker, cited for its stated template, including the Query branch).
  - `src/backend/rewrite/rewriteManip.c:107-120`: NULL test, `IsA` blocks marked "else fall through to examine argument", generic walker last; `:463-474` `sublevels_up++`, `query_tree_walker`, `sublevels_up--`; `src/backend/rewrite/rewriteHandler.c:311-328`: "Fall through to process lefthand args of SubLink" and "Do NOT recurse into Query nodes" with the reason.
  - `src/backend/executor/execIndexing.c:1158-1180` (`index_expression_changed_walker`); `src/backend/executor/execProcnode.c:759-809`: `ExecShutdownNode_walker` recurses through `planstate_tree_walker` before its own switch, because children must be shut down first.
  - `src/backend/optimizer/plan/setrefs.c:2393-2454`: `fix_scan_expr_mutator` starts `if (node == NULL) return NULL;` and ends `return expression_tree_mutator(...)`; `src/backend/optimizer/plan/planner.c:1666-1712` (`preprocess_subquery_phvs_walker`, with the Query branch); `src/backend/optimizer/plan/createplan.c:4956-5010` (`replace_nestloop_params_mutator`).
  - `src/backend/parser/parse_expr.c:4809-4832`: `ValidJsonBehaviorDefaultExpr` tests NULL first and recurses through `expression_tree_walker`.
  - Areas reached: A, B, C, F.
- **Check:** every callback handed to a generic walker starts with a NULL test and ends by calling the generic walker on itself (or calls it first, for a deliberate post-order pass); each special-cased block ends in `return` or a fall-through comment; context fields changed for a subquery are restored before returning. Violations: a callback walking children by hand for types the generic walker covers, a block silently falling through, or a depth counter not restored.
- **Applies when:** a large, growing set of node types with a shared generic traversal.
- **Don't apply when:** a visitor class or pattern matching is native to the language, or the traversal needs a non-standard order.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-CTL-004: Call `CHECK_FOR_INTERRUPTS()` in every loop or recursion that can run long, at a point where no inconsistent state is held, either directly or through a choke point every long path passes, and mark inner loops `/* allow this loop to be cancellable */`.

- **Rationale:** query cancel and shutdown are delivered by flag; a node may loop many times before it has a tuple to return (filtered rows, rebatching, filling hash tables), and the planner may run long, so without these checks a query could not be cancelled during that work.
- **Evidence:**
  - `src/include/executor/execScan.h:38`: in `ExecScanFetch`, hence once per scanned tuple for every scan node; `src/backend/executor/execProcnode.c:494` in `MultiExecProcNode`; `src/backend/executor/execPartition.c:303` once per partition-routing level.
  - `src/backend/executor/execSRF.c:220`: in the loop materialising a set-returning function's results.
  - `src/backend/executor/nodeSort.c:58`, `nodeLimit.c:48`, `nodeUnique.c:54`, `nodeResult.c:74`, `nodeMergejoin.c:611`: first statement of the per-tuple routine; `src/backend/executor/nodeHashjoin.c:264-270` "It's possible to iterate this loop many times before returning a tuple ... So let's check for interrupts each time through"; `nodeIndexscan.c:290-291`, `nodeHashjoin.c:730`, `:773`, `nodeHash.c:1185`, `:1669`, `:1754`: "allow this loop to be cancellable". Search: every in-scope node file except SeqScan (covered by `execScan.h`) contains the check.
  - `src/backend/optimizer/util/pathnode.c:466-470`: "This is a convenient place to check for query cancel --- no part of the planner goes very long without calling add_path()".
  - `src/backend/tcop/pquery.c:1217-1220`: once per statement of a multi-statement portal.
  - Areas reached: C, D, E, F, G.
- **Check:** each per-row, per-batch or per-level loop reaches the check directly or through a callee known to contain it. Violation: a loop over a whole input or hash table with no check on any path.
- **Applies when:** long-running server work must stay cancellable and cancellation is polled.
- **Don't apply when:** cancellation is delivered preemptively, the loop is provably short, or inside a critical section.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-CTL-005: Detect unbounded recursion through user-defined objects with an explicit list of active items: check membership before pushing, push, recurse, pop with `list_delete_last`, and report "infinite recursion detected in ... for relation \"%s\"".

- **Rationale:** views, rules and policies can reference each other cyclically; an explicit stack turns a would-be stack overflow into a clear user error naming the relation.
- **Evidence:**
  - `src/backend/rewrite/rewriteHandler.c:2177-2195`: `activeRIRs` for view rules: `list_member_oid` check, error, `lappend_oid`, recursion, `list_delete_last`.
  - `src/backend/rewrite/rewriteHandler.c:2283-2324`: the same for row-security policies containing sublinks ("infinite recursion detected in policy for relation").
  - `src/backend/rewrite/rewriteHandler.c:4392-4430`: `rewrite_events` for non-SELECT rules.
  - `src/test/regress/expected/rowsecurity.out:1705`: the expected "infinite recursion detected in policy for relation \"rec1\"".
  - Local: B, with G's regression test exercising it.
- **Check:** any recursion driven by catalog-defined references keeps an active set, errors on re-entry, and pops on the normal path after the recursive calls. Violation: recursion bounded only by stack depth.
- **Applies when:** expanding user-defined, possibly cyclic definitions.
- **Don't apply when:** the reference graph is acyclic by construction.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-CTL-006: Use `goto` only to jump back to a restart label at the top of a computation or forward to a shared continuation, error or cleanup label near the end.

- **Rationale:** a restart label is clearer than wrapping a long phase in a loop when one of several late steps can invalidate what was derived earlier, and a forward label replaces flag variables or duplicated tails in multi-exit code; both are easy to follow because they only reach labelled exits or the top.
- **Evidence:**
  - `src/backend/optimizer/plan/planmain.c:61-69`, `:78`, `:279-294`: "we must throw away all that derived information and recompute it from scratch, which we do by looping back to 'restart'. We cannot loop indefinitely, because ..."; `src/backend/optimizer/plan/planner.c:7326`, `:7340` `goto done;` to a cleanup label at `:7370`.
  - `src/backend/executor/execIndexing.c:900` `goto retry;` back to `:823` after waiting for a conflicting transaction; `src/backend/executor/execTuples.c:1179` forward to `done:` at `:1307`.
  - `src/backend/executor/execExprInterp.c:959` `goto strictfail;` out of the NULL-argument loop to the label at `:967` just before `EEO_NEXT()`; `:2282` `goto out_error;` to `pg_unreachable()` at `:2286`; `src/backend/executor/execSRF.c:197` forward to `no_function_result:` (`:417`) and `:705` back to `restart:` (`:542`).
  - `src/backend/executor/nodeIndexscan.c:292` back to `next_indextuple:` (`:268`) when a tuple fails recheck; `src/backend/executor/nodeLockRows.c:146` and four more back to `lnext:` (`:58`); `src/backend/executor/nodeHash.c:1889`, `:1910` back to `retry:` (`:1875`).
  - `src/backend/parser/parser.c:414` and six more forward to `invalid_pair:` (`:520`); `src/backend/parser/parse_type.c:746`, `:766` forward to `fail:` (`:770`).
  - Search: these are all the `goto` statements in the in-scope files apart from `execPartition.c:2298` (back to `recheck:`) and the interpreter's own dispatch, which `execExprInterp.c` implements with computed gotos behind the `EEO_*` macros by design.
  - Areas reached: A, C, D, E, F.
- **Check:** every `goto` targets a label above it at the start of the work being redone (with the reset and termination stated where they are not obvious) or a label below it at a shared tail; no `goto` jumps into a block. Any other use is a violation.
- **Applies when:** C without exceptions or RAII, where a phase may need recomputing or several exits share tail work.
- **Don't apply when:** the language has `defer`, `finally`, labelled `break` or RAII that do the job as clearly.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### PGQUERY-CTL-007: Mark every deliberate fall-through between switch cases with `pg_fallthrough;`, which the build enforces, adding a comment where what the earlier case contributes is not obvious.

- **Rationale:** the build adds `-Wimplicit-fallthrough=5` where the compiler supports it, which accepts only the attribute, so an unmarked fall-through is a warning and a marked one is visibly deliberate to readers.
- **Evidence:**
  - `meson.build:2246-2249` and `configure.ac:562-568`: "To require fallthrough attribute annotations, use -Wimplicit-fallthrough=5"; `src/include/c.h:156-161` defines `pg_fallthrough` as `[[fallthrough]]` or `__attribute__((fallthrough))`.
  - `src/backend/executor/nodeLimit.c:71`, `src/backend/executor/nodeHash.c:276`, `src/backend/executor/nodeHashjoin.c:436`, `src/backend/executor/nodeAgg.c:2275`: state-machine and strategy switches falling into the next case. Search: 15 `pg_fallthrough` uses in the in-scope node files.
  - `src/backend/optimizer/plan/planner.c:3696` (with "'pathkeys' are stronger, use these ones instead"), `:3700`.
  - `src/backend/tcop/utility.c:2021`; `src/backend/commands/explain.c:2021-2022` ("fall through to print additional fields the same as SeqScan", then `pg_fallthrough;`).
  - Exception: the expression interpreter's `EEO_CASE` blocks mark fall-through with a comment only, `src/backend/executor/execExprInterp.c:1049-1054` ("EEOP_BOOL_AND_STEP_FIRST resets anynull, otherwise it's the same as EEOP_BOOL_AND_STEP - so fall through to that. /* FALL THROUGH */"), `:1116-1121`, `:2023`.
  - Areas reached: E, F, G (and D by comment).
- **Check:** every case body that does not end in `break`, `return`, `continue`, `goto` or a dispatch macro ends in `pg_fallthrough;`. Violation: an unmarked fall-through, or one marked only by a comment outside the interpreter's macro-based cases.
- **Applies when:** switch statements in C or C-like languages with implicit fall-through.
- **Don't apply when:** the language forbids implicit fall-through.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-CTL-008: Write a node that must suspend and resume across calls as an explicit state machine: keep the state in the state node, dispatch on it with `for (;;) { switch (node->xx_JoinState) ... }`, and set the next state before returning a tuple or continuing.

- **Rationale:** a pull-based node returns after every output tuple, so its position in the algorithm must be data, not a program counter; setting the next state before returning means the node resumes correctly whether or not the tuple is consumed.
- **Evidence:**
  - `src/backend/executor/nodeMergejoin.c:61-92`: the algorithm as pseudo-code labelled with state names; `:633-640` `for (;;)` and `switch (node->mj_JoinState)`; `:762-766` "Set the next state machine state. The right things will happen whether we return this join tuple or just fall through".
  - `src/backend/executor/nodeHashjoin.c:262-274`: loop and `switch (node->hj_JoinState)`; `:641-648` sets `HJ_NEED_NEW_OUTER` before possibly returning a tuple.
  - `src/backend/executor/nodeLimit.c:56-59`: "The main logic is a simple state machine", `switch (node->lstate)`.
  - Local: executor nodes (E).
- **Check:** operators that emit several outputs per internal step keep an explicit state field and dispatch on it at entry. Violation: a resumable operator that reconstructs its position from several loosely related booleans on each call.
- **Applies when:** iterator or generator semantics in a language without coroutines.
- **Don't apply when:** the language has generators or coroutines that keep the resume point.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-CTL-009: Defer expensive or parameter-dependent one-time setup to the first call, guarded by a NULL pointer, a done flag, an initial state, or a first-call function pointer that replaces itself, rather than doing it at initialisation.

- **Rationale:** parameters from upper nodes are not set during init; plans that are initialised but never run (EXPLAIN, pruned branches, early-terminated queries) pay nothing; rescans reuse the same lazy path; and once the setup is done the guard costs at most one test.
- **Evidence:**
  - `src/backend/executor/execProcnode.c:443-469`: `ExecProcNodeFirst` does the stack-depth check on the first call only, then replaces `node->ExecProcNode` with the real routine.
  - `src/backend/executor/execExprInterp.c:270-276` and `:2297-2309`: `ExecInterpExprStillValid` checks on the first evaluation that Vars still match the tuple, then sets `state->evalfunc` to the real evaluator.
  - `src/backend/executor/nodeLimit.c:61-69`: "We can't do this any earlier, because parameters from upper nodes will not be set during ExecInitLimit"; `src/backend/executor/nodeSort.c:70-75` "If first time through, read all tuples from outer plan"; `nodeMaterial.c:60-63`.
  - `src/backend/executor/nodeSeqscan.c:67-85` and `nodeIndexscan.c:105-112`: the scan descriptor is begun on first call when NULL; `src/backend/executor/nodeHashjoin.c:274-279` builds the hash table in its first state; `src/backend/executor/nodeHash.c:413` "delay building hashtable until ExecHashTableCreate() in executor run"; `src/backend/executor/nodeAppend.c:312-316`; `src/backend/executor/nodeSubplan.c:110-115`.
  - Areas reached: C, D, E.
- **Check:** init routines allocate state and set guards but do not consume input or run costly setup; the run routine tests its guard first. Violation: an init routine that reads its child's tuples or evaluates parameter-dependent expressions.
- **Applies when:** operators may be constructed without being run, or setup depends on runtime parameters.
- **Don't apply when:** setup is cheap and parameter-free, so laziness only adds branches.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-CTL-010: Emit a forward jump with a placeholder target of -1, record the step's index in an `adjust_jumps` list, and patch the targets once the skipped code is emitted, asserting the placeholder (and opcode) before patching.

- **Rationale:** jump targets are unknown until the sub-expression is compiled; indices survive reallocation of the step array, and the -1 assertion catches double patching or patching the wrong step.
- **Evidence:**
  - `src/backend/executor/execExpr.c:273-286`: ExecInitQual sets `jumpdone = -1`, `lappend_int(adjust_jumps, ...)`, then `Assert(as->opcode == EEOP_QUAL); Assert(as->d.qualexpr.jumpdone == -1);` before patching.
  - `src/backend/executor/execExpr.c:1448-1461`: the same for AND/OR; `:4614-4621` the same in ExecBuildGroupingEqual; `:2645` and `:2653` a single jump marked `/* set below */` and patched after the sub-expression.
  - `src/backend/executor/README:182-186`: "go back and fix up the jump target index ... This is handled by adjust_jumps lists in execExpr.c."
  - Search: 20 `jumpdone = -1` placeholders and 28 `adjust_jumps` references in execExpr.c. Local: expression compilation (D).
- **Check:** every jump emitted before its target exists uses the placeholder, and the fix-up asserts it before overwriting.
- **Applies when:** generating code with forward branches in one pass.
- **Don't apply when:** the generator resolves labels in a separate pass.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## STA: State and reentrancy

### PGQUERY-STA-001: Keep pipeline state in explicit context objects, one per invocation and one per query level linked to the enclosing level, passed as arguments; limit file-scope mutable variables to settings, hook pointers and a few named per-backend caches and registries.

- **Rationale:** analysis, rewriting and planning recurse into subqueries and may be re-entered (from SPI, extensions, EXPLAIN, PL/pgSQL); with all state in context objects, recursion and reentry are safe, subqueries see outer names through the parent link without disturbing the outer level, and state cannot leak between recursion levels.
- **Evidence:**
  - `src/include/parser/parse_node.h:102-103`, `:190`: `parentParseState`, the "stack link" to the outer query's state; `src/backend/parser/parse_node.c:39-59` (`make_parsestate` links the parent and inherits its source text and hooks) and `:72` (`free_parsestate`); `src/backend/parser/analyze.c:242-251`: `parse_sub_analyze` creates and frees a child state; `src/backend/parser/parse_target.c:1618-1619` walks `parentParseState` up `netlevelsup` levels.
  - `src/backend/rewrite/rewriteHandler.c:2040` and `:3995-3996`: recursion state (`activeRIRs`, `rewrite_events`, `num_ctes_processed`) passed as arguments; `:61-65` per-walk state in `fireRIRonSubLink_context`.
  - `src/include/nodes/pathnodes.h:159-161` (PlannerGlobal "holds state for an entire planner invocation ... shared across all levels of sub-Queries") and `:285-286` (PlannerInfo "holds links to all of the planner's working state"); `src/backend/optimizer/plan/planner.c:377`, `:797-806`: `glob` built once, each level's `root` linked by `root->glob` and `root->parent_root`.
  - `src/backend/executor/execUtils.c:80-90`: `CreateExecutorState` makes the EState, "the root of working storage for an entire Executor invocation".
  - Search for file-scope variable definitions across the in-scope `.c` files: hooks (`analyze.c:68`, `rowsecurity.c:86-87`, `execMain.c:70-76`, `planner.c:74-83`, `allpaths.c:89-92`, `utility.c:71`, `explain.c:52-59`), GUC settings (`parse_expr.c:45`, `planner.c:68-71`, `allpaths.c:81-86`), and these named per-backend exceptions: the operator lookup cache `parse_oper.c:996`, the prepared-statement table `prepare.c:49`, `ActivePortal` (`pquery.c:36`, "the currently executing Portal"), the usage counters in `instrument.c:25-28`, and the interpreter's write-once dispatch tables (`execExprInterp.c:114-117`, filled once under `dispatch_table == NULL`).
  - Areas reached: A, B, C, F (D, G for the search).
- **Check:** grep a module for file-scope non-const variables; each must be a setting, a hook, or a named, commented per-backend cache or registry. Nested constructs get a fresh child context, never a reused or global one, and every create has a matching free on the normal path. Violation: a static used to pass per-query data between a walker and its caller, or between recursion levels.
- **Applies when:** recursive or reentrant subsystems, or a language with nested scopes.
- **Don't apply when:** a strictly single-shot tool that is never re-entered.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-STA-002: Treat plan and expression trees as read-only during execution, and keep every value that changes while running, and every value derived from plan fields at init, in a parallel tree of state nodes sharing one per-query EState.

- **Rationale:** stated: read-only plans "make life much simpler for plan caching and reuse", one cached plan can serve several executions at once, and every mutable field is findable in the state tree and freed with it; derived flags in the state node keep the hot path from re-deriving them.
- **Evidence:**
  - `src/backend/executor/README:50-59`: a parallel tree of state nodes "allows the plan tree to be completely read-only so far as the executor is concerned: all data that is modified during execution is in the state tree".
  - `src/include/nodes/execnodes.h:1180-1184`: each PlanState has `Plan *plan` and `EState *state`, the latter pointing "to one EState for the whole top-level plan"; `src/backend/executor/execProcnode.c:141-142`: `ExecInitNode` takes a Plan and returns a new PlanState.
  - `src/backend/executor/execExpr.c:112-116`: "Because the Expr tree itself is read-only ... several different executions of the same plan tree can occur concurrently. (But note that an ExprState does mutate at runtime, so it can't be re-used concurrently.)"; `src/backend/executor/execSRF.c:61-64`: runtime SRF state lives in a new `SetExprState`, not in the `FuncExpr`.
  - `src/backend/executor/nodeSort.c:242-244` derives `randomAccess` from eflags into the state; `src/backend/executor/nodeMergejoin.c:1487` copies `skip_mark_restore` into `mj_SkipMarkRestore`; `src/backend/executor/nodeLimit.c:486` copies `limitOption`.
  - Search: no assignment through a `plan->` pointer in the in-scope executor files; per-node writes go to state-node fields.
  - Areas reached: C, D, E.
- **Check:** no executor code writes to Plan or Expr nodes; per-execution values and init-time derivations live in `*State` structs. Violation: caching a run-time decision or value in a plan or expression node.
- **Applies when:** compiled artefacts (plans, ASTs, templates) are cached and reused across executions.
- **Don't apply when:** each plan is built, run once and discarded.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-STA-003: Build the scanner and parser reentrant, with all their state in an extra struct passed through the calls, and copy configuration into that struct at initialisation so callers can override it.

- **Rationale:** PL/pgSQL and other callers run the core scanner nested inside their own parsing; no static state means parses cannot interfere, and snapshotting settings at init gives each scan a stable configuration.
- **Evidence:**
  - `src/backend/parser/scan.l:131-132` (`%option reentrant`, `%option bison-bridge`), `:144` (`prefix="core_yy"`).
  - `src/backend/parser/gram.y:215` (`%pure-parser`), `:220-221` (`%parse-param` and `%lex-param` carry the scanner handle).
  - `src/include/parser/scanner.h:60-65`: the yy_extra struct holds the scanner's private state, and "the actual yy_extra struct may be larger and have this as its first component"; `:82-87`: settings "initialized from the corresponding GUC variables by scanner_init(). Callers can modify them after scanner_init()".
  - `src/backend/parser/gramparse.h:40`: `base_yy_extra_type` embeds `core_yy_extra` as its first member.
  - Local: the raw parser (A).
- **Check:** generated scanners and parsers use reentrant or pure modes; they have no file-scope mutable state; settings come from a struct field, not a global read mid-scan.
- **Applies when:** a lexer or parser may be invoked recursively or from several clients.
- **Don't apply when:** a single-use tool parses one input per process.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-STA-004: Decide each relation's lock mode once during parse analysis and record it in the range table entry; later stages re-acquire that mode or open with `NoLock` trusting it, and every stage closes relations with `NoLock` so the locks last to end of transaction.

- **Rationale:** later stages trust the analysed tree's view of the schema; holding the lock taken at analysis stops concurrent DDL from changing a table underneath, and taking the target's write lock before any read lock avoids acquiring a weaker lock first when the target is also a source.
- **Evidence:**
  - `src/backend/parser/analyze.c:6-12`: "we are careful to obtain a suitable lock on each referenced table, and other modules of the backend preserve or re-obtain these locks before depending on the results"; utility commands get none.
  - `src/backend/parser/parse_relation.c:1535` (RowShareLock if FOR UPDATE/SHARE, else AccessShareLock), `:1546` (`rte->rellockmode = lockmode`), `:1582-1586` ("keep the access lock till end of transaction", `table_close(rel, NoLock)`); `src/backend/parser/parse_clause.c:158-161` (target write lock "before any read lock") and `:198-206` (free_parsestate closes the target "but *not* release the lock"); `src/backend/parser/parse_node.c:85-86`.
  - Exception, stated: `src/backend/parser/parse_type.c:131-133` "XXX: As no lock is taken here, this might fail in the presence of concurrent DDL".
  - `src/backend/rewrite/rewriteHandler.c:112-114`: AcquireRewriteLocks acquires "the lock modes specified in the RTE rellockmode fields", closing with `NoLock` at `:205`; `:2149-2152`: "We can use NoLock here since either the parser or AcquireRewriteLocks should have locked the rel already".
  - `src/backend/executor/execUtils.c:868-879`: the executor opens with `NoLock` and asserts the `rellockmode` lock is held (a parallel worker takes its own at `:888`); `src/backend/executor/execMain.c:1672-1673` closes every range-table relation with `NoLock`.
  - Areas reached: A, B, C.
- **Check:** every relation opened in the pipeline either takes the lock recorded in its RTE or opens with `NoLock` under a comment saying who took it, and is closed without releasing it; places that skip locking say why. Violations: a close that releases a lock mid-transaction, or a stage choosing its own lock mode for a relation already analysed.
- **Applies when:** analysis results are reused later in a concurrent system with DDL.
- **Don't apply when:** the schema is static for the process lifetime.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

## LIM: Limits and input validation

### PGQUERY-LIM-001: Call `check_stack_depth()` at the top of every function whose recursion depth follows the input's nesting, and say in a comment when a recursive function deliberately omits it.

- **Rationale:** expression nesting, join trees, set operations, inheritance and partition hierarchies, view chains and plan trees all come from user input and can be arbitrarily deep. Unbounded C recursion would overflow the stack and kill the backend; the check turns that into an ordinary error.
- **Evidence:**
  - `src/backend/parser/parse_expr.c:145-146` "Guard against stack overflow due to overly complex expressions"; `src/backend/parser/parse_clause.c:1060-1061` (FROM items, "overly deep subtree"), `:2262-2263` (grouping sets, "just in case of pathological input"); `src/backend/parser/analyze.c:2110-2111` (set-operation trees).
  - `src/backend/rewrite/rewriteHandler.c:2956-2957` "Since this function recurses, it could be driven to stack overflow"; the generic walker the rewriter recurses through checks on every step (`src/backend/nodes/nodeFuncs.c:2124-2125`).
  - `src/backend/executor/execProcnode.c:154-159` (ExecInitNode), `:492` (MultiExecProcNode), `:551-556` (ExecEndNode), `:764` (shutdown walker); `:450-457` ExecProcNodeFirst checks only on a node's first execution because the check "turns out to not be cheap on some common architectures"; `:832-835` ExecSetTupleBound says why it skips the check.
  - `src/backend/executor/execExpr.c:924-925` (expression compilation); `src/backend/executor/execSRF.c:544-545` (nested set-returning functions); `src/backend/executor/execExprInterp.c:5427-5428` (sub-plan evaluation, "could potentially be nested").
  - `src/backend/optimizer/plan/createplan.c:398-399` "overly complex plans"; `src/backend/optimizer/path/allpaths.c:1028-1029` "overly deep inheritance tree", `:5088-5089` "overly deep partition hierarchy"; `src/backend/optimizer/plan/planner.c:8191-8192` "This recurses, so be paranoid."
  - `src/backend/tcop/utility.c:560-561` "This can recurse, so check for excessive recursion".
  - Areas: A parser, B rewriter, C executor framework, D expression evaluation, F planner, G portals and utility.
- **Check:** each function that recurses over a user-shaped tree calls the depth check before recursing, recurses only through a walker that does, or carries a comment explaining why it does not. A violation is a hand-written recursion over input structure with no check and no comment.
- **Applies when:** recursion depth is controlled by untrusted or user-sized input.
- **Don't apply when:** the recursion is bounded by a small constant.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-LIM-002: Check hard limits on user and client input where it enters, against named constants, and reject a violation with a specific SQLSTATE (and the limit in the message) before the value is used.

- **Rationale:** argument arrays, attribute numbers, array dimensions and protocol arrays have fixed bounds smaller than what the input syntax allows. Checking at the boundary protects every later array index and gives the user a clear limit instead of corruption or a crash; empty names are rejected early because they would collide with the protocol's unnamed objects.
- **Evidence:**
  - `src/backend/parser/parse_func.c:134-147`: `FUNC_MAX_ARGS` checked "to protect against array overruns", `ERRCODE_TOO_MANY_ARGUMENTS`, `errmsg_plural` with the limit.
  - `src/backend/parser/parse_node.c:79-83`: target-list length against `MaxTupleAttributeNumber`, `ERRCODE_TOO_MANY_COLUMNS`; `src/backend/parser/parse_relation.c:1929-1933` column definition lists against `MaxHeapAttributeNumber`; `parse_relation.c:2278-2282` join width against `MaxAttrNumber`, `ERRCODE_PROGRAM_LIMIT_EXCEEDED`.
  - Exception: `src/backend/parser/parse_clause.c:2582-2589` caps CUBE at a literal 12 elements because of its exponential growth.
  - `src/backend/executor/execExprInterp.c:3515-3519`: array dimensions against `MAXDIM`, and `:3547-3551` the total size against `MaxAllocSize`, both `ERRCODE_PROGRAM_LIMIT_EXCEEDED` with the limit in the message.
  - `src/backend/executor/nodeLimit.c:370-373`, `:396-399`: negative OFFSET and LIMIT values rejected with their own SQLSTATEs when first evaluated.
  - `src/backend/commands/prepare.c:74-77` and `src/backend/commands/portalcmds.c:60-63`, `:189-192`, `:240-243`: empty statement and cursor names rejected ("conflicts with protocol-level unnamed"); `src/backend/tcop/pquery.c:639-643`: `ERRCODE_PROTOCOL_VIOLATION` when the result-format count does not match the columns; `prepare.c:294-300`: wrong parameter count rejected with expected and actual counts.
  - Areas: A parser, D expression evaluation, E executor nodes, G portals and utility.
- **Check:** wherever user or client input sets the size of a fixed-width structure, or a name or count from the client is stored or used as an index, a check against the named limit or the real size precedes the use and raises a coded error. A violation is an array indexed by a client-supplied count without comparing it to the real size.
- **Applies when:** internal structures have fixed bounds smaller than what the input allows, or values cross a client boundary.
- **Don't apply when:** all structures grow dynamically and the only limit is memory, or the value was already validated by a typed boundary.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-LIM-003: Treat trees loaded from the catalogs, and indexes that come from outside a compiled program, as possibly stale: refresh volatile facts when the object is opened, and range-check each stored index before using it, raising an error on impossible values.

- **Rationale:** stored rules and views were built under an older schema, where columns could since have been dropped and relkinds changed; parameter lists come from clients or hooks; composite types can change after a plan is built. Re-validating instead of trusting turns what would be an out-of-bounds read into a clear error.
- **Evidence:**
  - `src/backend/rewrite/rewriteHandler.c:199-203`: "update the RTE's relkind, just in case it changed since this rule was made"; `:3515-3519` the same for a view's base relation "(cf. AcquireRewriteLocks)".
  - `src/backend/rewrite/rewriteHandler.c:133-139`: dropped columns in stored join alias lists are replaced by NULL (done at `:258-263`); `:252-254` `elog(ERROR, "unexpected varno %d in JOIN RTE %d")` on an out-of-order index.
  - `src/backend/rewrite/rewriteManip.c:1600-1603`: an attribute number is checked against the map length and dropped (0) entries before indexing `attnums[attno - 1]`.
  - `src/backend/executor/execExprInterp.c:3085-3086`: `paramId > 0 && paramId <= paramInfo->numParams` before `params[paramId - 1]`, else "no value found for parameter"; `:3778-3783` FieldSelect checks `fieldnum` against `tupDesc->natts` ("should never happen").
  - `src/backend/executor/execExpr.c:1546-1548`: FieldStore raises an error when `fieldnum <= 0 || fieldnum > ncolumns`; exception: the same loop reads `TupleDescAttr(tupDesc, fieldnum - 1)->atttypid` at `:1542`, before that test.
  - `src/backend/executor/execCurrent.c:262-263`: the same parameter-number range check before fetching a cursor parameter.
  - Areas: B rewriter, C executor framework, D expression evaluation.
- **Check:** code consuming catalog-stored trees re-derives volatile facts at open time, and every array access by an externally sourced number has a range test before it. A violation is indexing `attnums[attno - 1]` without checking `maplen`, or `params[paramId - 1]` without checking `numParams`.
- **Applies when:** persisted trees or plans are replayed against a schema that may have changed, or indices cross a trust or versioning boundary.
- **Don't apply when:** persisted artefacts are invalidated wholesale on any schema change, or the index was produced by the same code moments earlier and is asserted.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-LIM-004: Put row values into error details only after row-security and permission checks, truncate each value to a fixed length, and omit the detail when nothing may be shown.

- **Rationale:** constraint errors could otherwise leak values from columns the user cannot read, and huge values would swamp the client and the log.
- **Evidence:**
  - `src/backend/executor/execMain.c:2411-2425`: values are truncated to `maxfieldlen`, and NULL is returned if the user may see none of the columns.
  - `src/backend/executor/execMain.c:2448-2449`: no description at all when row security is active; `:2462-2470` table-level SELECT, otherwise column-by-column checks.
  - `src/backend/executor/execMain.c:2102-2107`: a check violation passes `maxfieldlen` 64 and adds `val_desc ? errdetail(...) : 0`; `src/backend/executor/execPartition.c:328-337`: the same for "no partition found".
  - `src/backend/executor/execIndexing.c:944-951`: a generic detail ("Key conflicts exist.") when the value descriptions are unavailable.
  - Local: one area (C executor framework).
- **Check:** error paths that format data values go through a helper that checks access and truncates, and handle a NULL result. A violation is `errdetail("... %s", value)` built straight from the row.
- **Applies when:** errors may reach users with less access than the data's owner.
- **Don't apply when:** single-user tools.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-LIM-005: Sanitise estimates before they size memory (NaN and non-positive values to 1, clamped to the target type and the memory budget), and guard size arithmetic on data-derived or estimated values against overflow.

- **Rationale:** planner estimates can be absurd (recursive CTEs) or NaN, and data sizes are unbounded. Sizing from them unchecked causes out-of-memory failures or overflow that allocates too little; a smaller table is only slower.
- **Evidence:**
  - `src/backend/executor/execTuples.c:214-217`: a computed tuple size is checked with `AllocSizeIsValid` and rejected as "tuple is too big".
  - `src/backend/executor/execGrouping.c:204-236`: the explained clamp, `isnan(nelements) || nelements <= 0` to 1, capped at `PG_UINT32_MAX` and at `get_hash_memory_limit() / entrysize`; `:350-352` give up if already `>= SIZE_MAX`; `:370-379` the explained `(double) SIZE_MAX` comparison.
  - `src/backend/executor/execExprInterp.c:3546-3551`: "check for overflow of total request" with `AllocSizeIsValid` while building an array.
  - `src/backend/executor/nodeHash.c:726-731` "Careful, this could overflow size_t" then clamps to `SIZE_MAX`; `:798-805` bounds `max_pointers` by `MaxAllocSize` and `INT_MAX / 2 + 1`; `:1068-1070` "safety check to avoid overflow" before doubling `nbatch`; `:1826-1828` "Guard against integer overflow and alloc size overflow" before doubling buckets.
  - `src/backend/executor/nodeSeqscan.c:467-468`, `src/backend/executor/nodeSort.c:428-429`, `src/backend/executor/nodeAppend.c:491-493`: shared-memory sizes computed through `add_size`/`mul_size`; `src/backend/executor/nodeSubplan.c:648-650`, `:676-678`: overflow guards when summing table sizes.
  - Areas: C executor framework, D expression evaluation, E executor nodes.
- **Check:** every allocation sized from an estimate or float clamps it and handles NaN first; every multiplication or doubling of a count or size derived from data or estimates is bounded first or done through a checked helper. A violation is `n * sizeof(x)` on an unbounded `n`, or `count *= 2` with no limit.
- **Applies when:** sizes derive from heuristic estimates or data volume.
- **Don't apply when:** the values are small compile-time constants, or the language has checked or arbitrary-precision integers.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-LIM-006: Bound exponential searches with configurable thresholds, and fall back to a cheaper strategy above them.

- **Rationale:** dynamic-programming join search is exponential in the number of relations. User-visible settings (`geqo_threshold`, `from_collapse_limit`, `join_collapse_limit`) cap the problem size, and above the threshold the planner switches to a heuristic search, so planning time stays bounded.
- **Evidence:**
  - `src/backend/optimizer/README:295-299`: the search "has runtime exponential in the number of FROM-items considered", so FROM-lists are not merged if the result would have too many items.
  - `src/backend/optimizer/path/allpaths.c:3922-3927`: the hook if set, else `enable_geqo && levels_needed >= geqo_threshold` selects `geqo()`, else `standard_join_search`.
  - `src/include/optimizer/planmain.h:68-69` and `src/include/optimizer/paths.h:25`: `from_collapse_limit`, `join_collapse_limit` and `geqo_threshold` exported as settings.
  - Local: one area (F planner).
- **Check:** for each search that grows combinatorially with the input, find the size limit and the fallback. A violation is an exhaustive search over a user-sized input with no cap.
- **Applies when:** optimisers or solvers whose cost grows faster than polynomially in input size.
- **Don't apply when:** the input size is fixed and small.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## PRF: Performance idioms

### PGQUERY-PRF-001: Do set-up work once at initialisation, and specialise the per-row path for the node's or expression's configuration so it carries no tests for features it does not use.

- **Rationale:** per-row branches on configuration that cannot change are pure overhead. Choosing a variant at init (a function pointer, a specialised opcode) or passing constants into an always-inline body lets the compiler drop the branches, and work done at compile time runs once per query instead of once per row.
- **Evidence:**
  - `src/backend/executor/README:101-113`: "As much complexity as possible should be handled by ExecInitExpr() (and helpers), instead of execution time ... runtime initialization checks also have a small but noticeable cost every time the expression is evaluated."
  - `src/include/executor/execScan.h:27-30`, `:147-150`: `pg_always_inline` so that NULL epqstate/qual/projInfo branches are "eliminated at compile time".
  - `src/backend/executor/execProcnode.c:448-470`: `ExecProcNodeFirst` does the stack-depth check once, then replaces itself with the real function or the instrumentation wrapper.
  - `src/include/executor/execExpr.h:117-127`: "For speed, we distinguish in the opcode whether the function is strict with 1, 2, or more arguments and/or requires usage stats tracking"; `:129-137` FIRST/LAST AND steps "special-cased for performance".
  - `src/backend/executor/execExpr.c:2787-2809`: `ExecInitFunc` picks one of six FUNCEXPR opcodes; `:252-259` a special QUAL opcode because "qual evaluation is a hot-path"; `:2748-2750` "Keep extra copies of this info to save an indirection at runtime"; `:2767-2777` Const arguments stored into `fcinfo->args` once; `:3154-3156` no deforming step when the slot is known to be virtual.
  - `src/backend/executor/execExprInterp.c:288-291`: fast-path `ExecJust*` evalfuncs chosen when the program is readied, because starting the interpreter "is a measurable overhead for these"; `:2556` one `pg_always_inline` `ExecJustVarImpl` behind one-line wrappers (`:2572-2590`); `:919-921` "it's worth having so many separate opcodes".
  - `src/backend/executor/execGrouping.c:279-295`: hash and equality ExprStates built once per table in `BuildTupleHashTable`.
  - `src/backend/executor/nodeSeqscan.c:271-291`: init chooses among five `ExecSeqScan*` variants by EPQ, qual and projection; `:108-133` the plain variant passes const NULLs, which "allows the compiler to eliminate the additional code".
  - `src/backend/executor/nodeHashjoin.c:213-227`: `ExecHashJoinImpl(..., bool parallel)` is always-inline so compilers "create versions specialized for parallel == true and parallel == false"; wrappers at `:820-841`; `:869-874` the parallel version may be swapped in later.
  - `src/backend/executor/nodeAppend.c:294-295`: installs `choose_next_subplan_locally`, replaced at `:518` and `:547` for parallel leader and worker.
  - Areas reached: C, D, E.
- **Check:** per-row routines do not test configuration fixed at init; the variant is selected by function pointer or opcode, or by a constant argument to an always-inline body, and each specialisation has a comment saying why it pays. Violation: `if (node->has_qual)` or `if (parallel)` inside a per-row path where the value cannot change after init.
- **Applies when:** interpreters and operator pipelines whose per-instance configuration is fixed after setup and whose per-row code is hot.
- **Don't apply when:** the routine is cold, each compiled object runs about once, or the variants would multiply into unmaintainable copies.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-PRF-002: Avoid materialising or copying rows: pass slots between nodes, decode columns lazily only up to the highest one needed, and skip projection when the target list matches the input.

- **Rationale:** most nodes only pass rows through; copying each row and decoding every column at each node boundary would dominate run time.
- **Evidence:**
  - `src/backend/executor/execTuples.c:41-46`: "pointers to the slots containing tuples are passed instead of the tuples themselves ... It also allows us to avoid physically constructing projection tuples in many cases."
  - `src/include/executor/tuptable.h:49-50`: a virtual tuple is "an optimization used to minimize physical data copying"; `:63-64` extracted column data is built "lazily, ie, only as needed"; `:379-380`, `:407-408` decode only when `tts_nvalid` is short of the requested column.
  - `src/backend/executor/execScan.c:67-76` and `src/backend/executor/execUtils.c:608-618`: `ps_ProjInfo` is set to NULL when the target list matches the scan tuple, "not only for simple "SELECT * FROM ...", but also in most cases where there are joins".
  - `src/backend/executor/execExpr.c:59` ("Highest attribute numbers fetched from inner/outer/scan/old/new tuple slots") and `:2914`: the compiled program deforms only up to `last_var`.
  - `src/backend/executor/nodeSeqscan.c:263` and `src/backend/executor/nodeIndexscan.c:954`: scan nodes call `ExecAssignScanProjectionInfo`, so a matching target list costs no projection.
  - Areas reached: C, D, E.
- **Check:** inter-node interfaces pass handles to row buffers, not row copies; consumers request only the columns they need; projection is set up only when it changes the row. Violations: a full deform or copy of every row at a node boundary, or a projection built unconditionally.
- **Applies when:** row pipelines, especially with wide rows.
- **Don't apply when:** a row must be owned independently of its producer (then materialise it explicitly).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-PRF-003: Put cheap tests before expensive work: test summary flags before whole-tree searches, and give hot transforms a fast path that returns or works in place when nothing would change.

- **Rationale:** most queries are small and most trees lack the rare constructs. Checking a flag or a simple field first makes the common case nearly free, and comments mark these shortcuts so nobody "simplifies" them away.
- **Evidence:**
  - `src/backend/rewrite/rewriteManip.c:1220-1224`: "Need not search qual when query is already marked"; `:1470-1475` the sublink flag seeds `inserted_sublink` so `checkExprHasSubLink` is skipped once it is true (`:1517-1518`).
  - `src/backend/rewrite/rewriteDefine.c:667-670` and `src/backend/rewrite/rewriteHandler.c:300-302`, `:2221`: sublink walks only `if (...->hasSubLinks)`; `src/backend/rewrite/rewriteHandler.c:495-496` "no need to keep scanning rtable"; `src/backend/rewrite/rowsecurity.c:936-937` "Quick fall-thru for policies applied to all roles".
  - `src/backend/executor/execExpr.c:216-221`, `:236-237`: an empty qual list becomes a NULL ExprState rather than a program computing true, and "especially hot-spot callers of ExecQual detect this and avoid calling ExecQual at all"; `src/include/executor/executor.h:532-534` ExecQual returns true at once for NULL.
  - `src/backend/optimizer/plan/planner.c:424-433`: several flag tests, then "all the cheap tests pass, so scan the query tree".
  - `src/backend/optimizer/plan/setrefs.c:2366-2389`: when nothing needs changing, `fix_scan_expr` uses the read-only walker and changes the input in place, which "saves just enough cycles to be noticeable on trivial queries"; `:2087-2089` returns the input when `rtoffset == 0`; `:3076`, `:3129` "it is a waste of time to call this unless itlist->has_ph_vars / has_non_vars".
  - `src/backend/optimizer/plan/createplan.c:5347-5349`: `order_qual_clauses` returns at once for 0 or 1 clause; `src/backend/optimizer/plan/planmain.c:128-133` a shortcut for a lone RTE_RESULT, "worth optimizing because it applies for common cases like "SELECT expression"".
  - Areas reached: B, D, F.
- **Check:** on a hot path, a search for a construct whose presence a flag summarises is guarded by that flag, and a transform that often changes nothing has a guard for that case, with a comment. Violation: an unconditional tree walk or copy where a flag or simple field already says it is not needed.
- **Applies when:** code runs on every query and trivial inputs are common, and the summary flags are reliably maintained.
- **Don't apply when:** the guard costs as much as the work, or the flags are not maintained (then the shortcut is a correctness bug).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-PRF-004: Spend optimisation only on hot paths: keep cold or complex cases simple or out of line, and say in a comment why.

- **Rationale:** effort and code size go where they pay. Keeping rare and complex operations out of the interpreter's dispatch loop keeps it compact (and makes the helpers reusable by JIT), and a comment recording that the cheaper path was considered and rejected stops a later maintainer from "optimising" an error path or a rare case.
- **Evidence:**
  - `src/backend/rewrite/rewriteManip.c:145-148`: a separate locate function rather than a more complex API, because "the only uses of this function are for error reporting, and so shaving cycles probably isn't very important"; same at `:247-250`.
  - `src/backend/executor/execExprInterp.c:1021` "not common enough to inline", `:1255` "out of line implementation: too large", `:2010` "too complex for an inline implementation"; search: 29 such reason comments in the dispatch loop.
  - `src/backend/executor/nodeHash.c:918-921`: "We could do something smarter ... but the complexity is not worth it. Such cases are extremely rare".
  - `src/backend/optimizer/plan/planner.c:4273-4275`: "a sufficiently unusual corner case that it's not worth contorting the structure of this module"; `:1280-1281` "This could be done better, but it seems not worth optimizing."
  - Areas reached: B, D, E, F.
- **Check:** each interpreter dispatch case is either a few lines of inline code or one helper call with a reason comment; simple handling of a rare case carries a comment saying it is deliberate. Violation: complex API or code added to speed up an error path or a rare case, or a long inline case in the hot loop with no justification.
- **Applies when:** always, and especially when writing an interpreter dispatch loop.
- **Don't apply when:** none.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-PRF-005: Mark rare branches in hot code (cache misses, first-time initialisation, type mismatches, disabled paths) with `unlikely()`, and the expected outcome of a lopsided test with `likely()`.

- **Rationale:** the hint tells the compiler which way the branch goes, so the common path is laid out straight. Using it only on clearly lopsided branches in hot code keeps it meaningful.
- **Evidence:**
  - `src/backend/executor/execTuples.c:110` `unlikely(TTS_SHOULDFREE(slot))`, `:858` `likely(BufferIsValid(...))`, `:1287` `unlikely(attnum < reqnatts)`, `:1682` `unlikely(!TTS_IS_HEAPTUPLE(slot))`; `src/backend/executor/execPartition.c:348` `likely(dispatch->indexes[partidx] >= 0)`.
  - `src/backend/executor/execExprInterp.c:611` `unlikely(state == NULL)` (dispatch-table bootstrap), `:2505` row-type cache revalidation, `:3063` `unlikely(prm->execPlan != NULL)` (lazy init-plan), `:3085` `likely(paramInfo && ...)`, `:3100` `unlikely(prm->ptype != op->d.param.paramtype)`.
  - `src/backend/optimizer/util/pathnode.c:71`, `:130`, `:187`, `:711`, `:942`: `unlikely(... disabled_nodes != ...)` in the path-comparison functions `add_path` calls for every candidate.
  - Search: hints appear in C (11), D (12), F (6), B (2: the rarely set relation-kind restriction, `src/backend/rewrite/rewriteHandler.c:1777`, `:3349`) and G (1); none in the parser or the executor node files.
  - Areas reached: B, C, D, F.
- **Check:** in per-row and per-candidate code, branches taken only on a miss, a first call or an error carry `unlikely()`. A violation is a hint on a branch that is not clearly lopsided, or hints sprinkled on cold code.
- **Applies when:** hot code built with GCC or Clang, where profiling matters.
- **Don't apply when:** branches are balanced or the code is cold; the hint adds noise.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGQUERY-PRF-006: In the interpreter's function-call opcodes, store a call's result in a local before writing it through a pointer (`d = fn(fcinfo); *op->resvalue = d;`).

- **Rationale:** the compiler must assume the call might change `op->resvalue`, so it loads the pointer into a register before the call and spills it. Assigning to a local first saves that spill and reload in the hottest code.
- **Evidence:**
  - `src/backend/executor/execExprInterp.c:923-928`: "the reason for using a temporary variable "d", here and in other places, is that some compilers think "*op->resvalue = f();" requires them to evaluate op->resvalue into a register before calling f() ... The extra line of code can save a useless register spill and reload".
  - `src/backend/executor/execExprInterp.c:936-937` EEOP_FUNCEXPR; `:1011-1012` EEOP_FUNCEXPR_STRICT_2; `:3010-3011` `ExecEvalFuncExprFusage`. Search: 8 uses of `d = ...(fcinfo);` in the file.
  - Cold helpers write directly (for example `:2039`, `:3241`), which shows the idiom is kept for the hot call paths only.
  - Areas reached: D only.
- **Check:** in identified hot call paths, results are not assigned directly as `*p->field = call()`.
- **Applies when:** C hot paths that store call results through pointers loaded from memory.
- **Don't apply when:** the code is not performance critical; the plain form reads better.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-PRF-007: Keep hash bucket and batch counts powers of two, assert it, and grow them only by doubling, so bucket and batch numbers are computed by masking and shifting.

- **Rationale:** masks replace division in the per-tuple lookup, and doubling only adds a high bit, so existing tuples keep their bucket and can only move to later batches.
- **Evidence:**
  - `src/backend/executor/nodeHashjoin.c:35-36`: "The number of batches is always a power of two, so an increase in the number of batches doubles it."
  - `src/backend/executor/nodeHash.c:795-796`: "both nbuckets and nbatch must be powers of 2 to make ExecHashGetBucketAndBatch fast"; `:507-509` asserted at creation; `:1628-1630` asserted on growth.
  - `src/backend/executor/nodeHash.c:1962-1969` explains the mapping; `:1996-1998` computes it with `& (nbuckets - 1)` and a rotate; `:1076` `nbatch = oldnbatch * 2`.
  - Areas reached: E only.
- **Check:** hash table sizes are rounded to powers of two, indexes computed with `& (n - 1)`, and growth doubles. Violation: a modulo by a non-power-of-two size in a hot lookup.
- **Applies when:** custom hash tables with dynamic growth and partitioning.
- **Don't apply when:** using a library hash table, or when prime sizes are needed because the hash function is weak.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGQUERY-PRF-008: Prune dominated alternatives as they are generated, and keep candidate lists sorted so most rejections need only a few comparisons.

- **Rationale:** keeping every alternative would blow up the search. `add_path` drops a new path that an old one dominates and removes old paths the new one dominates; the list is kept sorted so an inferior path is usually rejected early, and a precheck can reject a candidate before it is even built.
- **Evidence:**
  - `src/backend/optimizer/util/pathnode.c:387-412`: what makes a path "worthy", and when an old path is dominated (cost, ordering, row count, parameterisation, parallel safety).
  - `src/backend/optimizer/util/pathnode.c:431-436`: the sorted pathlist is "simply a speed hack ... However, add_path_precheck relies on this ordering to exit early".
  - `src/backend/optimizer/util/pathnode.c:668-685`: `add_path_precheck` runs before the Path structure is built.
  - `src/backend/optimizer/README:684-690`: a path is discarded if another with the same or better sort order is cheaper.
  - Areas reached: F only.
- **Check:** where candidates pile up, look for dominance pruning at insertion and an ordering invariant the code relies on, documented beside the insertion code. Violation: collecting every candidate and choosing only at the end when the set can be large.
- **Applies when:** a search over many alternatives with a partial order of quality.
- **Don't apply when:** the candidate set is small and fixed.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-PRF-009: Keep shared descriptors canonical, built once by one constructor, so that equality checks are pointer comparisons.

- **Rationale:** `add_path` compares pathkeys very often. Building each PathKey (and each partition scheme) exactly once and reusing it turns deep comparisons into `==`.
- **Evidence:**
  - `src/backend/optimizer/README:987-991`: "by being careful not to generate multiple identical PathKey objects, we can reduce comparison of EquivalenceClasses and PathKeys to simple pointer comparison, which is a huge savings".
  - `src/backend/optimizer/README:1484-1489`: canonical PartitionSchemeData objects make it "easy to compare the partition schemes of joining relations".
  - `src/include/nodes/pathnodes.h:441-442`: `List *canon_pathkeys; /* list of "canonical" PathKeys */`.
  - `src/backend/optimizer/README:1035-1036`: canonical PathKeys are built only once equivalence-class merging is finished.
  - Search: the whole backend has one `makeNode(PathKey)`, in the canonicalising constructor (`src/backend/optimizer/path/pathkeys.c:88`, outside this set's scope).
  - Areas reached: F only.
- **Check:** for descriptor types compared often, a canonicalising constructor exists and no code builds them directly. Violations: `makeNode(PathKey)` outside the constructor, or `equal()` used where pointer equality is the stated contract.
- **Applies when:** small immutable descriptors are compared far more often than they are made.
- **Don't apply when:** descriptors change after creation or are rarely compared.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGQUERY-PRF-010: Make objects that need no per-use state static const singletons, instead of allocating and freeing one per use.

- **Rationale:** portal and cursor code asks for a "discard" receiver constantly; a permanent instance avoids useless create and destroy calls, and making it const turns an accidental modification into a detectable bug.
- **Evidence:**
  - `src/include/tcop/dest.h:55-57`: "None_Receiver is a permanently available receiver object for the DestNone destination. This avoids useless creation/destroy calls in portal and cursor manipulations."
  - `src/backend/tcop/dest.c:70-88`: four `static const DestReceiver` objects; `:90-96` `None_Receiver` casts the constness away, "as any modification of the none receiver would be a bug (which gets easier to catch this way)".
  - `src/backend/tcop/pquery.c:1205` and `src/backend/commands/portalcmds.c:206`: `dest = None_Receiver`.
  - `src/backend/executor/execTuples.c:1313`, `:1334`: the tuple-slot implementations are shared `const TupleTableSlotOps` objects, declared at `src/include/executor/tuptable.h:248-251`.
  - Areas reached: G and C.
- **Check:** stateless callback objects are file-scope `static const`, shared by pointer, with no-op cleanup. Violation: a per-use allocated object with no fields beyond its method pointers.
- **Applies when:** frequently requested stateless strategy or callback objects.
- **Don't apply when:** the object needs per-use state.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGQUERY-PRF-011: Store only cheap byte offsets for source positions on the normal path, and convert them to character positions only when an error is reported.

- **Rationale:** most queries never fail; computing multibyte-aware character indexes for every token or node would cost time on every query for the rare error.
- **Evidence:**
  - `src/include/parser/scanner.h:36-40`: locations are byte offsets, and "to minimize overhead we track only one location ... for each construct".
  - `src/backend/parser/parse_node.c:99-103`: "We do things this way to avoid unnecessary overhead in the normal non-error case: computing character indexes would be much more expensive than storing token offsets", with the conversion at `:117`; `src/backend/parser/scan.l:1123` `scanner_errposition` converts at error time.
  - `src/backend/executor/execUtils.c:955-959`: `executor_errposition` repeats the same reasoning, converting at `:973`.
  - `src/backend/executor/execExpr.c:2754-2758`: the expression compiler passes the node's stored location to `executor_errposition` only inside the `ereport`.
  - Areas reached: A, C, D.
- **Check:** expensive presentation work (character positions, names, formatted types) happens inside the error path, not when the data is recorded. Violation: converting positions or formatting messages on the normal path.
- **Applies when:** diagnostics need derived information that is costly to compute.
- **Don't apply when:** the derived form is needed on the normal path anyway.
- **Strength:** core
- **Basis:** stated
- **Transfer:** any language

### PGQUERY-PRF-012: Cache expensive name resolution in a backend-local hash keyed by everything the answer depends on, zero-fill the key, and flush the cache from invalidation callbacks.

- **Rationale:** popular operator names such as `=` have many candidates and resolution is costly; the answer is stable for a given name, argument types and search path until the operator or cast catalogs change, so caching with invalidation is safe.
- **Evidence:**
  - `src/backend/parser/parse_oper.c:969-982`: design comment stating what the mapping depends on, why pg_cast matters, and when the cache must be flushed.
  - `src/backend/parser/parse_oper.c:35-37`: "Unused bits must be zeroes to ensure hashing works consistently"; `:1019-1020` `MemSet(key, 0, ...)` before filling.
  - `src/backend/parser/parse_oper.c:62`: "the hash lookup key MUST BE FIRST".
  - `src/backend/parser/parse_oper.c:1067-1074`: invalidation callbacks for the operator and cast catalogs registered on first use; `:1038-1041` caching is skipped when the search path is too long for the key.
  - Areas reached: A only.
- **Check:** a cache of derived catalog data lists its dependencies, registers invalidation for each, and uses fully initialised fixed-size keys. Violation: a cache with no invalidation, or keys with uninitialised padding.
- **Applies when:** a lookup is hot, costly, and depends on rarely changing metadata.
- **Don't apply when:** the source data changes often or lookups are cheap.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

## DOC: Comments and documentation

### PGQUERY-DOC-001: Open every source file with the standard banner: a dashed comment box giving the file name, a one-line purpose, the copyright lines and the file's path, with design notes or an `INTERFACE ROUTINES` list where useful.

- **Rationale:** a reader who lands on a file sees what it is for and where it lives without other context, even when the file is printed or excerpted; the fixed shape is easy to keep and to check. Longer design notes sit at the top where a reader starts.
- **Evidence:**
  - `src/backend/parser/parser.c:1-17` (box, name, purpose, notes, copyright, IDENTIFICATION path); `src/backend/parser/analyze.c:1-20` (path line without the IDENTIFICATION label).
  - `src/backend/rewrite/rewriteHandler.c:1-8` (name, "Primary module of query rewriter.").
  - `src/backend/executor/execProcnode.c:1-18`, `src/backend/executor/execIndexing.c:1-106` (a long design essay before the copyright); `src/backend/executor/nodeMaterial.c:1-20` (banner, then `INTERFACE ROUTINES` listing ExecMaterial, ExecInitMaterial, ExecEndMaterial).
  - `src/backend/executor/execExpr.c:1-20` (purpose, compilation model and a pointer to named README sections); `src/backend/executor/execExprInterp.c:1-55` (design essay on switch versus direct threading).
  - `src/backend/optimizer/plan/planmain.c:1-20`, `src/backend/optimizer/plan/createplan.c:1-6`.
  - `src/backend/tcop/pquery.c:1-8`.
  - Search over the 59 in-scope `.c`/`.l` files: all start with a comment naming the file and carrying the copyright lines and the path; 58 use the dashed box (`src/backend/rewrite/rowsecurity.c:1-34` uses a plain block with a long overview). Two files have no purpose line under the name (`src/backend/rewrite/rewriteManip.c:3`, `src/backend/rewrite/rewriteSupport.c:3`). `INTERFACE ROUTINES` appears in 14 files: 11 of the 15 node files, execMain.c, execUtils.c and dest.c; large node files without it (nodeAgg.c, nodeHashjoin.c) carry a long algorithm description instead. Headers use the same box ending in the path instead of IDENTIFICATION (`src/include/parser/parse_oper.h:1-6`, `src/include/executor/execExpr.h:1-13`).
  - Areas reached: A, B, C, D, E, F, G.
- **Check:** the first comment of each file follows the template (box, name, purpose, copyright, path matching the file's location). Violations: a file whose first lines are includes, a missing purpose line, or a wrong path.
- **Applies when:** any multi-file codebase, especially one read in excerpts or by newcomers.
- **Don't apply when:** generated files, or very small projects where the boilerplate would outweigh the code.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-DOC-002: Head each non-trivial function with a comment that names it and states its parameters, what may be NULL, the return value, ownership and memory context of results, side effects, and what the caller must do.

- **Rationale:** the parts of a contract that a C signature cannot express (in-place edits, lock prerequisites, required memory context, whether a result is a syscache entry to release or a copy in the caller's context) are written where the function is defined, so a caller can use it without reading its body.
- **Evidence:**
  - `src/backend/parser/parse_oper.c:361-374`: `oper()`: only coercion-compatible, NULL when `noError`, and "on success, the returned object is a syscache entry. The caller must ReleaseSysCache() the entry".
  - `src/backend/rewrite/rewriteHandler.c:333-348`: rewriteRuleAction with "Input arguments:", "Output arguments:" (including "(must be initialized to false)") and "Return value:"; `src/backend/rewrite/rewriteSupport.c:41-50` "caller must be holding an appropriate lock" and the invalidation side effect.
  - `src/backend/executor/execProcnode.c:127-139`: name, then Inputs and Returns; `src/backend/executor/execUtils.c:182-193`: what FreeExecutorState does not release, and that it "can be called in any memory context ... so long as it's not one of the ones to be freed".
  - `src/backend/executor/execExpr.c:108-141`: ExecInitExpr: concurrency, required memory context, side effects on the parent, cleanup, NULL handling, parameters; `src/backend/executor/execGrouping.c:160-182`: argument arrays "must be allocated in storage that will live as long as the hashtable does", the caller's reset duty, and why there is no destroy function.
  - `src/backend/optimizer/plan/setrefs.c:3236-3247`: each parameter as `'name' is ...`, which may be NULL, and "The original clause structure is not modified."; `src/backend/optimizer/plan/planmain.c:33-52`: query_planner's parameters and when `query_pathkeys` becomes valid.
  - `src/backend/tcop/pquery.c:121-135`: ProcessQuery's parameters, "qc may be NULL", and the memory-context rule; `src/backend/tcop/utility.c:2101-2102` "The returned descriptor is created in (or copied into) the current memory context"; `src/backend/commands/prepare.c:465` and `:498` "Copy into caller's context in case plan gets invalidated"; `src/backend/tcop/pquery.c:320` "Note: do not modify the result."
  - Areas reached: A, B, C, D, F, G.
- **Check:** exported functions, and static ones with non-obvious contracts, have a header comment that begins with their name and covers each parameter, NULL acceptance, the return value, whether a returned pointer is a copy or shared, and caller duties. Violation: a public function whose NULL acceptance, ownership or lock requirement must be inferred from its body.
- **Applies when:** C or other languages whose signatures cannot express ownership, lifetime or context rules.
- **Don't apply when:** trivial accessors whose name and signature say everything.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-DOC-003: Where code must change together with code elsewhere, say so in a comment at the copy that can drift, naming the other (and at both copies where either can drift).

- **Rationale:** the compiler cannot see that a list of statement types, a set of whitespace characters, an inline fast path and its out-of-line twin, or two parallel switches must agree. A cross-reference comment is the cheapest guard against silent drift.
- **Evidence:**
  - `src/backend/parser/analyze.c:356-359` "Caution: when changing the set of statement types that have non-default processing here, see also stmt_requires_parse_analysis() and analyze_requires_snapshot()"; `:546` "This list should match stmt_requires_parse_analysis()"; `src/backend/parser/parse_expr.c:507` "If you find yourself changing this code, see also ExpandColumnRefStar."
  - `src/backend/parser/scan.l:9-10` the rules "must be kept in sync with src/fe_utils/psqlscan.l and src/interfaces/ecpg/preproc/pgc.l!"; `:200-201` "if you change the set of whitespace characters, fix scanner_isspace() to agree"; `src/backend/parser/gram.y:15247-15248` add new explicit operators "also to b_expr and to the MathOp list below".
  - `src/backend/executor/execExprInterp.c:1386-1387` "Also look at ExecEvalCoerceViaIOSafe() if you change anything here." paired with `:3141-3142` "If you change anything here, also look at the inline code for EEOP_IOCOERCE."; `src/backend/executor/execExpr.c:236` "short-circuit (here and in ExecQual)" paired with `src/include/executor/executor.h:532` "(here and in ExecInitQual)"; `src/backend/executor/execExpr.c:877` "(here and in ExecInitCheck)".
  - `src/backend/optimizer/plan/setrefs.c:1912-1914` "(If you change these rules, update create_append_path to match.)"; `src/backend/optimizer/util/pathnode.c:4086` "Keep this code in sync with path_is_reparameterizable_by_child()!" with the counterpart's contract stated at `:4378-4379` ("This must return true if and only if reparameterize_path_by_child() would succeed"); `src/backend/optimizer/plan/planmain.c:188` "This must match the similar stanza below."
  - `src/backend/tcop/pquery.c:342` "XXX be careful to keep this in sync with UtilityReturnsTuples"; `src/backend/tcop/utility.c:2042-2043` "there should be a case here for each case in ProcessUtility where "dest" is passed on"; `:541-542` "check that the documentation in event-trigger.sgml is kept up to date".
  - Not every pair is annotated at both ends: UtilityReturnsTuples points to ProcessUtility but not back to pquery.c.
  - Areas reached: A, D, F, G.
- **Check:** for duplicated lists, mirrored logic or parallel switches, the dependent copy carries a comment naming the other, and where either side can change first both do. Violation: a duplicated table or near-identical code block with no cross-reference.
- **Applies when:** logic is deliberately duplicated (for speed, symmetry, or across programs) or two places must agree and cannot share an implementation.
- **Don't apply when:** the duplication can be removed instead.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-DOC-004: Record why in comments: rejected alternatives and failed earlier designs, why a step comes where it does, why sharing a location is safe, and what tempting change would be wrong.

- **Rationale:** these reasons are not visible in the code, and a later maintainer's obvious improvement (reordering steps, skipping a "redundant" call, reverting to the simpler earlier design) is exactly the bug such comments prevent.
- **Evidence:**
  - `src/backend/rewrite/rewriteHandler.c:141-144`: "(In PostgreSQL 8.0, we did not do this processing ... That approach had horrible performance unfortunately ... O(N^2) in the nesting depth.)"; `:567-575` an "Annoying implementation restriction" with how it "could possibly be fixed"; `src/backend/rewrite/rewriteManip.c:1564-1566` "This could be built using replace_rte_variables ... but ... overly complicated"; `:1392-1395` "it might seem desirable to remove the PHV ... Currently we dare not".
  - `src/backend/executor/README:157-159`: target variables may not be shared "unless the results are only needed by steps executing before further usages"; `src/backend/executor/execExpr.c:1335-1341` "There's no danger in that, because the return value is guaranteed to be overwritten"; `:1575-1586` "it's safe to use the field's values[]/nulls[] entries as both the caseval source and the result address ... only because (1) ... (2)"; `:2839-2841`.
  - `src/backend/executor/nodeLimit.c:417-421` "think not to "optimize" by skipping ExecSetTupleBound ..."; `src/backend/executor/nodeNestloop.c:394-396` "MUST NOT be re-scanned from here"; `src/backend/executor/nodeMergejoin.c:873-874` "NB: must NOT do "extraMarks" here"; `src/backend/executor/nodeMaterial.c:120-123` the `eof_underlying` flag is "not optional, unfortunately".
  - `src/backend/optimizer/plan/planmain.c:264-269` "This must be done before join removal because ..."; `:309-311` "This has to be done after join removal ..."; `:322-325` "This must be done after finalizing equivalence classes"; `src/backend/optimizer/path/allpaths.c:617-618` "this can only happen after we've called set_cheapest()"; `src/backend/optimizer/plan/setrefs.c:1364-1367` "it is essential that we recurse into child plans AFTER ..."; `src/backend/optimizer/plan/planner.c:997-998`; `src/backend/optimizer/plan/setrefs.c:112-114` "probably not worth the trouble to try to improve on this estimate".
  - Areas reached: B, D, E, F.
- **Check:** non-obvious restrictions, order-dependent steps, shared result locations, and seemingly redundant calls or missing steps each carry a comment giving the reason or the alternative considered. Violations: an unexplained step whose correctness depends on its position, an "unsupported" error with no reason, or two writes to one location with no ordering argument.
- **Applies when:** always.
- **Don't apply when:** none.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-DOC-005: Mark known compromises with `XXX` (or `hack`, `kluge`), saying what the current behaviour is and what a cleaner design would be.

- **Rationale:** the marker shows which code is a deliberate workaround or known weak spot, is greppable, and records that the oddity is known and why it stays, so it is neither "fixed" blindly nor mistaken for an accident.
- **Evidence:**
  - `src/backend/parser/scan.l:200`: `XXX` on a sync obligation; search: 14 `XXX` comments in the in-scope parser files.
  - `src/backend/rewrite/rewriteManip.c:1103-1105`: "This is a hack ... Perhaps this can be cleaned up with redesigned querytrees."; `src/backend/rewrite/rewriteHandler.c:390` "(kluge!)", `:635-637` "KLUGE ALERT"; `src/backend/rewrite/rowsecurity.c:413-417` `XXX` explaining why USING quals are set up as WITH CHECK.
  - `src/backend/executor/execExpr.c:1225-1230`: "XXX: historically we've not called the function usage pgstat infrastructure - that seems inconsistent"; `src/backend/executor/execExprInterp.c:2650-2651` "XXX with some redesign of the CaseTestExpr mechanism, maybe we could get rid of this data shuffling?"; `:5512-5513` "XXX: It'd be great if this could be moved to the expression initialization phase".
  - `src/backend/optimizer/util/pathnode.c:3846-3848`: "XXX we don't bother to add eval costs of the offset/limit expressions ... just not worth the trouble."; `src/backend/optimizer/path/allpaths.c:213-215` "XXX if a table is self-joined, we will count it once per appearance ... ignore it for now."
  - Search: `XXX` occurs in every in-scope area (A 14, B 1, C 6, D 6, E 3, F 38, G 3).
  - Areas reached: A, B, D, F.
- **Check:** questionable behaviour kept on purpose carries a marker word and a reason, ideally with the better alternative. Violation: an obviously special-cased or inconsistent path with no flag.
- **Applies when:** a codebase carries known compromises that cannot be fixed now.
- **Don't apply when:** the compromise can be fixed at once, or an issue tracker is the single agreed place for such notes.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-DOC-006: Keep the design of a subsystem that spans many files in a README in its source directory, and refer to it from the code that depends on it.

- **Rationale:** design that spans many files (plan and state trees, expression compilation, memory management, outer-join identities, parameterised paths) has no natural home in one file's comments. A README beside the code is versioned with it, and code comments point there instead of repeating it.
- **Evidence:**
  - `src/backend/executor/README:3`, `:47` ("Plan Trees and State Trees"), `:81`, `:116`, `:193`, `:270` ("Memory Management"), `:289` ("Query Processing Control Flow"): the executor's model.
  - `src/backend/executor/execMain.c:2661`: "See backend/executor/README for some info about how this works."
  - `src/backend/executor/execExpr.c:17-19`: "See src/backend/executor/README for some background, specifically the "Expression Trees and ExprState nodes", "Expression Initialization", and "Expression Evaluation" sections."
  - `src/backend/optimizer/README:199` onward ("Valid OUTER JOIN Optimizations"), `:1164-1168` (all paths of one parameterisation have the same rowcount), `:1308-1311` (qual ordering "is handled in a single place by order_qual_clauses() in createplan.c").
  - `src/backend/optimizer/util/pathnode.c:424` "see discussion in src/backend/optimizer/README", `:444` "As noted in optimizer/README ..."; `src/backend/optimizer/path/allpaths.c:1853`.
  - `src/backend/parser/README:10-25`: the parser's file map (no in-scope parser code refers to it). The rewriter and tcop directories have no README.
  - Areas reached: C, D, F.
- **Check:** each major subsystem directory has a README covering cross-file design, and code that depends on that design points to the relevant section. Violations: the same long explanation copied into several function comments, or a cross-file invariant documented nowhere.
- **Applies when:** a subsystem whose design spans several files.
- **Don't apply when:** a module small enough that its file header can hold the whole design.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-DOC-007: Document each struct field where it is declared, with a tab-aligned trailing comment for a short note and a comment above the field for a longer one.

- **Rationale:** the meaning of each member (units, nesting depth, output flags, which list it parallels) is visible where the struct is defined, which is where a reader looks first.
- **Evidence:**
  - `src/include/parser/parse_node.h:188-196`: ParseState, `p_rtable; /* range table so far */`, a two-line trailing comment for `p_rteperminfos`.
  - `src/include/rewrite/rewriteManip.h:28-35`: every field of replace_rte_variables_context has a trailing comment ("(current) nesting depth", "have we inserted a SubLink?"); `src/include/rewrite/rowsecurity.h:20-26`.
  - `src/include/executor/tuptable.h:124-143`: TupleTableSlot fields with trailing comments; `src/include/nodes/execnodes.h:2141` `JoinState js; /* its first field is NodeTag */`.
  - `src/include/commands/explain_state.h:45-52`: ExplainState options, each with a trailing comment.
  - `src/include/nodes/pathnodes.h:302-315`: PlannerInfo uses comments above the fields instead ("/* the Query being planned */").
  - Measured share of struct fields with a trailing comment: parse_node.h 44/56, rewriteManip.h 5/5, rowsecurity.h 9/9, tuptable.h 19/25, execnodes.h 528/865, explain_state.h 29/31; pathnodes.h 209/590, where most fields carry a comment above instead. Small private context structs with self-evident fields are often left bare (`src/backend/rewrite/rewriteManip.c:29-32`).
  - Areas reached: A, B, C, G.
- **Check:** members of structs in headers have a comment, trailing and tab-aligned when short; non-obvious local structs too. Violation: undocumented fields in a public struct.
- **Applies when:** structs shared across files, especially long-lived state objects.
- **Don't apply when:** tiny private structs whose field names say everything.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGQUERY-DOC-008: When building a node or state struct, leave each field a later step fills at its zero or empty value, with a comment naming the step that fills it.

- **Rationale:** construction is split across passes (collation assignment, container-specific subscripting, a parent node's init, final costing); the comment shows that the omission is deliberate and says where to look, and zeroing allocators make "not set yet" a defined state.
- **Evidence:**
  - `src/backend/parser/parse_node.c:301` "refrestype is to be set by container-specific logic", `:303` "refcollid will be set by parse_collate.c", `:304`, `:306` "caller will fill if it's an assignment"; `:43-47` `palloc0_object`, then "Fill in fields that don't start at null/false/zero".
  - `src/backend/parser/parse_oper.c:821` "opcollid and inputcollid will be set by parse_collate.c", `:959`; search: "will be set by parse_collate" 17 times in the parser (7 in parse_expr.c, 4 in parse_func.c).
  - `src/backend/executor/nodeHash.c:437-440`: "these fields will be filled by ExecInitHashJoin()", then the fields set to NULL/false.
  - `src/backend/optimizer/util/pathnode.c:2499-2500`: "skip_mark_restore / materialize_inner will be set by final_cost_mergejoin"; `src/backend/optimizer/plan/createplan.c:5882`, `:5893`, `:5900`, `:5903`: fields "will be filled in by create_foreignscan_plan".
  - Areas reached: A, E, F.
- **Check:** in node builders, every field not assigned either has a correct zero default or a comment naming who sets it. Violation: a builder that leaves a field unset with no comment, so a reader cannot tell whether it was forgotten.
- **Applies when:** objects are filled in over several passes or by several modules.
- **Don't apply when:** objects are fully built by one constructor.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-DOC-009: Divide long planner source files into sections with full-width asterisk banner comments, some of which state a convention for the whole section.

- **Rationale:** planner files run to thousands of lines and group related functions (scan methods, join methods, node builders, dependency tracking). A banner marks each group, can be searched for, is easy to see when scrolling, and is the place to state a rule that holds for every function under it.
- **Evidence:**
  - `src/backend/optimizer/plan/setrefs.c:221-225` "SUBPLAN REFERENCES"; `:3689` "QUERY DEPENDENCY MANAGEMENT".
  - `src/backend/optimizer/plan/createplan.c:2771-2775` (base-relation scan methods); `:5541-5553` "PLAN NODE BUILDING ROUTINES", which states that these functions must never do their own cost calculations.
  - `src/backend/optimizer/util/pathnode.c:59` "MISC. PATH UTILITIES", `:1017` "PATH NODE CREATION ROUTINES"; `src/backend/optimizer/path/allpaths.c:4072` "PUSHING QUALS DOWN INTO SUBQUERIES", `:4809`.
  - `src/backend/optimizer/plan/planner.c:308-310`: banner on the entry point.
  - Search: all five in-scope planner files over 3,000 lines use these banners. Elsewhere only `src/backend/executor/execGrouping.c:51`, `:130` and `src/backend/executor/nodeAgg.c:4618` do; the long parser, rewriter, executor framework and tcop files do not.
  - Areas reached: F only (the banners in D and E are isolated and not the normal form there).
- **Check:** planner files over roughly 1,000 lines have section banners, and functions sit under the right one. Violation: a function placed under the wrong section, such as a node builder in the "join methods" section.
- **Applies when:** source files long enough to hold several distinct groups of functions.
- **Don't apply when:** files short enough to read in one sitting, or a codebase that splits such groups into separate files.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## TST: Testing and debug support

### PGQUERY-TST-001: Test query behaviour with golden files: a per-feature SQL script under `sql/` and its full echoed output under `expected/`, compared by diff, with alternate `_N.out` files only for legitimate environment variants.

- **Rationale:** the whole observable behaviour of a statement (result rows, plan shapes, notices, error messages, and for the rewriter the deparsed stored definitions) is checked at once, and an intended change is reviewed as a diff of the expected file. Internal trees such as the rewriter's output become visible through what the script prints. Variant files keep locale- or platform-dependent output out of the scripts themselves.
- **Evidence:**
  - `src/test/regress/pg_regress.c:1453-1501`: the driver diffs the result against `<test>.out`, then tries `<test>_0.out` to `<test>_9.out` and passes on any exact match, otherwise reports the shortest diff.
  - `doc/src/sgml/regress.sgml:822-913` (stated): variant comparison files are for "inherently" environment-dependent results, chosen by `resultmap` or best match, and should be used "only for variant results that you are willing to consider equally valid".
  - `src/test/regress/expected/select_having.out` and `select_having_1.out`: a query test whose only variant differs in collation-dependent row order and count; 34 `_N.out` files exist in `src/test/regress/expected/`, all for encoding, locale, compression or platform features.
  - `src/test/modules/test_rls_hooks/expected/test_rls_hooks.out:48-53` (echoed EXPLAIN and its plan), `:55-59` (echoed rows) and `:64-65` (echoed INSERT and its error), all in one file.
  - `src/test/modules/test_oat_hooks/expected/test_oat_hooks.out:16-18`: NOTICE lines recorded as expected output.
  - `src/test/modules/delay_execution/expected/partition-addition.out:3-26`: the isolation tester's output for one permutation, compared the same way.
  - `src/test/regress/sql/rules.sql:992-994`: `pg_get_viewdef` in three styles, so the stored rewrite rule is pinned in the expected file.
  - `src/test/regress/expected/updatable_views.out:184` ("cannot insert into view") and `src/test/regress/expected/rowsecurity.out:1705` ("infinite recursion detected in policy"): rewriter error cases kept in the golden output.
  - Areas reached: G only (test harness and test files); local.
- **Check:** every test script has an expected file holding its complete output; error cases appear as echoed statements followed by their ERROR lines; variants are separate `_N.out` files (or `resultmap` entries), never conditionals in the script. A violation is a test that asserts only a pass/fail flag where output could be compared, or a variant file added to hide a nondeterministic result.
- **Applies when:** a deterministic, text-producing system (query engine, compiler, formatter) whose behaviour can be printed.
- **Don't apply when:** output is nondeterministic and cannot be normalised.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-TST-002: Check a plan with `EXPLAIN (COSTS OFF)`, or through a filter that replaces numbers, so the expected file holds only plan shape, and run the same query next to it so the test also shows the rows it returns.

- **Rationale:** costs, row estimates, timings and buffer counts vary with platform and statistics, while plan shape is what the test is about; EXPLAIN itself ties unstable sections to the COSTS option so tests can drop them. Running the query beside its plan makes a plan change that keeps results right visible, and catches a plan that looks right but computes the wrong answer.
- **Evidence:**
  - Search: 2384 lines in `src/test/regress/sql/` start with `EXPLAIN` (any case); 2381 include `costs off`. The other three are an expected error (`foreign_data.sql:341`), a `\gdesc` (`psql.sql:157`) and a constant-false plan with no costs to vary (`inherit.sql:194`).
  - `src/test/regress/sql/explain.sql:9-33`: `explain_filter` "replace[s] changeable output details with fixed strings": numbers become `N`, Buffers and Planning lines are dropped.
  - `src/backend/commands/explain.c:643-650` (stated): JIT details are "Tied to es->costs because we don't want to display this in regression tests".
  - `src/test/regress/sql/rowsecurity.sql:280-281`, `:292-293`: `EXPLAIN (COSTS OFF)` after row-security rewriting (103 EXPLAIN lines in the file); `src/test/regress/sql/updatable_views.sql:209-210`: the same for auto-updatable view DML.
  - `src/test/regress/sql/subselect.sql:644-646`, `:653-655`, `:662-664`, `:671-676`, `:499-502`: `explain (costs off)` followed by the same SELECT.
  - `src/test/modules/test_rls_hooks/sql/test_rls_hooks.sql:61-63`, `:75-77`, `:89-91`: each hook policy shown as a plan and then as the rows it lets through.
  - Areas reached: G only (tests and `explain.c`); local.
- **Check:** every EXPLAIN in a test has COSTS OFF or is wrapped by a normalising filter; a test that asserts a plan shape for a semantics-changing transformation also runs the query. A violation is a raw EXPLAIN with costs in an expected file, or a plan-only test of a rewrite that would return wrong rows if broken.
- **Applies when:** tests that inspect planner or optimiser output.
- **Don't apply when:** the test is about the cost numbers themselves under fixed statistics, or the query is too expensive to run and its result is covered elsewhere.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-TST-003: Force the plan shape under test by switching planner options inside the test, and undo every switch: `RESET` it, set it back, or use `BEGIN; SET LOCAL ...; ROLLBACK;`.

- **Rationale:** the test exercises the intended executor path regardless of cost-model drift, and settings do not leak into later tests that run in the same session.
- **Evidence:**
  - `src/test/regress/sql/join.sql:605-622`: three `set enable_* = 0`, the EXPLAIN, then three `reset` in reverse order.
  - `src/test/regress/sql/explain.sql:92-98`: `begin; set local plan_cache_mode = force_generic_plan; ... rollback;`; `:142-161`: parallel costs zeroed inside a transaction, then rolled back.
  - `src/test/regress/sql/aggregates.sql:193-203`: `SET enable_partitionwise_aggregate = on` around one plan test, closed by `RESET`.
  - Search: `join.sql` has 31 `set enable_*` lines, 25 `reset enable_*` and 25 `begin;`/`rollback;` pairs; `aggregates.sql` has 17 `SET [LOCAL] enable_*` lines. A scan of both files finds every one undone before the file ends (by RESET, `to default`, setting it back on, or the end of its transaction).
  - Areas reached: G only; local.
- **Check:** every `SET` of a planner option in a test is matched by a `RESET` or a set-back, or is `SET LOCAL` inside a transaction that ends. A violation is a `SET enable_*` left in force at the end of a test block.
- **Applies when:** cost-based optimisers with switches that disable plan types.
- **Don't apply when:** the test's purpose is the default plan choice.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-TST-004: Make output deterministic: tests pin environment-dependent settings, and code that chooses or orders among alternatives compares costs with a fuzz factor, sorts stably and settles ties by a fixed rule.

- **Rationale:** regression tests compare output exactly. Exact float comparisons would let round-off pick different plans on different platforms, an unstable sort would reorder quals for no reason, and an unspecified policy order would change which error fires first; build or session options (JIT, I/O timing, float digits, cache clobbering, forced parallelism) would change the text. Fixed rules in the code and pinned settings in the tests keep one expected file valid everywhere.
- **Evidence:**
  - `src/backend/optimizer/util/pathnode.c:538-552` (stated): equal paths are settled by parallel safety, rows, then "a fuzzy cost comparison with very small fuzz limit. (We used to do an exact cost comparison, but that results in annoying platform-specific plan variations due to roundoff ...) If things are still tied, arbitrarily keep only the old path."; `:42-47` `STD_FUZZ_FACTOR 1.01`.
  - `src/backend/optimizer/plan/createplan.c:5389-5392` (stated): "We don't use qsort() because it's not guaranteed stable for equal keys"; `src/backend/optimizer/README:1313-1316`: the qual sort is stable "so that we don't reorder clauses without a clear reason".
  - `src/backend/optimizer/plan/setrefs.c:2277-2284` (stated): among alternative subplans, "In event of exact equality of estimates, we prefer the later plan".
  - `src/backend/rewrite/rowsecurity.c:623-627`, `:639-645`, `:671-682`: restrictive policies, built-in and hook-supplied, are sorted by name "so that any WCOs they generate are checked in a well-defined order"; `:686-700` the comparator also orders NULL names.
  - `src/backend/commands/explain.c:816-822` (stated): the query identifier is not printed under `compute_query_id = regress` "to keep stable the results generated by regression test suites".
  - `src/test/regress/sql/explain.sql:55-60`: `set jit = off` and `set track_io_timing = off`, each with its reason; `src/test/regress/sql/aggregates.sql:8-9`: `SET extra_float_digits = 0` "because operations may not be bit-exact".
  - `src/test/modules/test_oat_hooks/sql/test_oat_hooks.sql:1-4`: `SET debug_discard_caches = 0` with the reason; `src/test/modules/test_oat_hooks/test_oat_hooks.c:233-237`: audit NOTICEs only from the leader "even if run with debug_parallel_query = regress".
  - Areas reached: B (`rowsecurity.c`), F (`pathnode.c`, `createplan.c`, `setrefs.c`), G (`explain.c` and the tests); core.
- **Check:** every comparison that picks between alternatives whose order shows in output uses a tolerance for floats, a stable sort, and a documented tie rule; a test whose output depends on a build or session option sets that option itself, with a comment, and hook modules do not emit output from parallel workers. A violation is `qsort` over items that can compare equal and whose order is visible, or a test that passes only under the default configuration.
- **Applies when:** output is golden-tested and choices depend on floating-point estimates or unordered collections.
- **Don't apply when:** any valid output is acceptable and tests check semantics only.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-TST-005: Drop the roles and other installation-wide objects a test script creates before it ends, comment any object left on purpose with its consumer, and start with `DROP ... IF EXISTS` where a failed earlier run could have left them.

- **Rationale:** roles outlive the test database and are shared by every database in the installation, so a leftover role breaks a re-run or a parallel group; deliberate leftovers serve later tests (pg_dump/pg_restore checks) and need saying so.
- **Evidence:**
  - `src/test/regress/sql/rowsecurity.sql:5-20`: "Clean up in case a prior regression run failed": `DROP USER/ROLE/SCHEMA ... IF EXISTS` under `client_min_messages = warning`.
  - `src/test/regress/sql/rowsecurity.sql:2667-2676`: drops all seven roles, then "Arrange to have a few policies left over, for testing pg_dump/pg_restore".
  - `src/test/modules/test_rls_hooks/sql/test_rls_hooks.sql:171-176`: drops its tables and both roles at the end.
  - `src/test/regress/sql/updatable_views.sql:594-596` with `:1037-1039`, and `src/test/regress/sql/rules.sql:1425` with `:1462`: roles created and dropped within the same script.
  - `src/test/modules/delay_execution/specs/partition-addition.spec:14-17`: a `teardown` block drops what `setup` created.
  - Search: 60 scripts in `src/test/regress/sql/` create 237 distinct roles; a name search finds a `DROP` for all but 23 in the same script. Only six scripts (`rowsecurity`, `privileges`, `foreign_data`, `object_address`, `alter_table`, `alter_generic`) carry the prior-run cleanup, so the `IF EXISTS` preamble is used where earlier failures are expected, not everywhere. Ordinary tables are often left in place (`join.sql` creates 98, drops 18), since each run starts from a fresh database.
  - Areas reached: G only; local.
- **Check:** each role created in a script is dropped by its end, and any deliberate leftover is commented with the test that uses it. A violation is a role left behind silently.
- **Applies when:** tests share an installation or cluster-wide namespace.
- **Don't apply when:** each test gets a fresh installation.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-TST-006: Test an extension hook with a minimal module under `src/test/modules/` that installs it in `_PG_init`, saves and chains to any previous hook, stays inert until a GUC turns it on, and makes its firing visible in the expected output.

- **Rationale:** a hook has no in-core caller, so without a module it would go untested; the module proves the hook is reachable and stackable and doubles as the reference example for extension authors. Default-off GUCs let it load quietly before the test starts, and NOTICEs or plan output make the firing order part of the golden file.
- **Evidence:**
  - `src/test/modules/test_oat_hooks/README:7-21` (stated): hooks registered on load, GUCs "default to permissive/quiet", output compared "to verify that the hooks behaved and fired in the order" expected.
  - `src/test/modules/test_oat_hooks/test_oat_hooks.c:212-226`: saves and installs four hooks, among them `ExecutorCheckPerms_hook` and `ProcessUtility_hook`; `:361-364`: forwards to the next hook; `:149-153`: the audit GUC defaults to false; `:238-248`: firing reported as NOTICE.
  - `src/test/modules/delay_execution/delay_execution.c:35-36` ("Save previous planner hook user to be a good citizen"), `:48-53` (calls the previous hook or `standard_planner`), `:75-96` (GUC defaults to 0, "Zero disables the delay"; hook installed in `_PG_init`).
  - `src/test/modules/test_rls_hooks/test_rls_hooks.c:31-38`: `_PG_init` sets both row-security hooks; `src/test/modules/test_rls_hooks/Makefile:7-9`: "example use of RLS hooks", `REGRESS = test_rls_hooks`; `src/test/modules/test_rls_hooks/sql/test_rls_hooks.sql:1`: `LOAD`. Exception: this module overwrites the hooks without saving or chaining, and has no GUC; its effect shows as plan filters and RLS errors rather than NOTICEs.
  - Hooks exercised: `src/backend/rewrite/rowsecurity.c:86-87`, `src/backend/executor/execMain.c:76`, `src/backend/optimizer/plan/planner.c:74`, `src/backend/tcop/utility.c:71`.
  - Search: the in-scope `.c` files declare 21 `*_hook` variables; the in-scope test modules install 5 of them (both RLS hooks, `ExecutorCheckPerms_hook`, `planner_hook`, `ProcessUtility_hook`). Most hooks (`post_parse_analyze_hook`, the `Executor*_hook`s, `create_upper_paths_hook`, the EXPLAIN hooks) have no such module.
  - Areas reached: G (the modules); the pattern is a property of the test modules and covers a minority of the hooks in B, C and F, so it is not the normal form there; local.
- **Check:** a hook test module saves the previous hook value before installing its own and calls it (or the `standard_` function) on every path, defaults every behaviour-changing GUC to off, and has a script that `LOAD`s it and shows the hook's effect in expected output. A violation is a test module that clobbers a hook other modules may have set, or one that changes behaviour as soon as it is loaded.
- **Applies when:** a system offers plug-in hooks with no in-core user.
- **Don't apply when:** the hooks are already exercised by in-core callers.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-TST-007: When a component's correctness is hard to see end-to-end, expose it directly to SQL from a test module and cross-check each answer it gives against brute-force evaluation over every input.

- **Rationale:** a predicate prover's claims can be checked mechanically by running both expressions over every combination of values; a disagreement is a proven bug, reported as a WARNING that shows up in the expected-output diff. Constructing planner-level tests that prove the same thing is hard.
- **Evidence:**
  - `src/test/modules/test_predtest/README:4-9` (stated): direct application of `predicate_implied_by()`/`predicate_refuted_by()` because "it can be difficult to construct end-to-end test cases"; `:21-28`: the query is also executed to give "a mechanical cross-check".
  - `src/test/modules/test_predtest/test_predtest.c:104-117`: truth-table checks for strong and weak implication and refutation over the executed rows; `:185-195`: "Issue warning if any proof is demonstrably incorrect"; `:120-134`: a self-check of the observed results, whose failure would be a bug in the test module or expression evaluation.
  - `src/test/modules/test_predtest/sql/test_predtest.sql:7-15`: a table holding all 81 combinations of four three-valued booleans.
  - Areas reached: G only (the component tested, `optimizer/util/predtest.c`, is outside the set's planner files); local.
- **Check:** an internal decision procedure has a white-box harness callable from tests, and the test data covers the full input space where that is feasible. A violation is an inference engine tested only through incidental planner output.
- **Applies when:** logic components with small, enumerable input domains.
- **Don't apply when:** the input space is too large to enumerate and no oracle exists.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGQUERY-TST-008: Test races between pipeline stages with a hook-controlled pause (take and release an advisory lock after planning) driven from an isolation-tester spec, never with sleeps.

- **Rationale:** concurrent DDL between planning and execution can then be reproduced deterministically: the second session holds the lock, the first blocks exactly at the stage boundary, the DDL runs, and the lock is released.
- **Evidence:**
  - `src/test/modules/delay_execution/delay_execution.c:6-11` (stated): the delay "allows an isolationtester script to reliably test behaviors where some specified action happens in another backend between parsing and execution"; `:56-67`: lock, unlock, then `AcceptInvalidationMessages`.
  - `src/test/modules/delay_execution/specs/partition-addition.spec:26-38`: the session steps and the permutation `s2lock s1exec s2addp s2unlock`.
  - `src/test/modules/delay_execution/specs/partition-removal-1.spec:46-58`: seven permutations interleaving partition detach with a blocked query.
  - `src/test/modules/delay_execution/Makefile:10-11`: both specs registered as `ISOLATION` tests; no `pg_sleep` in either spec.
  - Areas reached: G only; local.
- **Check:** concurrency tests synchronise on explicit locks, barriers or injection points. A violation is a race test that uses `pg_sleep` for ordering.
- **Applies when:** testing behaviour under concurrent changes between stages of a pipeline.
- **Don't apply when:** purely single-session behaviour.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGQUERY-TST-009: Install run-time instrumentation (EXPLAIN ANALYZE counts, timings, memory, per-worker statistics, executor stats and trace probes) only when it is requested, through the framework rather than each operator, so uninstrumented queries pay nothing.

- **Rationale:** every node is measured the same way without writing timing code of its own; internal decisions such as qual filtering, rebatching and spilling become visible to users and to SQL-level tests; and a query that did not ask for instrumentation does no extra work.
- **Evidence:**
  - `src/backend/commands/explain.c:516-526`: the instrument options are built from EXPLAIN's ANALYZE, TIMING, BUFFERS, WAL and IO options; `src/backend/executor/execMain.c:250` copies them into `es_instrument`.
  - `src/backend/executor/execProcnode.c:414-417`: `InstrAllocNode` only when `es_instrument` is set; `:464-467`: the instrumenting wrapper is installed only if the node has instrumentation, otherwise the real function is called directly.
  - `src/backend/executor/instrument.c:172-191` (stated): "By keeping this a separate function, we avoid overhead in the normal case where no instrumentation is wanted."
  - `src/include/nodes/execnodes.h:1280-1295`: `InstrCountTuples2`, `InstrCountFiltered1/2` test `instrument` first; used at `src/include/executor/execScan.h:246`, `src/backend/executor/nodeNestloop.c:195`, `:244`, `:247`, `nodeMergejoin.c:836-839`, `nodeHashjoin.c:635-638`, `nodeIndexscan.c:149`.
  - `src/backend/executor/execAmi.c:80-82`: a rescan closes the instrumentation loop only if instrumentation exists.
  - `src/backend/executor/nodeHash.c:108-119`: Hash, not called through `ExecProcNode`, drives `InstrStartNode`/`InstrStopNode` itself; `:520`, `:532` keep `nbuckets_original`/`nbatch_original`; `:216-219` track `spacePeak` "reported in EXPLAIN ANALYZE".
  - `src/backend/executor/nodeSort.c:445-456`: the shared per-worker array is allocated only when instrumenting ("don't need this if not instrumenting or no workers") and zeroed; `:173-181`: a worker fills its own slot indexed by `ParallelWorkerNumber`; `:480-494`: the leader copies the array to private memory in `ExecSortRetrieveInstrumentation`. Same at `nodeSeqscan.c:315-326` and `:520-534`, `nodeAgg.c:4440-4449`; `nodeIndexscan.c:807-821` accumulates instead of copying because workers can be restarted on rescan.
  - `src/test/regress/sql/join_hash.sql:11-53`: reads "Original Hash Batches" and "Hash Batches" from `explain (analyze, format 'json')` to test batch growth.
  - `src/backend/tcop/pquery.c:700`, `:840`: `TRACE_POSTGRESQL_QUERY_EXECUTE_START/DONE` probes paired around `PortalRun`; `:706-711`, `:837-838`: `log_executor_stats` gates `ResetUsage`/`ShowUsage`, with multi-query portals logging per query at `:1227-1230`, `:1289-1292`.
  - Areas reached: C (`execProcnode.c`, `instrument.c`, `execAmi.c`, `execnodes.h`), E (`nodeHash.c`, `nodeSort.c`, `nodeSeqscan.c`, join nodes), G (`explain.c`, `pquery.c`, `join_hash.sql`); core.
- **Check:** observability is attached by the framework, switchable per query, and adds no work when off: counters are behind a test of the node's `instrument` pointer, shared per-worker space is allocated only when instrumenting, and start/end probes pair on every path. A violation is timing code inside an individual operator's tuple loop, a counter updated unconditionally, or workers writing one shared counter without per-worker slots.
- **Applies when:** engines that expose per-operator profiling or must test adaptive behaviour that results do not show.
- **Don't apply when:** there is no profiling interface.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGQUERY-TST-010: Put named injection points at rare or concurrency-sensitive branches so tests can pause there or force the branch, using `INJECTION_POINT` macros that compile to nothing without `USE_INJECTION_POINTS` and wrapping any extra test-only logic in that `#ifdef`.

- **Rationale:** spill, partitioning and conflict paths only run under memory pressure or races, which are slow and flaky to reproduce; a named point lets a test stop a backend exactly there or force the branch with small data, at no cost in production builds.
- **Evidence:**
  - `src/include/utils/injection_point.h:30-40`: without `USE_INJECTION_POINTS` the macros expand to `((void) name)` or `false`.
  - `src/backend/executor/execIndexing.c:931`: "check-exclusion-or-unique-constraint-conflict" before the conflict fetch; `:981-984`: a second point, with its condition, inside `#ifdef USE_INJECTION_POINTS`.
  - `src/backend/executor/execPartition.c:738`: a point after `get_partition_ancestors` during partition routing setup.
  - `src/backend/executor/nodeAgg.c:1891-1900`: under `#ifdef USE_INJECTION_POINTS`, forces `do_spill` after 1000 groups when "hash-aggregate-spill-1000" is attached; `:1925` "hash-aggregate-enter-spill-mode"; `:2757` "hash-aggregate-process-batch"; `:3008-3013` forces a single partition; `:1503-1507` "hash-aggregate-oversize-table".
  - `src/test/modules/injection_points/sql/hashagg.sql:6-16`: attaches the hash-aggregate points and runs over 5100 rows (the injection_points module is outside the set and shows the consumer).
  - Search: no injection points in the in-scope parser, rewriter, expression, planner or portal files.
  - Areas reached: C (`execIndexing.c`, `execPartition.c`), E (`nodeAgg.c`); local.
- **Check:** paths reachable only under races or resource pressure have an injection point and a test that uses it; any logic beyond the bare macro is inside `#ifdef USE_INJECTION_POINTS`. A violation is a spill or race path tested only by tiny memory limits or sleeps.
- **Applies when:** concurrent servers or resource-adaptive operators with hard-to-reach code paths.
- **Don't apply when:** the branch can be reached cheaply through normal inputs.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGQUERY-TST-011: Keep developer trace output and walker self-tests behind a named compile-time symbol, so they compile to nothing in normal builds, and put every piece of such code, its includes and prototypes too, inside the same `#ifdef`.

- **Rationale:** trace points and coverage self-tests stay in the code ready to switch on with a `-D` flag when debugging a node's state machine or a new node type, without costing anything in production builds. The coverage self-test runs over every statement of the kinds it supports, so the existing regression suite finds missing node types without extra test SQL.
- **Evidence:**
  - `src/backend/parser/analyze.c:103-105`: the prototype under `#ifdef DEBUG_NODE_TESTS_ENABLED`; `:331-354`: when `Debug_raw_expression_coverage_test` is set, runs `raw_expression_tree_walker` over SELECT/INSERT/UPDATE/DELETE/MERGE only, closed by `#endif /* DEBUG_NODE_TESTS_ENABLED */`; `:3742-3760`: the callback, with the reason (stated). `src/include/pg_config_manual.h:328-345` turns the symbol on in assert-enabled builds.
  - `src/backend/parser/gram.y:3`: `/*#define YYDEBUG 1*/` kept as the switch for bison tracing.
  - `src/include/executor/execdebug.h:23-31` (stated: "we can use -D compiler options to enable features"), `:69-79`, `:85-95`, `:101-128`: `NL1_printf`/`ENL1_printf`, `SO1_printf`, `MJ_printf`, `MJ_dump` and friends defined empty unless `EXEC_NESTLOOPDEBUG`, `EXEC_SORTDEBUG` or `EXEC_MERGEJOINDEBUG` is defined; `:6-7` notes newer code tends to use `elog()` instead.
  - `src/backend/executor/nodeNestloop.c:79`, `:108`, `:116` and `nodeSort.c:63-64`, `:82-83`: trace calls left in place; `nodeMergejoin.c:540-589`: tuple-dump functions inside `#ifdef EXEC_MERGEJOINDEBUG`, used at `:635`; `nodeHash.c:552-555`, `:1079-1082`, `:1194-1197`: `#ifdef HJDEBUG` printf blocks.
  - `src/backend/optimizer/plan/planner.c:37-39`: `#include "nodes/print.h"` only under `OPTIMIZER_DEBUG`; `:1457-1460`: prints the qual after `canonicalize_qual()`; `src/backend/optimizer/path/allpaths.c:31-33`, `:622-624`: the same include guard and `pprint(rel)`; further blocks at `:4051`, `:5143`.
  - Areas reached: A (`analyze.c`, `gram.y`), E (`execdebug.h` and nodes), F (`planner.c`, `allpaths.c`); core.
- **Check:** trace printing and debug self-tests are inside the module's debug symbol, as are any includes and prototypes used only by them, and the `#endif` names the symbol where the block is long. A violation is an unconditional `printf`/`pprint`, an always-on include used only by debug code, or a runtime flag tested on every tuple.
- **Applies when:** C code with generic walkers or hot loops that occasionally need detailed tracing.
- **Don't apply when:** a structured logging framework with near-zero disabled cost is available.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGQUERY-TST-012: Provide settings that force rarely used machinery into ordinary query runs, with a regress variant that keeps expected output unchanged.

- **Rationale:** parallel query would otherwise be exercised only by queries large enough to choose it. `debug_parallel_query` adds a single-copy Gather on top of every plan where that is safe, so the whole regression suite runs through the parallel machinery; the `regress` value marks that Gather invisible, so EXPLAIN output, and therefore the expected files, stay the same.
- **Evidence:**
  - `src/backend/optimizer/plan/planner.c:447-460` (stated): with `debug_parallel_query` on or regress, "we impose parallel mode whenever it's safe to do so".
  - `src/backend/optimizer/plan/planner.c:562-589`: "Optionally add a Gather node for testing purposes"; `gather->invisible = (debug_parallel_query == DEBUG_PARALLEL_REGRESS)`; the initPlan case is skipped under regress to avoid "cosmetic breakage of regression tests".
  - `src/backend/optimizer/plan/planmain.c:160-166`: the Result-only shortcut still checks parallel safety "if debug_parallel_query is on".
  - `src/backend/commands/explain.c:795-806` (stated): an invisible Gather is skipped and per-worker detail hidden "to get the same results as running the same tests with debug_parallel_query=off"; `:4069-4072` tolerates a missing scan descriptor under regress.
  - Areas reached: F (`planner.c`, `planmain.c`), G (`explain.c`); local.
- **Check:** for each major execution mode the normal test workload rarely reaches, there is a debug setting that forces it, and a variant of it that leaves expected output unchanged. A violation is an execution mode reachable only through particular data sizes.
- **Applies when:** behaviour chosen by cost or size thresholds that small test inputs never cross.
- **Don't apply when:** every path is reachable from small, deterministic test inputs.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGQUERY-TST-013: Keep in the final plan the information only EXPLAIN and debugging use: realistic targetlists on nodes that do not project, estimated costs, and records of nodes removed during fix-up.

- **Rationale:** EXPLAIN is the main tool for inspecting and testing the planner, so the plan seen in tests must reflect the planner's decisions even where the executor ignores the data ("wrong varnos are very confusing").
- **Evidence:**
  - `src/backend/optimizer/plan/setrefs.c:922-929` (stated): "Even though the targetlist won't be used by the executor, we fix it up for possible use by EXPLAIN (not to mention ease of debugging --- wrong varnos are very confusing)".
  - `src/backend/optimizer/plan/setrefs.c:2828-2831` (stated): `set_dummy_tlist_references`: "Although the executor doesn't care at all what's in the tlist, EXPLAIN needs it to be realistic."
  - `src/backend/optimizer/plan/createplan.c:5421-5424` (stated): cost and size copied from Path to Plan: "The executor usually won't use this info, but it's needed by EXPLAIN."
  - `src/backend/optimizer/plan/setrefs.c:3883-3885` (stated): `record_elided_node` keeps details of removed nodes "for the benefit of code trying to reconstruct planner decisions from examination of the final plan tree".
  - Areas reached: F only; local.
- **Check:** any transform that removes or rewrites plan nodes keeps or records what EXPLAIN shows. A violation is an optimisation that leaves EXPLAIN output wrong or misleading, such as an unfixed targetlist on a non-projecting node.
- **Applies when:** a plan or IR inspector is the main debugging and test tool.
- **Don't apply when:** nobody inspects the intermediate representation.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGQUERY-TST-014: When an optimisation rewrites runtime data into an opaque form, provide one exported accessor that maps it back to its readable form, and make checkers and other evaluators use it instead of the raw field.

- **Rationale:** direct threading overwrites each step's opcode with a jump address. A reverse lookup (`ExecEvalStepOp`) lets validation such as `CheckExprStillValid` and other evaluators inspect the program without knowing how it was readied.
- **Evidence:**
  - `src/backend/executor/execExprInterp.c:442-444` (stated): opcodes are replaced with addresses; "(Use ExecEvalStepOp() to get back the opcode.)"
  - `src/backend/executor/execExprInterp.c:2947-2957`: the reverse table built once and sorted for `bsearch`.
  - `src/backend/executor/execExprInterp.c:2963-2988` (stated): "When direct-threading is in use, ExprState->opcode isn't easily decipherable. This function returns the appropriate enum member."; falls through to the raw opcode when not threaded.
  - `src/backend/executor/execExprInterp.c:2335`: `CheckExprStillValid` switches on `ExecEvalStepOp(state, op)`.
  - `src/include/executor/execExpr.h:842`: exported for other modules (the JIT provider calls it, as the shape of that hook).
  - Areas reached: D only; local.
- **Check:** wherever data is rewritten into an opaque form for speed, an accessor exists to recover the meaningful value, and inspection code calls it rather than reading the raw field. A violation is a checker that switches on `op->opcode` directly.
- **Applies when:** runtime representations are rewritten for speed.
- **Don't apply when:** the representation is never transformed.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language
