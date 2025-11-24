# Introducing chdig: A TUI for Digging into ClickHouse

If you've ever found yourself debugging a ClickHouse issue or trying to
understand what's happening inside your database cluster, you know the
challenge: ClickHouse has an incredible universe of introspection tools, but
remembering all of them and jumping between different queries can be
overwhelming. That's where `chdig` comes in.

## What is chdig?

`chdig` is a terminal user interface (TUI) tool that brings together
ClickHouse's vast introspection capabilities into a single, intuitive
interface. Think of it as `top` for ClickHouse (or `k9s` for Kubernetes).

Instead of writing queries to check system tables, switching between terminal
windows, and trying to piece together what's happening in your cluster, `chdig`
gives you a unified view with real-time updates and powerful visualization
features.

## The Motivation

The idea for `chdig` came from the everyday experience of digging into various
ClickHouse issues. ClickHouse has incredibly comprehensive universe of
introspection capabilities through its system tables. From query profiling with
`system.trace_log` and `system.stack_trace`, to query execution details in
`system.query_log` and `system.processes`, to low-level metrics in dozens of
other system tables, ClickHouse gives you unparalleled visibility into what's
happening inside your database.

However, this richness comes with a challenge: there are tons of introspection
capabilities available. The ["Know Your ClickHouse"
diagram](https://azat.sh/presentations/2022-know-your-clickhouse/Know-Your-ClickHouse.png)
(inspired by Brendan Gregg's Linux performance tools) shows many of them, but it can be
tricky to remember all of them, and manually querying multiple tables to
correlate information can be tedious.

`chdig` solves this by building on top of ClickHouse's excellent introspection
foundation and providing an interactive interface that does the heavy lifting
for you, making the introspection process simpler and more efficient.

## Key Features

### 1. Top-Like Interface

Navigate through your ClickHouse queries, processes, metrics, tables, logs, and
system diagnostics with an intuitive TUI that updates in real-time. See what's
running, what's consuming resources, and what's happening across your cluster
at a glance.

### 2. Flamegraphs

One of the most powerful features of `chdig` is its built-in flamegraph
support. You can visualize:

- **CPU Flamegraphs**: See where CPU time is being spent in your queries
- **Real Flamegraphs**: Understand overall execution patterns including wait times
- **Memory Flamegraphs**: Track memory allocations and identify memory hotspots
- **Live Flamegraphs**: Real-time visualization of what your server is doing right now

These flamegraphs use the same profiling data that ClickHouse collects through
`system.trace_log` and `system.stack_trace`, but present it in an interactive,
visual format that makes performance analysis much more intuitive.

### 3. Cluster Support

Working with a ClickHouse cluster? The `--cluster` flag aggregates data from
all hosts in your cluster, giving you a unified view of what's happening across
your entire infrastructure.

### 4. Historical Analysis

With the `--history` flag, `chdig` includes data from rotated system tables.
When ClickHouse changes the schema of a system table (like `system.query_log`),
it rotates the old table to a versioned name (e.g., `system.query_log_1`,
`system.query_log_2`).

### 5. ClickHouse Client Compatibility

`chdig` supports the same configuration files and connection options as
`clickhouse-client`, including:

- Configuration files (`XML` and `YAML`)
- Named connections via `--connection` ([more info](https://clickhouse.com/docs/knowledgebase/change-the-prompt-in-clickhouse-client#config-file---connections_credentials))
- Environment variables for credentials
- Secure connections with TLS

This means if you're already using `clickhouse-client`, you can use your
existing configurations with `chdig`, by just substituting `clickhouse-client`
with `chdig`.

## Quick Start

Getting started with `chdig` is straightforward. Pre-built packages are
available for Linux, macOS and Windows:

```bash
# For macOS with Homebrew
brew install chdig

# For Arch Linux
yay -S chdig-latest-bin

# For Windows with Scoop
scoop bucket add extras
scoop install extras/chdig

# Or download pre-built binaries from GitHub releases
# https://github.com/azat/chdig/releases
```

Once installed, connect to your ClickHouse instance:

```bash
chdig
```

## Demo

[![asciicast](https://github.com/azat/chdig/releases/download/v25.11.2/chdig-v25.11.2.gif)](https://asciinema.org/a/mi6kJppgIWTPedXsfHvNw9E12)

## Under the Hood

`chdig` is written in Rust, leveraging several excellent libraries:

- **cursive**: For the terminal UI framework
- **clickhouse-rs**: For database connectivity
- **flamelens**: For interactive flamegraph rendering
- And other well known crates

The tool queries ClickHouse's system tables like `system.processes`,
`system.query_log`, `system.trace_log`, and many others, then presents the data
in an organized, interactive format.

## Current Status and Future

`chdig` is actively developed and worth giving a try. It's being used in
production environments and is also available as part of the official
ClickHouse distribution via `clickhouse chdig`, though that version may be
slightly behind the latest releases.

## Community and Contribution

`chdig` is open source and available on
[GitHub](https://github.com/azat/chdig). The project welcomes contributions,
bug reports, and feature requests.

## Conclusion

If you work with ClickHouse, `chdig` is a tool worth adding to your toolkit. It
transforms the experience of monitoring and debugging ClickHouse from juggling
multiple queries and terminal windows into a streamlined, interactive
experience. Whether you're debugging a performance issue, monitoring production
systems, or just exploring what your database is doing, `chdig` provides the
visibility you need with the efficiency you want.

Give it a try, and discover just how much easier ClickHouse introspection can
be.

---

*Get started with chdig today: [github.com/azat/chdig](https://github.com/azat/chdig)*

## See also

- [FAQ](https://github.com/azat/chdig/blob/main/Documentation/FAQ.md)
- [Complete list of shortcuts](https://github.com/azat/chdig/blob/main/Documentation/Actions.md#shortcuts)
