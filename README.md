# turso.zig

Open a [Turso](https://github.com/tursodatabase/turso) database and query it
from Zig without running a database server. Use `:memory:` for a temporary
database or a file path such as `app.db` to keep data between runs. Turso
runs in the application process and aims for SQLite compatibility.

This is an unofficial, pre-1.0 binding to Turso's public SDK Kit. The Zig API
may change before 1.0.

[![CI](https://github.com/tzekid/turso.zig/actions/workflows/ci.yml/badge.svg)](https://github.com/tzekid/turso.zig/actions/workflows/ci.yml)
[![Zig master](https://img.shields.io/badge/Zig-master-f7a41d)](https://ziglang.org/download/)
[![MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[First program](#first-program) · [Ownership](#ownership-basics) · [Install](#install) · [Examples](#runnable-examples) · [SDK Kit coverage](#sdk-kit-coverage) · [Platforms](#platforms-and-validation)

## First program

On `master`, this in-memory query binds a Zig string to `?1` and prints `Ada`.

~~~zig
const std = @import("std");
const turso = @import("turso");

pub fn main(init: std.process.Init) !void {
    var database = try turso.Database.open(init.gpa, .{ .path = ":memory:" });
    defer database.deinit();
    var connection = try database.connect(.{});
    defer connection.deinit();

    var rows = try connection.queryParams("SELECT ?1 AS name", .{"Ada"}, .{});
    defer rows.deinit();
    while (try rows.next()) |row| {
        std.debug.print("{s}\n", .{try row.get([]const u8, 0)});
    }
}
~~~

## Ownership basics

![A Row borrows its statement's current text and blob bytes. Copy a value before advancing to keep it.](docs/images/row-lifetime.svg)

The next `rows.next()` invalidates the current `Row` and its text and blob
slices, even when it returns `null`. Finishing, cancelling, or releasing
`Rows` also ends the borrow. To keep one column, call
`row.toOwned(allocator, index)` while the row is current. Call
`deinit(allocator)` on the copy when finished.

When decoding a struct with `rows.nextAs(T, allocator, .{})`, use `[]u8` for
owned text or `turso.OwnedValue` for an owned SQL value. A `[]const u8` field
still borrows. Free each owned field with the same allocator.

Only one execution or `Rows` lease can be active per connection. Call `finish`,
`cancel`, or `deinit` on the rows before starting another operation. Release
child handles before their parents. The wrapper checks destruction order but cannot
detect a copied owner. Treat `Database`, `Connection`, `Statement`, `Rows`,
`Transaction`, sync operations, and owned values as move-only. See the
[ownership contract](docs/API.md) and [callback lifetimes](docs/CALLBACKS.md).

## Safe Zig API and `turso.raw`

- Use `turso.Database` and `turso.Connection` for blocking SQL with checked
  bindings, typed rows, and Zig errors. Remote sync uses a separate, opt-in
  [module](#optional-remote-sync).
- Use `turso.raw.c` for declarations translated from the pinned
  [C header](include/turso.h), including `turso.raw.c.turso_statement_step`.
  The caller manages native handles, status codes, and pointer lifetimes.
  The [SDK Kit coverage table](#sdk-kit-coverage) lists the differences.

## Install

The default build compiles Turso's Rust database engine from source and needs
Rust and Cargo 1.88 or newer and a C toolchain. Choose Zig to match the binding.

| Channel | Zig | Turso SDK Kit |
| --- | --- | --- |
| `v0.1.0` release tag | `0.16.0` | `v0.7.0` |
| `v0.1.1-stable` maintenance branch | `0.16.0` | `v0.7.1` |
| `master` (examples on this page) | `0.18.0-dev.253+16d31ceed` | `0.8.0-pre.2` |

For the tagged release, use Zig `0.16.0` and the
[release documentation](https://github.com/tzekid/turso.zig/tree/v0.1.0).

```sh
zig fetch --save=turso git+https://github.com/tzekid/turso.zig#v0.1.0
```

To run the example above, use `master`. It contains unreleased binding
`0.1.1` work and pins Turso's `main` at
`6e527a75595576790566f3d36560fbe95c5d87a2`. Maintainers update the pin
explicitly. The [release process](docs/RELEASING.md) requires stable Zig and
Turso versions and a verified upstream Turso tag for stable publication.

```sh
zig fetch --save=turso git+https://github.com/tzekid/turso.zig#master
```

The `v0.1.1-stable` maintenance branch keeps its Zig and Turso pins fixed.

```sh
zig fetch --save=turso git+https://github.com/tzekid/turso.zig#v0.1.1-stable
```

Commit the `build.zig.zon` entry that `zig fetch` writes so downstream builds
use the same revision. Add the module to your executable in `build.zig`.

```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{}) orelse .debug;

    const turso = b.dependency("turso", .{
        .target = target,
        .optimize = optimize,
    });

    const app = b.addExecutable(.{
        .name = "app",
        .root_module = b.createModule(.{
            .root_source_file = b.path("src/main.zig"),
            .target = target,
            .optimize = optimize,
            .imports = &.{
                .{ .name = "turso", .module = turso.module("turso") },
            },
        }),
    });
    b.installArtifact(app);
}
```

Save the [first program](#first-program) as `src/main.zig`, then build and run it.

```sh
zig build
./zig-out/bin/app
```

## Common tasks

### Bind values instead of formatting SQL

For a `users(id INTEGER PRIMARY KEY, name TEXT NOT NULL)` table,
`execParams` and `queryParams` accept a struct for named parameters or a tuple
for positional ones.

```zig
_ = try connection.execParams(
    "INSERT INTO users(id, name) VALUES (:id, :name)",
    .{ .id = @as(i64, 2), .name = "Grace" },
    .{},
);

var rows = try connection.queryParams(
    "SELECT id, name FROM users WHERE id = ?1",
    .{@as(i64, 2)},
    .{},
);
defer rows.deinit();
```

Use a prepared `Statement` when the same SQL runs repeatedly. A statement can
be rebound after an execution is finished or cancelled.

### Decode a row into a struct

```zig
const User = struct {
    id: i64,
    name: []const u8,
};

while (try rows.nextAs(User, null, .{ .mode = .by_name })) |user| {
    std.debug.print("{d}: {s}\n", .{ user.id, user.name });
}
```

The text in this example is borrowed from the current row. See
[Ownership basics](#ownership-basics) before storing it.

### Use a transaction

```zig
var transaction = try connection.begin(.immediate, .{});
defer transaction.deinit();

_ = try transaction.execParams(
    "INSERT INTO users(name) VALUES (?1)",
    .{"Linus"},
    .{},
);
try transaction.commit(null);
```

If control leaves the scope before `commit` or `rollback`, `deinit` attempts a
rollback.

## Runnable examples

Every example is built from the same public module a consumer imports:

| Example | Covers | Command |
| --- | --- | --- |
| [basic.zig](examples/basic.zig) | In-memory CRUD and typed column access | `zig build example-basic` |
| [file.zig](examples/file.zig) | File persistence, reopening, and last insert row ID | `zig build example-file` |
| [values.zig](examples/values.zig) | Every SQL value kind and copies that outlive a row | `zig build example-values` |
| [diagnostics.zig](examples/diagnostics.zig) | Error details, busy timeout, and statement metadata | `zig build example-diagnostics` |
| [prepared.zig](examples/prepared.zig) | Reusable statements and positional/named parameters | `zig build example-prepared` |
| [transaction.zig](examples/transaction.zig) | Commit, explicit rollback, and rollback on scope exit | `zig build example-transaction` |
| [batch.zig](examples/batch.zig) | Atomic/non-atomic structured batches and bounded row capture | `zig build example-batch` |
| [ergonomic.zig](examples/ergonomic.zig) | Named binding, struct decoding, and extension controls | `zig build example-ergonomic` |
| [functions.zig](examples/functions.zig) | Scalar/aggregate functions and collations | `zig build example-functions` |
| [encryption.zig](examples/encryption.zig) | Local encrypted database setup | `zig build example-encryption` |
| [sync.zig](examples/sync.zig) | Caller-driven remote synchronization | `zig build example-sync -Dsync=true` |

Run the normal example set with:

```sh
zig build examples
```

The encryption example is compiled but not run automatically because it needs
a key file. Add `-Dsync=true` to the aggregate command to compile the sync
example; it is not run because it needs an endpoint.

## What is available

The safe API supports these operations.

- memory and file databases
- one-shot and reusable prepared statements
- positional and named parameters
- null, integer, real, text, and blob values
- typed column access and struct decoding
- transactions, SQL scripts, and structured batches
- busy timeouts, autocommit state, last insert row ID, and metadata
- scalar and aggregate functions, collations, and opt-in extension loading
- local encryption and VFS selection
- optional caller-driven remote synchronization

## Limits and expectations

I built this binding for my own projects with help from LLMs. Test it against
your workload and keep backups of persistent data.

- The safe database API is blocking. The C ABI declares asynchronous database
  opening, but it does not expose the complete database-level polling interface
  needed for a safe Zig event-loop driver.
- The C ABI does not expose query interruption or cancellation of an in-progress
  sync operation.
- Sync is opt-in and especially likely to change before 1.0. Its deterministic
  lifecycle tests use C fixtures, and its real end-to-end test uses a local
  `tursodb` server. It has not been tested here against credentialed Turso
  Cloud.
- Remote cipher selection and transform callbacks are not in the safe sync API
  because the pinned upstream C path does not implement them completely.
- There are no published prebuilt binaries. The normal installation builds the
  native SDK Kit from source.
- Android and iOS are not claimed. Browser/WASM, macOS Intel, and Linux musl
  are unsupported. Windows ARM64 has an experimental scheduled native probe
  and is not yet a release claim.

This binding stays within the public SDK Kit C ABI. It does not bind private
Rust layouts or symbols, so features available only to Turso's Rust-backed
language bindings cannot be recreated safely here without an upstream C API.

## Optional remote sync

Sync uses a separate module and native library. Enable it in `build.zig`:

```zig
const turso = b.dependency("turso", .{
    .target = target,
    .optimize = optimize,
    .sync = true,
});

app.root_module.addImport(
    "turso_sync",
    turso.module("turso_sync"),
);
```

The included example creates or opens a local database, writes and pushes a
row, pulls and applies remote changes, prints statistics, and checkpoints:

```sh
zig build example-sync -Dsync=true
./zig-out/bin/turso-sync local.db https://your-database.turso.io token.txt "hello"
```

`token.txt` contains the token only. Use `-` only for an unauthenticated
loopback server. The example enables plain HTTP only for a parsed loopback URL;
other endpoints require HTTPS.

The module exposes typed operations plus `runVoid`, `runConnection`, `pull`,
and `sync` helpers. The caller still owns scheduling, transport, credentials,
and retry policy. Read [the sync example](examples/sync.zig) before integrating
it.

## Build options

Most users can keep the defaults:

| Option | Default | Purpose |
| --- | --- | --- |
| `native` | `source` | Build the pinned SDK Kit, or use `system` for an installed copy |
| `linkage` | `static` | Link `static` or `dynamic` |
| `encryption` | `true` | Build local encryption support |
| `fts` | `false` | Build full-text-search support |
| `sync` | `false` | Use the sync SDK Kit and expose `turso_sync` |
| `native-path` | unset | Prefix containing an installed SDK Kit |
| `turso-source` | unset | Build against an explicit Turso checkout |
| `rust-target` | inferred | Override Cargo's target triple |
| `allow-source-cross` | `false` | Acknowledge an externally configured Cargo cross toolchain |

For example, to link an SDK Kit installed under `/opt/turso`:

```zig
const turso = b.dependency("turso", .{
    .target = target,
    .optimize = optimize,
    .native = "system",
    .@"native-path" = "/opt/turso",
});
```

Source-mode cross compilation requires an explicitly configured Cargo linker
and sysroot. For release cross builds, a target-native system library is
usually simpler. Windows source builds use the MSVC ABI, so select a matching
Zig target such as `-Dtarget=x86_64-windows-msvc`.

See [docs/PLATFORMS.md](docs/PLATFORMS.md) for system library layout, dynamic
runtime search paths, cross-compilation boundaries, and the evidence required
to claim a platform.

## SDK Kit coverage

This table describes the relationship between the pinned public C ABI and the
safe Zig layer. It is not a comparison with SQLite's full C API.

| SDK Kit area | Raw declaration | Safe Zig API | Notes |
| --- | --- | --- | --- |
| Database open/connect/close | Yes | Yes | Memory and file paths |
| Statements and parameters | Yes | Yes | One-shot, reusable, positional, and named |
| Rows, values, and metadata | Yes | Yes | Borrowed and owned values; typed decoding |
| Transactions | Yes | Yes | Deferred, immediate, exclusive, and concurrent |
| SQL batch execution | Yes | Yes | Raw SQL scripts plus wrapper-level structured batches |
| Busy timeout/autocommit/last row ID | Yes | Yes | Direct safe wrappers |
| Functions and collations | Yes | Yes | Managed Zig callbacks |
| Extension loading | Yes | Yes | Disabled until explicitly enabled |
| Local encryption and VFS selection | Yes | Yes | Build feature and runtime configuration |
| Remote synchronization | Yes | Yes, opt-in | Caller-driven operations and transport |
| Async database driver | Partial | No | C polling contract is incomplete |
| Query interrupt | No | No | Requires an upstream ABI addition |
| In-progress sync cancellation | No | No | Requires an upstream ABI addition |
| Remote cipher selection | Declared | No | Dropped by the pinned upstream conversion path |
| Sync transform callbacks | No | No | Not present in the public sync header |

For the symbol-level audit and deliberately omitted surfaces, see
[docs/UPSTREAM_ABI.md](docs/UPSTREAM_ABI.md).

## Platforms and validation

The target-native support contract is intentionally small:

| Tier | Platform | Architecture | Status |
| --- | --- | --- | --- |
| 1 | Linux glibc | x86_64 | required |
| 1 | macOS | ARM64 / Apple Silicon | required |
| 1 | Windows MSVC | x86_64 | required |
| 2 | Linux glibc | ARM64 | required, narrower compatibility gate |
| 3 | Windows MSVC | ARM64 | scheduled experimental probe |

Ordinary CI validates the default source/static configuration, exact ABI
exports, and clean downstream consumers. Scheduled validation owns dynamic and
system linkage, feature permutations, fault injection, Valgrind, deterministic
soak tests, and the real two-client sync round trip through a local `tursodb`
server. Release packaging is source-only; the extensive archive smoke checks
run for tags and manual release rehearsals rather than for every change.
Fixture-backed tests exercise failure states and lifecycle edges that are
difficult to force through the real library.

Useful local checks are:

```sh
zig fmt --check .
zig build test
zig build examples
zig build docs
zig build test-sync-workflows -Dsync=true
zig build test-sync-abi -Dsync=true
```

The complete coverage map, including what uses the real native library and what
uses fixtures, is in [docs/TEST_MATRIX.md](docs/TEST_MATRIX.md).

## More documentation

- [Safe API and ownership](docs/API.md)
- [Managed callbacks](docs/CALLBACKS.md)
- [Platform support](docs/PLATFORMS.md)
- [Test matrix](docs/TEST_MATRIX.md)
- [Pinned upstream ABI](docs/UPSTREAM_ABI.md)
- [Updating Turso](docs/UPDATING_TURSO.md)
- [Release process](docs/RELEASING.md)
- [Contributing](CONTRIBUTING.md)

Generate the API reference with `zig build docs`; it is written under
`zig-out/docs`.

## License

MIT. The vendored Turso headers and the source-built native library are also
MIT; [NOTICE](NOTICE) records their exact upstream channel, commit, and hashes.
