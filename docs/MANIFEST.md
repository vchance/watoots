# The manifest

A manifest is a TOML file that says what a plugin may touch and how much of it
may consume. It is the thing watoots exists to enforce.

```toml
[permissions]
fs.read  = ["${plugin_dir}", "${workspace}/**/*.md"]
fs.write = ["${plugin_dir}/cache"]
clocks   = "monotonic"
random   = true

[limits]
memory  = "64MiB"
fuel    = 50_000_000
timeout = "200ms"
```

Everything is denied unless the manifest grants it. There is no way to start
from "allow everything" and subtract.

## What makes this different from a config file

A WebAssembly component **declares its imports in the binary**. You can read
them without running it. So at load time watoots intersects what a plugin asks
for against what you granted, and refuses the load if anything is uncovered:

```
$ watoots inspect lint.wasm -m policy.toml
capabilities
  filesystem   -      not requested, not granted
  network      DENY   wanted; no sockets, no HTTP
  clock        ok     monotonic only - durations, not dates
  environment  ok     may read an empty environment
  random       -      not requested, not granted
  logging      -      not requested, not granted

publisher
  signature    WARN   not verified - any bytes at this path load, with everything granted above

1 import(s) are not granted
```

`--imports` gives the raw per-import list behind that summary.

That is a *load* error, not a runtime trap. No guest code has run. You find out
a plugin wants the network when you install it, rather than the first time it
reaches for a socket, and `watoots inspect` exits non-zero so it works in a
gate.

## `[permissions]`

| Key | Type | Grants |
|---|---|---|
| `fs.read` | list of paths | `wasi:filesystem`, preopened read-only |
| `fs.write` | list of paths | `wasi:filesystem`, preopened read-write |
| `net` | `"deny"` \| `"linked"` | `wasi:sockets`, `wasi:http` |
| `env` | table | `wasi:cli/environment` |
| `clocks` | `"monotonic"` \| `"wall"` | `wasi:clocks` |
| `random` | bool | `wasi:random` |
| `logging` | `"trace"` … `"critical"` | `wasi:logging` |

Absent keys deny.

### `net` and `env`: being allowed to look is its own grant

```toml
net = "linked"   # the interfaces exist; no host is reachable
env = {}         # the guest may read its environment and find nothing
```

This is not pedantry. A CPython guest links `wasi:sockets` whether or not the
plugin opens a socket, and a JavaScript guest links `wasi:http`. Denying the
*import* would refuse those languages outright. Granting the import while
wasmtime-wasi's own defaults refuse every connection is what actually matches
the situation: the plugin can see the door and cannot open it.

> **There is no host allowlist, and `net` never takes a list.** watoots sits at
> the component boundary, where wasmtime-wasi's connection check is handed a
> resolved `SocketAddr` and never the name that produced it — so a rule about
> `api.example.com` would have nothing to match on. A key that looks like it
> restricts something and does not is worse than no key, so `net` has exactly
> two values. Hostname policy belongs to whatever your application puts behind
> `wasi:http`. See [ADR-0012](adr/0012-no-net-allowlist.md).
>
> A manifest written before 0.3 spells this `net = []`; that is now a parse
> error naming `net = "linked"` as the replacement.

### `clocks` is a ladder

`"wall"` implies `"monotonic"`. They are separate because the wall clock is the
one that makes a recorded trace non-reproducible.

### `logging` names a floor, and is how a plugin says anything at all

```toml
logging = "warn"   # warn, error and critical reach the sink; the rest are dropped
```

Default-deny has an edge that only shows up in production: a plugin with no
filesystem, no sockets and no stdout worth the name has **no way to report that
something is wrong**. The host learns that a call failed and nothing about why.
[`wasi:logging`][wasi-logging] is the standard answer — one function,
`log(level, context, message)` — so a plugin written for wasmCloud or Spin logs
correctly here unchanged.

Absence denies, like everything else: a component importing `wasi:logging` under
a manifest that does not mention it fails to load. A level names the *least
severe* message that reaches the application; `"trace"` admits all six.

Where those messages go is the application's decision, not the manifest's:
`HostBuilder::log_sink` in Rust, `wt_host_builder_log_sink` in C,
`HostBuilder::LogSink` in C++. watoots wires the interface and stays out of the
logging-framework business. A grant with no sink links and discards. The `watoots`
CLI prints to stderr.

Two things the sink does not get, on purpose. There is **no timestamp** — a
guest-supplied one would defeat the pinned wall clock and make a recording
unreplayable, and your logging framework already stamps records from the host
clock at an instant nearer the truth. And there are **no guest-emitted metrics**;
see [ADR-0006](adr/0006-logging-and-metrics.md) for why that is a sandbox
argument rather than a scheduling one.

> Note that `wasi:logging` is a [Phase 1 proposal][proposals] published as
> `0.1.0-draft`, and a prerelease version is semver-compatible with nothing but
> itself. watoots serves both `wasi:logging/logging@0.1.0-draft` and the bare
> `wasi:logging/logging`, so a guest built from a version-stripped copy of the
> WIT also links. Budget for one breaking adjustment before it stabilises.

[wasi-logging]: https://github.com/WebAssembly/wasi-logging
[proposals]: https://github.com/WebAssembly/WASI/blob/main/Proposals.md

### Filesystem grants are directory-granular

A path in `fs.read` is preopened as a directory. WASI preopens are directories,
not glob patterns, so a grant admits the whole tree beneath it. Grant the
narrowest directory that works.

## `[limits]`

| Key | Type | Default | Enforced by |
|---|---|---|---|
| `memory` | `"64MiB"` or bytes | 64 MiB | `StoreLimits` |
| `fuel` | integer | none | fuel metering, per call |
| `timeout` | `"200ms"` | none | epoch interruption, per call |
| `log_bytes` | `"64KiB"` or bytes | 64 KiB | `wasi:logging`, per call |
| `log_messages` | integer | 1024 | `wasi:logging`, per call |
| `transfer` | `"128MiB"` or bytes | 128 MiB | wasmtime, per crossing |

`fuel`, `timeout`, `log_bytes` and `log_messages` are **per call**, not per
plugin lifetime: all four are re-armed before every export invocation. Limits are also per plugin — each owns its
store, so one plugin exhausting its fuel says nothing about its neighbours.

An absent `[limits]` table still caps memory and log volume. "No limits stated"
should not mean "this plugin may exhaust the host".

The two log ceilings exist because fuel does not cover this: fuel bounds how many
times a plugin loops, not how many bytes each iteration pushes into your logging
pipeline, and lifting a guest string into a host string is work the host pays for
outside the fuel budget. `log_bytes` counts the context and the message together
and is charged **before** the `logging` level filters — otherwise
`logging = "critical"` would be a licence to push unbounded bytes across the
boundary at `trace`. Exceeding either ceiling fails the call with
`WT_ERR_LIMIT_EXCEEDED`, the same way running out of fuel does.

### `transfer`, and why it is not measured in the bytes you think

`transfer` bounds what the **host** allocates while lifting what a guest hands
it — arguments to a host function, and the value an export returns. It is
wasmtime's own denial-of-service mitigation: without it a plugin could ask the
host for an unbounded allocation and the host would oblige. It is charged **per
crossing** and reset for each one, and only in the guest-to-host direction, since
data going the other way is already resident here.

The unit is where it gets interesting. Wasmtime documents it as *roughly* the
number of bytes a guest may transfer, and for strings and lists of large records
that is true. On watoots' dynamic path it is not, because lifting produces a
`Val` per element and `size_of::<Val>()` is 40 (it was 48 before Wasmtime
48.0.11). **A `list<u8>` therefore costs 40 per byte**, so the 128 MiB default
admits about 3.36 MB of bytes:

```
$ host_cpp_asset plugin.wasm policy.toml 1058x1058.png out.png invert
too much data is being copied between the host and the guest:
fuel allocated for hostcalls has been exhausted
```

1057×1057 comes back; 1058×1058 does not. The same image goes *in* without
complaint, because only one direction is metered. Divide by 40 to size this for
a byte payload — `examples/policies/rust-asset.toml` sets `512MiB` for roughly
13 MB of pixels, and says so.

A host using `bindgen!` with a static world does not pay this, because there a
`list<u8>` lifts into a `Vec<u8>` and costs one per byte. The 48× is the price
of the untyped path the C API and the CLI take.

## `[determinism]`

| Key | Type | Default |
|---|---|---|
| `enabled` | bool | `true` |
| `epoch_seconds` | integer | `0` |
| `monotonic_step_nanos` | integer | `1000000` |
| `seed` | string | `"watoots"` |

With `enabled`, watoots canonicalises NaNs, makes relaxed-SIMD deterministic,
pins the wall clock, advances the monotonic clock by a fixed step per read, and
seeds both random generators.

On by default, because the characteristic failure of a plugin host is "it
behaved differently on a user's machine and I cannot reproduce it". NaN
canonicalisation costs something on float-heavy guests; turn it off there and
accept that their traces are less portable.

These are manifest keys rather than host-builder options on purpose: **the
manifest travels inside a recorded trace**, so replay rebuilds the same engine
configuration. Otherwise a divergence report could be a statement about the
engine rather than about the plugin.

## `[signature]`

Who is allowed to have signed the plugin. Everything above says what a plugin
may *do*; this says who it may come *from*.

```toml
[signature]
keys = ["""
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEzuhbtxgdBr7pXOlkrACLK8+PXkOL
WmxJSG+8X0cSE6TaYhzhil1GgjEIbsI9QoDGb1DR6/EBuxvg2E4ejBuqDg==
-----END PUBLIC KEY-----
"""]
```

or, to state that this deployment runs unsigned plugins:

```toml
[signature]
required = false
```

or, to state that this deployment runs unsigned plugins:

```toml
[signature]
required = false
```

> **A policy file must say which.** Omit `[signature]` from a file and it does
> not parse — the error tells you to add `keys` or `required = false`. There is
> no default, because "nobody thought about signing" and "we decided not to"
> must not look the same to whoever reviews the policy before installing a
> plugin.
>
> A manifest built inline in application code is exempt from that rule: a
> recorded trace carries its manifest as TOML and replays by parsing it back, so
> enforcing it there would make every trace recorded before this existed
> unreplayable. Inline manifests are covered by the warning below instead.

Once `keys` is non-empty there is no middle setting: a plugin that is unsigned,
or signed by a key not listed, does not load. There is no warn mode and no
trust-on-first-use.

More than one key is what a rotation looks like — the old and the new are both
trusted for as long as it takes to re-sign everything.

### Running unsigned is loud

Whenever a plugin runs without a signature check, watoots says so — every time,
not once:

- `watoots run`, `record`, `profile` and `reload` print a warning to stderr
  naming the risk in plain terms: the sandbox still holds, but anyone able to
  replace the file gets everything the policy grants, and nothing can tell a
  replacement from the original. It is **not** behind `--audit`; a warning
  nobody sees by default is not a control.
- The audit trail carries a `loaded-unverified` event per load and reload
  (`WT_AUDIT_LOADED_UNVERIFIED` in C), so it is in the record as well as on the
  screen. Like every audit event it carries names and a digest, never argument
  values.

The library itself prints nothing — an embedding application chooses its own
destination, per ADR-0011 — so a host that installs no audit hook gets no
warning. That is worth knowing before assuming silence means verified.

### Producing the signature

The format is what `cosign` writes, so that a signing tool already exists:

```sh
cosign sign-blob --key cosign.key --output-signature plugin.wasm.sig plugin.wasm
```

`Host::load("plugin.wasm")` reads `plugin.wasm.sig` from beside it. Loading from
memory takes the signature as an argument (`load_binary_signed`,
`wt_host_load_binary_signed`), because there is no file to look next to.

Under the hood that is ECDSA P-256 over SHA-256, base64-encoded, which is
cosign's default; `openssl dgst -sha256 -sign` produces the same thing, and the
key is an ordinary PEM `PUBLIC KEY` block from `cosign public-key` or
`openssl ec -pubout`.

**Reload re-verifies.** A reload already re-runs the capability check so a
plugin cannot gain a permission by being updated; it re-runs this one for the
same reason, and the check cannot be skipped by reloading.

### What this does not do

It answers "was this signed by a key I already trust", and nothing else. It is
**not** Sigstore keyless verification: no identity, no certificate chain, no
transparency-log inclusion. Those need Fulcio, Rekor, network access at load and
a trust root somebody keeps fresh, none of which belongs inside a sandbox
library's `load`. If you need them, verify the bundle where you *fetch* the
plugin, then hand watoots the bytes and a pinned key.

`watoots replay` and `watoots fuzz` do **not** check signatures. A trace carries
the manifest but not the signature, so enforcing it would make a signed plugin's
bug report unreplayable; both keep every permission and limit and skip only the
publisher question, which you answered by choosing the file to replay.

Key distribution, rotation and revocation are likewise yours. The manifest pins
keys; it does not know when one should stop being trusted. See
[ADR-0014](adr/0014-signature-verification.md).

## Variables

`${name}` in any path or environment value is expanded at load time.

- `${plugin_dir}` is defined automatically as the directory a plugin was loaded
  from, so a grant can name it without knowing it in advance.
- Anything else comes from `HostBuilder::var` / `wt_host_builder_var` /
  `watoots --var`.

An unknown variable is an error. Expanding `${workspace}/**` to `/**` because a
variable was missing would widen a grant rather than narrow it, so it fails
instead.

## The import list reflects the toolchain, not the author

The most common surprise. None of the three sample plugins in `examples/` uses
the capabilities it is granted — all three do string processing and call one
host function — yet their policies differ:

| | Rust | JavaScript | Python |
|---|:-:|:-:|:-:|
| monotonic clock, environment | ✓ | ✓ | ✓ |
| wall clock, filesystem | | ✓ | ✓ |
| random, socket interfaces | | | ✓ |

A Rust guest pulls the clock and environment through `std`. StarlingMonkey needs
the wall clock for `Date` and the filesystem for module resolution. CPython
links sockets and seeds hash randomisation at startup.

So a denial that looks wrong is usually the runtime, not the plugin. Two things
follow: read `watoots inspect` before writing a policy, and remember that build
flags can shrink the bill — `js-lint` is built with ComponentizeJS's
`--disable http --disable random --disable fetch-event`, which removes three
grants that would otherwise be required.

## Two different questions: imports, and the world

The intersection check asks **"does this plugin want anything I did not grant?"**
It matches on the *unversioned* interface name, which is why it works across
guests built by different toolchains.

`watoots inspect --targets <wit> [--world NAME]` asks the other question:
**"does this plugin provide what I am about to call?"** It wraps `wasm-tools
component targets`, and it matches import names *exactly, version included*.

That exactness makes it the wrong tool for checking a third-party guest. The
three sample plugins in this repository link three different WASI patch
versions — `rust_lint` 0.2.9, `js_lint` 0.2.10, `py_lint` 0.2.4 — and none of
those was chosen by the plugin's author. They come from whichever toolchain
built the guest, so no single world satisfies all three and a world that
satisfies one goes stale when that toolchain bumps.

Use `--targets` for a world you control end to end: one you author, build
against, and version together. Use the intersection check for everything else.
It is also why a world passed to `--targets` must declare the WASI imports the
toolchain linked, not only the interfaces its author wrote; the error says so
when it bites.

## Interfaces imported only for their types

`watoots:example/log` using `severity` from `watoots:example/types` puts the
whole `types` interface in the import list. It has no callable functions, so it
is not a capability and needs no grant — reported as
`(types only, nothing callable)`.

## Serving your own interfaces

An interface your application implements is not a manifest question. Register it
with `HostBuilder::host_func` (or `wt_host_builder_host_func`), which also
declares it to the grant check so the two cannot drift apart.

Spell the interface as the component imports it, version included
(`watoots:example/log@0.1.0`) — that is what the linker matches on. Grants match
unversioned, so rebuilding a guest against a new patch of an interface does not
invalidate a manifest.
