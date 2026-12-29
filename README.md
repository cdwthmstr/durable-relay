<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/cdwthmstr/durable-relay"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/cdwthmstr/durable-relay/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/cdwthmstr/durable-relay/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="cdwthmstr/durable-relay star, fork and clone history" src="https://opensourceads.com/api/widget/cdwthmstr/durable-relay/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/cdwthmstr/durable-relay"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/cdwthmstr/durable-relay/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/cdwthmstr/durable-relay/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="cdwthmstr/durable-relay sponsor" src="https://opensourceads.com/api/widget/cdwthmstr/durable-relay/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/cdwthmstr/durable-relay/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/cdwthmstr/durable-relay/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/cdwthmstr/durable-relay/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">
  <img src="assets/honker-logo.png" width="120" alt="honker logo" /><br/>durable-relay
</h1>

<p align="center">SQLite extension and language bindings that add Postgres-style NOTIFY/LISTEN, durable queues, streams, pub/sub, and a scheduler to a single SQLite file.</p>

<p align="center">
  <a href="https://github.com/cdwthmstr/durable-relay"><img src="https://img.shields.io/github/stars/cdwthmstr/durable-relay?style=social" alt="GitHub stars" /></a>
  <img src="https://img.shields.io/github/last-commit/cdwthmstr/durable-relay" alt="Last commit" />
  <img src="https://img.shields.io/github/issues/cdwthmstr/durable-relay" alt="Open issues" />
  <img src="https://img.shields.io/github/languages/top/cdwthmstr/durable-relay" alt="Top language" />
</p>

## Table of Contents

- [About this repository](#about-this-repository)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start](#quick-start)
- [Usage](#usage)
  - [Python example](#python-example)
  - [SQL extension](#sql-extension)
  - [Fenced completion](#fenced-completion-attempt-token)
- [Design notes](#design-notes)
- [Bindings](#bindings)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## About this repository

This repository, `cdwthmstr/durable-relay`, mirrors the upstream project
[russellromney/honker](https://github.com/russellromney/honker). The
upstream project is written in Rust and provides a SQLite loadable
extension plus language bindings. Any language that can run
`SELECT load_extension('honker')` gets the same features.

> Alpha software. The upstream project describes itself as better than
> experimental, but not yet beta-quality.

## What it does

`honker` adds Postgres-style `NOTIFY`/`LISTEN` semantics to SQLite. It
provides built-in durable pub/sub, a task queue, and event streams without
client polling, a daemon, or a separate message broker.

If SQLite is your primary datastore, the queue lives in the same `.db`
file. An `INSERT` into a business table and a `queue.enqueue(...)` call can
commit in the same transaction. If the transaction rolls back, both are
dropped.

Deliberately not included: workflow DAGs, task chains/groups/chords,
multi-writer replication, or distributed locking across machines.

## Features

| Area | Capability |
| --- | --- |
| Notify/listen | Cross-process notifications on one SQLite `.db` file |
| Queues | At-least-once delivery with retries, delayed jobs, priority, visibility timeouts, dead-letter rows, and task result storage |
| Streams | Durable streams with per-consumer offsets |
| Scheduler | Time-triggered tasks using cron expressions and `@every <duration>` |
| Coordination | Named locks, rate limits, and transactional outbox helpers |
| SQL access | SQL functions exposed through a SQLite loadable extension |
| Wake-up latency | A shared watcher reads `PRAGMA data_version` (default interval 1 ms) |

The watcher interval can be raised when lower idle CPU matters more than
the lowest wake-up latency.

## Quick start

Install the Python package published from the upstream project:

```bash
pip install honker
```

Other ecosystems are listed in the [Bindings](#bindings) section and in
[BINDINGS.md](BINDINGS.md).

To build the Rust workspace from this repository:

```bash
git clone https://github.com/cdwthmstr/durable-relay.git
cd durable-relay
cargo build --release
```

## Usage

### Python example

```python
import honker

db = honker.open("app.db")
emails = db.queue("emails")

with db.transaction() as tx:
    tx.execute("INSERT INTO orders (user_id) VALUES (?)", [42])
    emails.enqueue({"to": "alice@example.com"}, tx=tx)

async for job in emails.claim("worker-1"):
    send_email(job.payload)
    job.ack()
```

The enqueue is atomic with the order insert. A worker in another process
wakes when the transaction commits.

More examples are in [packages/honker/examples](packages/honker/examples),
including `quickstart.py`, `notify_listen.py`, `tasks.py`, `stream.py`,
and `scheduler.py`.

### SQL extension

Any SQLite client that can load extensions can call honker directly:

```sql
.load ./libhonker_ext
SELECT honker_bootstrap();
INSERT INTO _honker_live (queue, payload) VALUES ('emails', '{"to":"alice"}');
SELECT honker_claim_batch('emails', 'worker-1', 32, 300);    -- JSON array
SELECT honker_ack_batch('[1,2,3]', 'worker-1');              -- returns count
SELECT honker_sweep_expired('emails');                       -- count moved to dead
SELECT honker_lock_acquire('backup', 'me', 60);              -- 1 = got it, 0 = held
SELECT honker_lock_release('backup', 'me');                  -- 1 = released
SELECT honker_rate_limit_try('api', 10, 60);                 -- 1 = under, 0 = at limit
SELECT honker_cron_next_after('0 3 * * *', unixepoch());     -- 5-field cron
SELECT honker_cron_next_after('@every 5s', unixepoch());     -- interval schedule
SELECT honker_stream_publish('orders', 'k', '{"id":42}');    -- returns offset
SELECT honker_stream_read_since('orders', 0, 1000);          -- JSON array
SELECT honker_stream_save_offset('worker', 'orders', 42);    -- monotonic upsert
SELECT honker_result_save(42, '{"ok":true}', 3600);          -- save with 1h TTL
SELECT notify('orders', '{"id":42}');
```

The extension shares tables with the language bindings, so a Python worker
can claim jobs written from SQL, Node, Ruby, Go, or any other binding.

### Fenced completion (attempt token)

`honker_claim_batch` returns each job's `attempts` value. That value is the
claim's fencing token, and you pass it as the last argument when finishing
the job:

```sql
SELECT honker_ack(7, 'worker-1', 3);                   -- 1 = done
SELECT honker_retry(7, 'worker-1', 30, 'timeout', 3);  -- 1 = retried or dead
SELECT honker_fail(7, 'worker-1', 'rejected', 3);      -- 1 = moved to dead
SELECT honker_heartbeat(7, 'worker-1', 300, 3);        -- 1 = lease extended
```

## Design notes

The system is built around three primitives:

- ephemeral pub/sub with `notify()` and `listen()`
- durable streams with per-consumer offsets
- at-least-once queues with visibility timeouts and retries

Each of these is an `INSERT` inside your transaction. SQLite has no
server-side push channel, so honker uses a shared watcher. The stable
backend reads `PRAGMA data_version` every millisecond. When the counter
changes, listeners re-read indexed SQLite state.

Stable semantics:

- wake on committed updates
- ignore rolled-back work
- re-read SQLite state after every wake
- use file-backed SQLite databases, not `:memory:`

Wakes can be more frequent than strictly needed, because one indexed
`SELECT` is cheap and a missed wake is a correctness bug.

The project is single-machine and file-backed. Running multiple servers
that write the same `.db` file over NFS is not a supported deployment.

Optional source-build backends for kernel file events and WAL
shared-memory reads also exist. See [BINDINGS.md](BINDINGS.md) for which
bindings expose backend options.

## Bindings

| Ecosystem | Package / path | Notes |
| --- | --- | --- |
| Python | `pip install honker` | Includes the Python API and loadable extension in release wheels |
| Node.js | `npm install @russellthehippo/honker-node` | Native Node binding |
| Ruby | `gem install honker` | Native gem with precompiled platforms where available |
| .NET / C# | `dotnet add package Honker` | NuGet package with bundled runtime assets |
| Rust | `honker`, `honker-core`, `honker-extension` | Core engine and Rust wrapper |
| Elixir | Hex package `honker` | Extension-backed Elixir binding |
| Go, Bun, C++, JVM, Kotlin | [packages/](packages) | Maintained in-tree bindings |
| SQLite | `honker-extension` | Loadable extension for SQLite 3.9+ clients |

The detailed parity table is in [BINDINGS.md](BINDINGS.md). Each package
has its own README with install and API notes.

<details>
<summary>Packages in the tree</summary>

- [packages/honker](packages/honker): Python package
- [packages/honker-node](packages/honker-node): Node.js binding
- [packages/honker-rs](packages/honker-rs): Rust wrapper
- [packages/honker-ruby](packages/honker-ruby): Ruby gem
- [packages/honker-dotnet](packages/honker-dotnet): .NET / C#
- [packages/honker-ex](packages/honker-ex): Elixir
- [packages/honker-go](packages/honker-go): Go
- [packages/honker-bun](packages/honker-bun): Bun
- [packages/honker-cpp](packages/honker-cpp): C++
- [packages/honker-jvm](packages/honker-jvm): JVM
- [packages/honker-kotlin](packages/honker-kotlin): Kotlin

</details>

## Project structure

| Path | Purpose |
| --- | --- |
| [honker-core](honker-core) | Core Rust engine: queues, streams, cron, scheduler, watchers |
| [honker-extension](honker-extension) | SQLite loadable extension |
| [packages](packages) | Language bindings and their tests |
| [scripts](scripts) | Extension copy helpers and release proof scripts |
| [bench](bench) | Benchmark scripts and a WAL index experiment |
| [.github/workflows](.github/workflows) | CI, packaging, and release workflows |
| [assets](assets) | Project logo |

Other top-level files include [BINDINGS.md](BINDINGS.md),
[CHANGELOG.md](CHANGELOG.md), [ROADMAP.md](ROADMAP.md), and the root
`Cargo.toml`, `Makefile`, and `pyproject.toml`.

## Development

Build and test the Rust workspace from the repository root:

```bash
cargo build
cargo test
```

The root `Makefile` wraps project tasks. Run `make` from the repository
root to see the targets it defines. Each binding has its own test suite
under its package directory, such as
[packages/honker-node/test](packages/honker-node/test) or
[packages/honker-go](packages/honker-go).

Benchmarks are in [bench/](bench) and are described in
[bench/README.md](bench/README.md).

## Contributing

Contributions are welcome. A typical workflow:

```bash
git clone https://github.com/cdwthmstr/durable-relay.git
cd durable-relay
git checkout -b my-change
cargo build && carg

