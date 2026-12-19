# postgres query: the chosen core

This is the third PostgreSQL set (pass 3 in `standards/postgres/SCOPE.md`). It covers the **query
pipeline**: how a SQL string becomes a parse tree, how the analyser and rewriter turn it into a
query tree, how the planner chooses a plan, and how the executor runs it, on one platform (Linux).
It is extracted from its own files alone and does not draw on the other postgres sets. Its rule
IDs start `PGQUERY-`.

Source: `~/Documents/opensource/postgres/postgresql-19.0`, PostgreSQL 19.0 release tarball (no git
history). All paths below are relative to that directory; backend paths are under `src/backend/`,
with their headers under `src/include/`.

## What is in

About 72,000 lines of code (`scc`, without comments or blanks; 125,000 lines in all) in the `.c`
files listed below, plus their headers, the grammar (sampled) and the `README` files in their
directories.

| Area | What | Files |
|---|---|---|
| A parser and analysis | The raw parser and lexer, parse analysis of statements, range tables, target lists, clauses, expressions, function and operator resolution, types | `parser/` `parser.c`, `scan.l`, `gram.y` (sampled), `analyze.c`, `parse_node.c`, `parse_relation.c`, `parse_target.c`, `parse_clause.c`, `parse_expr.c`, `parse_func.c`, `parse_oper.c`, `parse_type.c`, README |
| B rewriter | View and rule expansion, query-tree manipulation, rule definition, row-level security | `rewrite/` `rewriteHandler.c`, `rewriteManip.c`, `rewriteDefine.c`, `rowsecurity.c`, `rewriteSupport.c`, `rewriteRemove.c` |
| C executor framework | Executor start, run and end, node dispatch, executor state and utilities, tuple slots, rescans, index maintenance on insert, instrumentation, partition routing | `executor/` `execMain.c`, `execProcnode.c`, `execUtils.c`, `execTuples.c`, `execAmi.c`, `execScan.c`, `execJunk.c`, `execIndexing.c`, `instrument.c`, `execCurrent.c`, `execPartition.c` (sampled), README |
| D expression evaluation | Compiling expressions into step programs and interpreting them, set-returning functions, grouping hash tables | `executor/` `execExpr.c`, `execExprInterp.c`, `execSRF.c`, `execGrouping.c` |
| E executor nodes | A representative set of plan nodes: scans, sort and material, limit, result, append, the three join methods with the hash table, aggregation, subplans, row locking, unique | `executor/node*.c` for SeqScan, IndexScan, Sort, Material, Limit, Result, Append, NestLoop, HashJoin, Hash, MergeJoin, Agg (sampled), SubPlan, LockRows, Unique |
| F planner | The planner's top level, path generation for base relations, path nodes, turning paths into plans, final plan fix-up | `optimizer/plan/` `planner.c` (sampled), `planmain.c`, `createplan.c` (sampled), `setrefs.c`; `optimizer/path/allpaths.c`; `optimizer/util/pathnode.c`; `optimizer/README` |
| G portals, utility dispatch and tests | Portal execution and destinations, the utility-statement dispatcher, EXPLAIN, prepared statements and cursors; and the tests for the pipeline: the regression suite's query tests, and the test modules that hook into it | `tcop/pquery.c`, `utility.c` (sampled), `dest.c`; `commands/explain.c` (sampled), `prepare.c`, `portalcmds.c`; `src/test/regress/sql/` and `expected/` (sampled: joins, aggregates, subselects, rules, row security, EXPLAIN), `src/test/modules/` `test_rls_hooks`, `test_oat_hooks`, `delay_execution`, `test_predtest`, `test_parser` |

## What is out, and why

| Left out | Why |
|---|---|
| The runtime infrastructure, the storage engine and transactions | The first and second postgres sets; here only the hooks into them are described |
| The rest of `commands/` (DDL) and `parse_utilcmd.c` | Large and repetitive; one command family would not stand for the pipeline |
| The rest of the planner (cost model, join search, equivalence classes, subquery planning, prep) and the genetic optimiser | Searched for evidence, not read; the files above show the planner's shape |
| The other executor nodes, parallel query, JIT, `spi.c`, `functions.c` | Variations on the nodes in scope, or separate subsystems |
| `utils/adt/` data types and `utils/cache/` | Outside the pipeline |
| Client programs, `contrib/`, the procedural languages, other platforms | Outside the server, or another platform |

Where in-scope code calls into a left-out part, the rules describe the hook, not the left-out code.
