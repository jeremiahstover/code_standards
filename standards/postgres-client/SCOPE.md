# postgres client: the chosen core

This is the fourth PostgreSQL set (pass 4 in `standards/postgres/SCOPE.md`). It covers the
**client side**: the libpq client library (connections, the wire protocol, authentication and
encryption), the psql interactive terminal, and the frontend utility code they share, on one
platform (Linux, with OpenSSL). It is extracted from its own files alone and does not draw on the
other postgres sets. Its rule IDs start `PGCLIENT-`.

Source: `~/Documents/opensource/postgres/postgresql-19.0`, PostgreSQL 19.0 release tarball (no git
history). All paths below are relative to that directory and under `src/` unless stated.

## What is in

About 63,000 lines of code (`scc`, without comments or blanks; 92,000 lines in all) in the files
listed below.

| Area | What | Files |
|---|---|---|
| A libpq connections | Connection setup and option parsing, the connection state machine, the low-level I/O buffer layer, cancellation, the public and internal headers, the expandable string buffer | `interfaces/libpq/` `fe-connect.c` (sampled), `fe-misc.c`, `fe-cancel.c`, `libpq-fe.h`, `libpq-int.h`, `pqexpbuffer.c`/`.h` |
| B libpq queries and protocol | Query execution in its blocking, asynchronous and pipeline forms, results, the version 3 protocol messages, large objects, protocol tracing, events | `interfaces/libpq/` `fe-exec.c`, `fe-protocol3.c`, `fe-lobj.c`, `fe-trace.c`, `libpq-events.c`/`.h`, `fe-print.c` |
| C libpq authentication and security | Password, SCRAM and GSSAPI authentication, the transport-security layer and its OpenSSL and GSSAPI implementations, and the shared SCRAM, SASLprep, hash and base64 code | `interfaces/libpq/` `fe-auth.c`, `fe-auth-scram.c`, `fe-secure.c`, `fe-secure-common.c`, `fe-secure-openssl.c`, `fe-secure-gssapi.c`, `fe-gssapi-common.c`; `common/` `scram-common.c`, `saslprep.c`, `cryptohash_openssl.c`, `hmac_openssl.c`, `base64.c` |
| D psql core | Start-up and option handling, the main loop, backslash commands, query sending and result handling, input and prompts, variables, COPY and large-object commands, help, and the SQL and backslash lexers | `bin/psql/` `startup.c`, `mainloop.c`, `command.c` (sampled), `common.c`, `input.c`, `prompt.c`, `variables.c`, `settings.h`, `help.c`, `copy.c`, `large_obj.c`, `psqlscanslash.l`; `fe_utils/psqlscan.l`, `conditional.c` |
| E psql describe, completion and printing | The `\d` family of describe commands, tab completion, crosstab view, and the table printer | `bin/psql/` `describe.c` (sampled), `tab-complete.in.c` (sampled), `crosstabview.c`; `fe_utils/` `print.c`, `mbprint.c` |
| F shared frontend utilities | String quoting and escaping, option and connection helpers, parallel connection slots, cancel handling, frontend memory and logging, file utilities, the JSON parser, encodings, executable lookup, random numbers, compression specs | `fe_utils/` `string_utils.c`, `simple_list.c`, `option_utils.c`, `parallel_slot.c`, `cancel.c`, `connect_utils.c`, `query_utils.c`, `recovery_gen.c`; `common/` `fe_memutils.c`, `logging.c`, `file_utils.c`, `jsonapi.c`, `wchar.c`, `encnames.c`, `exec.c`, `pg_prng.c`, `ip.c`, `compression.c`, `controldata_utils.c`, `config_info.c`, `username.c`, `rmtree.c` |
| G tests | libpq's TAP tests and test clients, the libpq pipeline, escaping, JSON-parser and SASLprep test modules, psql's TAP tests, and the SSL and authentication suites | `interfaces/libpq/t/`, `interfaces/libpq/test/`; `test/modules/` `libpq_pipeline`, `test_escape`, `test_json_parser`, `test_saslprep`; `bin/psql/t/`; `test/ssl/`, `test/authentication/` (sampled) |

## What is out, and why

| Left out | Why |
|---|---|
| The server side (runtime infrastructure, storage, query pipeline) | The first three postgres sets |
| `src/common/` files the first set read (`stringinfo.c`, `psprintf.c`, `hashfn.c`) | Already covered there |
| OAuth (`fe-auth-oauth.c`, `libpq-oauth`), the non-OpenSSL crypto fallbacks (`md5.c`, `sha1.c`, `sha2.c` and the like), the Unicode tables, `d2s.c`/`f2s.c`, the archive streamers, backup manifests | Separate features or alternative builds; one TLS library and one crypto path stand for them |
| The other client programs (`pg_dump`, `pgbench`, `initdb`, `pg_basebackup` and so on), ECPG | Programs built on this code, not the code itself |
| Windows support (`win32*.c`, `pthread-win32.c`) and other platforms' branches | One platform |

Where in-scope code calls into a left-out part, the rules describe the hook, not the left-out code.
