# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Wasmtime 48.0.6 -> 48.0.11 in `Cargo.lock`, clearing 29 advisories against
  `wasmtime` and `wasmtime-wasi`. Among them are three Cranelift miscompiles
  rated 9.8/9.9 (an aarch64 `br_table` jump, spillslot offsets wrapping in
  large frames, overflowing jump offsets), memory corruption when a
  non-exported module of a component is instantiated, missing Spectre guards on
  `memory.copy`/`memory.fill`, and several ways for a guest to panic or segfault
  the host. Also updated in the lockfile: `serde_json` 1.0.157, `url` 2.5.9,
  `zstd` 0.13.6 / `zstd-safe` 7.4.2 / `zstd-sys` 2.2.0, `crypto-bigint`
  0.7.12 and `ctutils` 0.4.9. `cargo audit` now exits 0. The `wasmtime = "48"`
  requirement is unchanged, so a downstream `cargo update` picks this up.

### Changed

- `size_of::<Val>()` is 40 on Wasmtime 48.0.11, down from 48, so
  `limits.transfer` goes further on the dynamic path: the 128 MiB default now
  returns about 3.36 MB of `list<u8>` (1057×1057 RGB8) instead of 2.79 MB.
  The meter still charges what the host allocates. The docs, the policy
  comments and the test that pins the boundary are updated, and the test now
  derives the boundary from `size_of::<Val>()` and fails if that size moves
  again.
- `wat` 1.264 (the WAT parser wasmtime uses for text components) rejects the
  legacy unnested component syntax, e.g. `(memory $i "memory")` where
  `(memory (core memory $i "memory"))` is now required. This affects anyone
  passing WAT *text* to `load`. The inline test components were rewritten;
  `WAST_STRICT_COMPONENT_INDICES=0` restores the old parse.

## [0.7.1] — 2026-10-16

**A security release as well as a code-quality pass. Anyone on 0.7.0 or earlier should move.**

### Security

- **Wasmtime 48.0.5 → 48.0.6, clearing twelve advisories published on
  2026-10-14.** The one that matters here is
  [RUSTSEC-2026-0352](https://rustsec.org/advisories/RUSTSEC-2026-0352)
  (**8.8 high**: a `wasmtime-wasi` filesystem sandbox escape when renaming a
  symlink with a trailing slash), which reaches any plugin granted
  `permissions.fs.write`. The rest are host panics reachable from a guest
  (async entry points, stream and future misuse, recursive type drops, a
  realloc that calls back into the host) and
  [RUSTSEC-2026-0363](https://rustsec.org/advisories/RUSTSEC-2026-0363)
  (6.2: component handle tables charged to no limit). A dependency bump
  only; no API changed. 0.7.0 and everything before it ship the vulnerable
  48.0.5.

The rest of this release is a code-quality pass over every crate, the C++ header, the example hosts and the
tool scripts: duplicated logic folded into one place, hot-path allocations
removed, and comments that had drifted from the code corrected. No API was
removed; the public surface changed in three small ways, listed under Changed.

### Added

- `ImportDecision::served_by_application()`: the predicate `inspect` and `diff`
  both apply to decide whether an import is the application's to serve rather
  than the manifest's to grant. They had two copies of it.
- `Error::manifest` and `Error::load` constructors, beside the three that
  existed; the crate now uses the constructors throughout.
- `watoots_trace::decode`, which reads a trace in either encoding by sniffing
  its contents, and `binary::is_binary`. `watoots replay --emit-test` now
  generates a test that calls it, so the emitted test works for a `.wtr` trace
  as well as a `.wave` one (it used to hard-code the text parser).
- `tools/build-plugins.sh --list`, and an error rather than a silent skip when
  a target named on the command line has no toolchain.

### Changed

- **`Plugin::call` checks `enum` case names before entering the component**,
  as it already did for `variant` and `flags`. An unknown case used to reach
  wasmtime and poison the instance.
- **`watoots::signature` is no longer a public module.** It exposed one type,
  `TrustedKey`, that nothing outside the crate could construct or use.
- **A cold `cache_dir` miss compiles once, not twice.** The precompile cache
  serialized the component it had just built by compiling the bytes a second
  time; the first load of a large guest with a cache directory took twice as
  long as it needed to.
- `Registry::load` and `load_binary` refuse a duplicate name before compiling,
  instantiating and auditing a plugin they were about to throw away. The audit
  trail used to record a `loaded` event for a plugin that never registered.
- Host-function results are moved into the guest's result slots rather than
  cloned; on the dynamic path a `list<u8>` is a `Vec<Val>` at 48 bytes per
  element, so this was an image-sized copy per call.
- The component is hashed once per load when an audit hook is installed; a
  reload hashed it twice.
- `wt_version_string()` returns the crate's version. It returned a hard-coded
  `"0.1.0"` since 0.1.0.
- A `WT_ERR_SIGNATURE_INVALID` returned by a C host function reaches the guest
  as `SignatureInvalid`; it used to fall through to `WT_ERR_INTERNAL`.
- `wt_host_builder_manifest_from_file` with a path that does not exist leaves
  the builder usable. The edit consumed the builder before it failed, so every
  later call reported "this builder was already built".
- The C++ `HostFuncTrampoline` reports a result containing a NUL byte as
  `WT_ERR_INVALID_ARGUMENT` instead of handing the guest a truncated string.
- `wt::Plugin::Call(name, span<const Val>)` refuses an invalid `Val` (one a
  constructor returned null for) with a message naming the argument, instead of
  letting the C layer report "args[N] must not be NULL".
- `wt::Plugin`'s documentation says what it always required: destroy plugins
  before the `Host` that loaded them, because the host owns the callbacks.
- `watoots record` reads the component and the manifest once and runs what it
  hashed. It used to read each twice, so a file changed under the command could
  produce a trace whose header described bytes that did not run.
- `tools/tidy.sh` lints every `examples/host-cpp*` directory and
  `examples/common`. Its pattern named two hosts and silently skipped the
  previewer, which had therefore never been through clang-tidy.
- Load, instantiation and engine errors render their cause as one line
  (`{err:#}`) rather than wasmtime's `Debug` dump with a backtrace.
- The asset host refuses a pixel value above 255 rather than truncating it.

## [0.7.0] — 2026-10-07

### Added

- **A typed value path through the C API.** `wt_val_t` is a WIT value behind
  an opaque pointer -- one constructor per kind (`wt_val_u32`, `wt_val_bytes`,
  `wt_val_record`, ...), one accessor per kind (`wt_val_as_u64`,
  `wt_val_as_bytes`, `wt_val_field`, ...), and `wt_plugin_call_vals` to carry
  them across with no text in between. `watoots.hpp` wraps it as `wt::Val`
  (owning) and `wt::ValRef` (borrowed) with a `Plugin::Call` overload. The
  WAVE path is unchanged and the two are one call underneath: same limits,
  same trace events, same audit, so a recording made through either replays
  through either. The previewer now uses it; its file goes in as
  `wt::Val::Bytes` and its pixels come back through `AsBytes()`, and the
  example lost its hand-written WAVE parser. [ADR-0004 addendum.]
- `marshalling/call/bytes-64KiB` and `marshalling/call_wave/bytes-64KiB`
  benchmarks, which put a number on what the typed path saves.
- A **Releasing** section in `CONTRIBUTING.md`: `cargo publish --workspace`
  packages and publishes all four crates in dependency order, and its
  `--dry-run` is now part of the release checklist.
- Real `README.md`s for all four crates. They are the crates.io pages, and
  until now every one of them said "name reserved, nothing here yet".

### Changed

- **`Plugin::call` checks every argument against the parameter's type before
  entering the component.** Wasmtime finds a mismatch while lowering, inside
  the call, and a failure there leaves the instance refusing every later call
  with "cannot enter component instance" -- so a host passing a `string` where
  the world says `u32` used to be reported as a `Trap` *and* cost the plugin
  its instance. It is now `ErrorKind::InvalidArgument`
  (`WT_ERR_INVALID_ARGUMENT`) with a path to the offending value (`argument 0
  (data) at [3].pixels: type mismatch: expected u8, found u16`), and the plugin
  is untouched. The WAVE path never produced a mismatched `Val`; the typed C
  path and any Rust caller building `Val`s by hand can.
- The README leads with record/replay. Deny-by-default is the part every
  component-model host ships; a readable, host-free replay that becomes a
  regression test is the part none of them does, and the old README put the
  undifferentiated half first. `tools/demo-preview.sh` now ends on the replay
  -- recording the bomb, replaying it, editing the trace to find the second
  lie, and emitting the test -- rather than opening on the refusal.
- `examples/host-cpp-preview` no longer needs `examples/common/wave_reader.hpp`.

## [0.6.1] — 2026-10-03

**A security release. Anyone on 0.6.0 or earlier should move.** No API change:
the C header is byte-identical to 0.6.0's and no public Rust item moved —
verified, not assumed.

### Security

- **Wasmtime 48.0.2 → 48.0.5, clearing ten advisories**, including
  [RUSTSEC-2026-0327](https://rustsec.org/advisories/RUSTSEC-2026-0327)
  (**9.3 critical**: a component async-lifted callback's result count was
  unvalidated, causing a native stack buffer overflow). The rest are GC heap
  corruption via `try_call` rooting and mis-typed tag imports, two fuel-accounting
  escapes, `fd_readdir` copying uninitialised struct padding into guest memory,
  a host panic from a filesystem datetime overflow, and unbounded host allocation
  when a guest has no stdio.

  **One of them was a hole in a ceiling this project documents.**
  [RUSTSEC-2026-0316](https://rustsec.org/advisories/RUSTSEC-2026-0316) —
  "dynamic record lifting can allocate beyond the hostcall fuel limit" — is
  `limits.transfer`. Upstream's advisory says it affects only the `Val` API and
  that `bindgen!` hosts are unaffected; watoots is a `Val` host by design
  (ADR-0004) and its whole C surface is dynamic, so this was the advisory aimed
  squarely at us. `docs/MANIFEST.md` says `transfer` "bounds what the host
  allocates while lifting what a guest hands it". On 48.0.2 a record could
  exceed that by as much as ~100x. It holds again on 48.0.5.

  Found by running `cargo audit` as part of this release rather than by waiting
  for the weekly job — the advisories landed on 2 October and the next scheduled
  run was 5 October. The audit workflow was not at fault: its 28 September run
  was correct against a database that did not yet carry these.

  This is also the argument of [ADR-0013](docs/adr/0013-wasi-p3-position.md)
  paying out. The case for staying on the 48 LTS line was that a sandbox cannot
  depend on a release line that does not ship security patches. Ten arrived on
  the line, in patches, needing no major bump and no ADR. ADR-0012's and
  ADR-0013's own claims were re-checked against 48.0.5 and all three still hold.

### Changed

- **The flag-ordering bug we reported upstream is fixed** —
  [wasm-tools#2678](https://github.com/bytecodealliance/wasm-tools/pull/2678)
  closed [#2640](https://github.com/bytecodealliance/wasm-tools/issues/2640) on
  2026-09-28, and took the better of the two resolutions offered: WAVE now
  parses a flag set in the type's *declaration* order, which is the order
  wasmtime lifts flags in, so a hand-written value compares equal to a lifted
  one too. It also fixed a second bug found next to it — `{%read}` was rejected
  as `unknown case "%read"` although the syntax docs allow the `%` prefix.

  **Nothing changes here yet.** The fix landed after `0.259.0` and is in no
  release, and the only release in the line Wasmtime 48 pins is `0.254.0`, so
  the first version carrying it will be semver-incompatible with the engine —
  and a second `wasm-wave` means a second `wasmparser`. It arrives with an
  engine major, at which point `wave_sorts_a_flag_set_on_the_way_back_in` fails
  by design and `values_agree` loses its flags exception. Both say so, and
  ADR-0013's engine-bump list now names it.

### Fixed

- **The previewer read a dead stack slot on every run.** `examples/host-cpp-
  preview` built its WAVE reader over `format->value_or("")` — a temporary that
  dies at the semicolon, leaving the reader's `string_view` dangling. The plain
  build happened to work because nothing had overwritten the slot yet;
  AddressSanitizer reported a stack-use-after-scope on every one of the
  eighteen previewer tests the first time they ran under it, which was the
  first time they ran under it at all (see the next entry). The asset host's
  own comment warns about exactly this and I did not follow it. Fixed by naming
  the string, and `wave::WaveReader` now deletes its `std::string&&` constructor
  so the mistake is a compile error rather than a comment.

- **No dependency-advisory scanning, and rustdoc never checked.** `cargo audit`
  was clean — 344 dependencies, no matches — but nothing ran it, and an
  advisory published against an unchanged lockfile would have gone unnoticed
  indefinitely. A new `audit` workflow runs RustSec on every lockfile change and
  weekly on a schedule. `cargo doc -D warnings` was also failing on a redundant
  intra-doc link and a lib/bin name collision; both fixed, and it runs in CI.

- **CI never ran the demos.** `tools/demo.sh` and `tools/demo-preview.sh` are
  the README's story executed end to end and each exits non-zero on a wrong
  outcome, but nothing ran them except a developer remembering to. Both run in
  the `cpp` job now, so the story a reader follows cannot rot with the badge
  still green.

- **CI never ran the example hosts.** The `cpp` job built `rust-lint` and
  nothing else, and every `host_cpp_asset.*` and `host_cpp_preview.*` ctest is
  gated on its component existing — so CI ran 89 tests while a developer's
  machine ran 113, and the headline example's viewer had never run in CI. Both
  the `cpp` and `sanitizers` jobs now build all four Rust guests, which puts
  the previewer — the one host that parses untrusted input — under
  LeakSanitizer as well. A skipped test looks exactly like a passing one in a
  green badge, which is the reason to count.

- **Concurrent first loads of the same component all compiled it.** The
  in-memory cache deduped only *after* the first insert, so a host that starts
  N workers and loads the same plugin in each missed N times at once and
  compiled it N times. Found because `preview_e2e` with the JavaScript and
  Python guests took 220 seconds in parallel and 53 single-threaded — the
  signature of a thundering herd. Misses on the same key are now coalesced:
  one caller compiles, the rest wait and find the cache warm. That suite runs
  in 78 seconds. The per-key lock is taken outside the cache lock, so a slow
  compile of one component never blocks another.

### Added

- **QOI decoders in JavaScript and Python**, completing the four-language row
  for the previewer. All four agree with the reference decoder to the byte,
  and all four get the bomb refused as `limits.memory` — including the two
  running inside SpiderMonkey and CPython, whose policies grant what an engine
  needs (a wall clock, the filesystem interfaces, every socket) and nothing
  the decoder asked for. Same decoder, four bills, none of them the author's.

- **A second format for the previewer, so dispatch is real.** 0.6.0's "two
  decoders installed" test installed two QOI decoders, and the first one always
  won — nothing ever said *no*. `examples/plugins/rust-farbfeld` decodes
  farbfeld, and now a `.ff` file makes the QOI decoder decline from the magic
  bytes and the farbfeld decoder accept, in the Rust suite and through the C++
  viewer. farbfeld's fixed layout also lets its decoder refuse a size lie
  *before* allocating, which QOI's chunk stream cannot; the example says why
  that difference means one bomb is the decoder's to stop and the other is the
  sandbox's.

- **`tools/demo-preview.sh` signs its decoders** and ends by refusing a
  tampered one. The flagship example now carries the flagship check rather than
  leaving it to the linter's demo, which was backwards: a codec is exactly the
  plugin most worth being sure about.

## [0.6.0] — 2026-09-18

The first release whose front door shows the product rather than a toy: a file
previewer whose format decoders are plugins, and a valid image whose header
claims 1 GiB that one line of policy refuses.

**One behaviour change a C host can observe:** a plugin that hits
`limits.memory` and aborts now returns `WT_ERR_LIMIT_EXCEEDED`, where 0.5.0
returned `WT_ERR_TRAP` with "unreachable" as the message. The old answer was
wrong — it sent whoever installed the plugin to debug it — but a host that
branched on `WT_ERR_TRAP` for that case will see the new code. No enumerator
moved and no function was added or removed; the C header is byte-identical to
0.5.0's apart from that.

`watoots record` now writes the trace when the call fails. It used to throw it
away, which is the opposite of what a bug report needs.

### Added

- **A third example world, `preview`: a file-format decoder as the untrusted
  plugin.** The asset world keeps codecs on the host and hands plugins safe
  pixels; this one inverts that trade, because "open a file" is the most
  exploited surface in native software and the one every desktop app eventually
  opens to third parties. `examples/plugins/rust-qoi` decodes QOI — real,
  adopted, one-page spec — under a policy that grants nothing the codec asked
  for. `examples/fixtures/preview/bomb.qoi` is a valid file whose header claims
  a 1 GiB image; the decoder does not police that, on purpose, and
  `limits.memory` refuses it. The reference `qoi` crate produced the valid
  fixture and is the test oracle, so the decoder is checked against an
  implementation that is not ours, across all six chunk types.

  The same decoder in C++ (`examples/plugins/cpp-qoi`), which needs *less*
  than the Rust one — no clock, because wasi-libc links what the code touches
  and Rust's `std` does not. `examples/host-cpp-preview` is the viewer: N
  decoders installed, dispatch on magic bytes, pixel count checked before it is
  trusted, and the bomb reported as `WT_ERR_LIMIT_EXCEEDED` naming
  `limits.memory` through the C API. `tools/demo-preview.sh` walks the story.

- **The previewer is the headline example.** The README opens with it — the
  policy, the bomb, one line of stderr, process still running — and record/
  replay is told through the bomb's recording, ending with the divergence that
  appears when the embedded memory limit is raised. The linter keeps one job:
  showing what a trace of host-import crossings looks like, which a decoder
  with no imports cannot. `examples/README.md` and `CLAUDE.md` say the same.

- `examples/common/wave_reader.hpp`: the C++ hosts' hand-written WAVE reader,
  shared rather than copied now that two hosts need it. Gained `Number64` for
  `u64` payloads.

- **[docs/WRITING-A-PLUGIN.md](docs/WRITING-A-PLUGIN.md)** — a plugin from
  nothing to running under a policy, in Rust, in about fifteen minutes. Every
  command was run in order and its output pasted back rather than written from
  memory. It leads with the thing that surprises people: a six-line plugin that
  formats a string still wants the clock and the environment, because `std`
  links them, and `watoots inspect` shows you that before it runs.

- **[docs/PERFORMANCE.md](docs/PERFORMANCE.md)** and
  `cargo bench -p watoots --bench boundary` — what the boundary costs, measured.
  A crossing is ~330 ns and `[limits]` adds nothing measurable to it; the cost
  of fuel and deadlines is per *instruction*, roughly 2.0x and 1.7x on a tight
  loop, which is close to their worst case. WAVE adds ~240 ns to a small call,
  and the compiled-component cache saves ~130 µs per instance after the first.

  The document says plainly what the measurement cannot support as well as what
  it can: in the per-crossing group fuel appears *faster* than no limits, which
  is not possible. A `control/` group settles why — two hosts built from
  identical manifests differ by 11 ns, and swapping their order moves the
  slowness with the position rather than the host, so the first benchmark in a
  group pays a warmup criterion does not absorb. That group therefore resolves
  to "about 330 ns" and nothing finer, while the metering gaps (µs on ns bias)
  survive easily. Not a CI gate — microbenchmarks on shared runners are noise.

### Fixed

- **`watoots record` threw away the trace when the call failed.** A `?` on the
  invocation bailed before the file was written — so the one session anyone
  actually wants a file for, the one where the plugin failed, was the one it
  refused to record. The trace format carries a failure as an outcome, the host
  records it, and replay reproduces it; only the CLI was discarding it. Found
  by the preview demo trying to record a decoder hitting its memory ceiling. A
  failure *before* the call — a component that will not load — still writes
  nothing, since an empty trace would misdescribe what happened.

- **A memory ceiling was reported as `wasm trap: unreachable`.** A refused
  `memory.grow` returns -1 and Rust's allocator aborts, which arrives as a trap
  — so a decoder opening a 1 GiB image under a 64 MiB policy told whoever
  installed it to go debug the plugin. The audit trail already said
  `ceiling-spent limits.memory`; the error kind and message did not. The
  limiter is ours and remembers saying no, so a trap in a call where growth was
  refused is now `LimitExceeded`, and the message leads with *asked for N
  bytes, the manifest allows M*. Found by the preview example on its first run,
  which is what an example that exercises the sandbox is for. Same family as
  the `limits.transfer` fix in 0.3.0.

### Changed

- **Wasmtime 48.0.1 → 48.0.2.** No security fix in it — it vendors
  `cap-primitives` into Wasmtime and fixes `bindgen!` output against a Rust
  nightly — but the point of pinning an LTS line is taking its patches rather
  than judging each one. No advisory has been published against Wasmtime since
  2026-08-20, and both of those were fixed in 48.0.0.

  ADR-0012 and ADR-0013 each asked for a claim to be re-checked at an engine
  bump, and both were: the p3 module still states that security fixes limited to
  wasip3 get no patch release, and `AllowedNetworkUses` still derives `Default`,
  so no socket use is enabled unless an embedder opts in.

## [0.5.0] — 2026-09-08

**One breaking manifest change and it is the point of the release:** a policy
file must now state whether plugins have to be signed. 0.4.0 shipped signature
verification off by default, so a deployment could end up unverified because
nobody considered it — an opt-in security control nobody opts into protects
nobody. Anyone on 0.4.0 should move.

Also breaking for Rust callers: `GrantReport::summarize` takes `&Manifest`
rather than `&Permissions`.

### Changed

- **A policy file must now state whether plugins have to be signed.** Omit
  `[signature]` from a file and it does not parse; the error says to add `keys`
  or `required = false`. Breaking for any policy file written against 0.4.0.

  0.4.0 shipped signing off-by-default, which meant a deployment could end up
  unverified because nobody considered it — and an opt-in security control that
  nobody opts into protects nobody. There is now no default: "we did not think
  about signing" and "we decided not to" cannot look the same in a file someone
  reviews before installing a plugin. A contradictory policy (`required = false`
  alongside `keys`) and an unsatisfiable one (`required = true` with no keys)
  are refused rather than silently resolved.

  **`Manifest::parse` is deliberately exempt** — only `Manifest::from_file`
  enforces it. A recorded trace carries its manifest as TOML and replays by
  parsing it back, so enforcing this in `parse` would make every trace recorded
  before this change unreplayable, and a bug report matters most once something
  has already broken. Inline manifests are covered by the warning below, which
  no construction path can dodge.

- **Running unsigned is loud.** `watoots run`, `record`, `profile` and `reload`
  print a warning to stderr naming the risk in plain terms — the sandbox holds,
  but anyone able to replace the file gets everything the policy grants, and
  nothing can tell a replacement from the original. Not behind `--audit`: a
  warning nobody sees by default is not a control.

### Added

- **`watoots inspect` reports the signature posture**, in a `publisher` section
  beside the capability table. It listed every permission and said nothing about
  who may have signed the plugin, which is incomplete in the one section a
  reviewer most needs — and `inspect` is the read-this-before-you-install tool.
  It names the consequence rather than the setting: *not verified — any bytes at
  this path load, with everything granted above*.

  `GrantReport::summarize` now takes `&Manifest` rather than `&Permissions`,
  since the report is about the whole policy and not one section of it.

- `AuditEvent::LoadedUnverified` / `WT_AUDIT_LOADED_UNVERIFIED` (8), emitted on
  every load and reload under a manifest with no trusted keys. It carries the
  plugin name and digest and spells out the risk in its rendered line, so the
  fact that nobody checked the publisher is in the record and not only on
  screen.
- `SignaturePolicy::required` and `SignaturePolicy::states_a_posture()`, plus
  `SignaturePolicy::validate()` for callers that build a manifest themselves and
  want the same rule.

## [0.4.0] — 2026-09-07

**One breaking manifest change:** `permissions.net` no longer accepts a list, so
a manifest that parsed under 0.3.0 can fail under this one. That is why this is
0.4.0 and not a patch. See *Removed* for what to write instead; the parse error
says it too.

**One security fix**, in a capability the manifest could already express: see
*Fixed (security)*.

**C ABI:** additive only, and `wt_status` gained
`WT_ERR_SIGNATURE_INVALID = 9` appended, so no existing enumerator value moved.
Three new functions — `wt_host_load_binary_signed`, `wt_plugin_reload_signed`,
`wt_host_builder_audit_hook` — and five new types for the audit trail:
`wt_audit_hook_t`, `wt_audit_event_t`, `wt_audit_kind`, `wt_audit_verdict`,
`wt_ceiling`. A caller compiled against the 0.3.0 header keeps working; one
compiled against this header needs this header. Nothing is published to
crates.io, so nobody is holding a stale one, but it is an ABI change and this is
where it is said.

### Added

- **Signature verification at load** ([ADR-0014](docs/adr/0014-signature-verification.md)).
  A `[signature]` section names public keys, and a component not signed by one
  of them does not load, is not compiled, and is not cached. The format is what
  `cosign sign-blob` writes — ECDSA P-256 over SHA-256, base64 — so a signing
  tool already exists. `Host::load` reads `<plugin>.wasm.sig` from beside the
  component; `load_binary_signed` / `wt_host_load_binary_signed` take it as an
  argument. **Reload re-verifies**, which is the reason this lives in watoots
  rather than in the application: a check made before `load` is one that reload
  silently skips.

  Pinned keys only. No Sigstore keyless identity, no certificate chains, no
  transparency-log inclusion — those need network access and a maintained trust
  root inside `Host::load`. Verify a bundle where you fetch the plugin instead.

  **`[signature]` is the one part of a manifest where absence does not deny**,
  because otherwise upgrading would stop every existing plugin from loading.
  `watoots replay` and `watoots fuzz` also skip the check, since a trace carries
  the manifest but not the signature.

- **An audit trail** ([ADR-0011](docs/adr/0011-audit-trail.md)). `AuditHook` is a
  fourth observer carrying authorisation decisions only — never argument values,
  so an audit line is safe to keep when a trace is not. Eight events: a plugin
  loaded or refused, each import's verdict, a reload allowed or refused, a log
  line admitted or suppressed by the level ceiling, and a ceiling spent. Six
  ceilings, including `Memory`, whose refusal previously reached *nobody*: the
  store limiter says no, `memory.grow` answers `-1`, and the call carries on.

  Off unless installed — a library writing to stderr uninvited is badly behaved.
  `watoots run --audit` and its siblings turn it on; `wt_host_builder_audit_hook`
  is the C surface.

- **`watoots diff old.wasm new.wasm`** — what changed between two builds, and
  whether the update would still load. `Plugin::reload` already re-runs the
  grant check and refuses a replacement that wants more (ADR-0010); this is that
  refusal previewed, before the update ships. New imports are reported with the
  manifest key that would grant them, removed exports as breaking callers, and
  the two are counted separately because they are fixed in different places.
  Exits non-zero on either.

  Not a reimplementation of `wasm-tools component semver-check`, which compares
  two WIT *packages* and which watoots wraps as `watoots wit semver-check`
  (ADR-0007). This compares two compiled *components* against a policy.

- **Compiled components are reused across loads.** A `Host` keeps the
  `Component` it built, keyed by content hash, so a second instance of the same
  plugin costs a clone rather than a compile — the normal shape of a plugin host
  is many instances of one component, and without this each paid a full compile
  (seconds, for an 18MB interpreter guest). Bounded at 32 distinct components,
  oldest evicted, so a host reloading on every file change cannot accumulate a
  morning's builds. `Host::compiles()` reports how many were actually built, so
  a test can tell reuse from a rebuild.

- `ErrorKind::SignatureInvalid` / `WT_ERR_SIGNATURE_INVALID` (9), distinct from
  `PermissionDenied`: one means the plugin asked for something it was not
  granted, the other that the bytes are not from a publisher you trust, and they
  send a reader to different halves of the manifest.

### Removed

- **The `permissions.net` host allowlist, which never worked and could not**
  ([ADR-0012](docs/adr/0012-no-net-allowlist.md)). `net` is now `"deny"` (the
  default) or `"linked"`, and never a list. A non-empty list was already refused
  at host-build time as "not enforced yet"; the promise cannot be kept at this
  layer, because `wasmtime-wasi`'s `socket_addr_check` receives a resolved
  `SocketAddr` and never the hostname that produced it. A manifest key that
  reads as a restriction and enforces nothing is worse than no key — it misleads
  the person reviewing a policy before installing a plugin, which is what the
  manifest is *for*.

  **Migrating:** `net = []` becomes `net = "linked"`; drop any named hosts and
  apply the rule in your own `wasi:http` implementation, where the name still
  exists. `net = ["example.com"]` never granted `example.com` in any released
  version. `Permissions::net` is now a `NetGrant` rather than an
  `Option<Vec<String>>`, and `is_granted()` replaces `is_some()`. The old shape
  is a parse error that names `net = "linked"` as the replacement.

### Fixed (security)

- **WASI 0.3's wall clock would have been classified as the monotonic one.**
  0.3 renames `wasi:clocks/wall-clock` to `system-clock` and adds `timezone`;
  the capability table matched `wall-clock` by name and fell through on
  `("clocks", _)` to `MonotonicClock`. A manifest saying `clocks = "monotonic"`
  — the setting chosen precisely to keep real time away from a plugin — would
  have admitted the real-time clock. `clocks` is the only WASI package split
  across two different capabilities, which is why a fallthrough there
  over-grants where the `filesystem` and `sockets` ones cannot. The arm is now
  exhaustive and an unread `clocks` interface denies.

  Latent rather than exploitable: the host links wasip2 only, so a p3 component
  fails at instantiation either way. But classification runs first, so
  `watoots inspect` would have reported a p3 plugin as satisfying a
  monotonic-only policy. Found by writing ADR-0013.

- **A new `ErrorKind` reached C as "a bug on our side".** `From<ErrorKind> for
  wt_status` needs a catch-all because `ErrorKind` is `#[non_exhaustive]`, and
  it silently mapped `SignatureInvalid` to `WT_ERR_INTERNAL` with nothing
  failing to compile. `every_error_kind_has_its_own_status` now fails when a
  kind falls through, since the compiler cannot.

### Changed

- **A written WASI p3 position** ([ADR-0013](docs/adr/0013-wasi-p3-position.md)),
  replacing an open question in the spec. The host stays on 0.2, and the two
  conditions for adopting p3 are written down and checkable. The disqualifying
  one is that `wasmtime-wasi`'s p3 module states security fixes limited to
  wasip3 get no patch release, which a sandbox cannot depend on. Two claims in
  `docs/SPEC.md` were re-checked and corrected: `wasm32-wasip3` is still Tier 3
  in the rustc book (the promotion proposal was accepted, which is not the
  same), and it is Spin 4.1.0 rather than 4.0 that ships p3 on Wasmtime 48.

- "The permission model is 0.3-shaped" is now a test rather than an intention:
  `crates/host/tests/wasip3_shape.rs` classifies the p3 interface set read from
  `wasmtime-wasi` 48.0.1's own WIT.

- **CI checks the MSRV.** `rust-version` is a promise to anyone depending on
  watoots and every other job runs on stable, so a dependency bump could raise
  the real floor with nobody noticing. The job reads the version out of
  `Cargo.toml`, so the two cannot drift.

## [0.3.0] — 2026-09-06

Additive for manifests and plugins. **One C ABI change:** `wt_plugin_stats_t`
gained a trailing `reloads` field, so a caller compiled against a 0.2.0 header
reads a struct one field short. Nothing is published to crates.io, so nobody is
holding a stale header — but it is an ABI change and this is where it is said.

### Added

- **A second example world, and four guests for it.** `examples/wit/asset` is an
  image pipeline: a record carrying a large `list<u8>`, a `variant` with
  payloads, `result<image, failure>`, and a `lut` step that makes the plugin
  open a file itself — the first example where a *plugin* needs the filesystem
  rather than a language runtime. Rust, C++, JavaScript and Python implement it
  and agree byte for byte; `crates/host/tests/asset_e2e.rs` runs the same cases
  against every guest present and is where that claim is actually enforced.
- **A C++ guest**, via wasi-sdk. The project's claim is that C++ applications
  have no component-model plugin option; a C++ *host* only showed half of it.
- **`examples/host-cpp-asset`**, which decodes PNG with `stb_image`, routes a
  pipeline on `describe`, and writes the result back. `stb` is fetched with a
  pinned commit like GoogleTest rather than vendored.
- **`limits.transfer`** (ADR-0010's neighbour, found by the PNG host). Wasmtime
  meters what the *host* allocates lifting a guest's return value, separately
  from `limits.fuel`, and watoots did not expose it — so a plugin could not
  return more than about 2.79 MB and the error named a budget the manifest had
  no word for. Note the unit: on the dynamic path a `list<u8>` costs 48 per
  byte, because lifting produces a `Val` per element. `docs/MANIFEST.md` carries
  the arithmetic.
- **Reload** ([ADR-0010](docs/adr/0010-reload.md)). `Plugin::reload`,
  `wt_plugin_reload`, `wt::Plugin::Reload`, `watoots reload`. State crosses as
  typed WIT values through optional `save-state` / `restore-state` exports.
  Reload re-runs the import-intersection check — a plugin must not acquire a
  capability by being updated — and a refused reload leaves the old instance
  running, un-entered.
- **`PluginProfile::wave_nanos`**, a fourth bucket. The profiler measured only
  the call and not the WAVE text conversion around it, so it reported 52 ms of a
  177 ms call and charged the difference to marshalling. Marshalling is what the
  component model costs; this is what the *untyped* path costs, and only one of
  them would go away under `bindgen!`.
- `PluginStats::reloads`.

### Fixed

- A `limits.transfer` overrun reported `ErrorKind::Trap`, so a ceiling read as
  misbehaviour and sent whoever installed the plugin to debug the plugin.
- A leak in the C++ lint guest: an import's arguments belong to the caller and
  there is no post-return on the guest side. 128 KiB growing to 1.0 MiB over
  20 000 calls, now flat.
- A `Plugin` outliving its `Host` lost the epoch ticker, so `limits.timeout`
  silently stopped firing on an already-running plugin.

### Changed

- `examples/wit/` now holds one directory per world, because a WIT directory is
  a single package and two worlds cannot share one.
- Failure prose in the asset world is explicitly **not** conformance surface.
  Pinning it made the second guest reproduce five behaviours of Rust's standard
  library; a host branches on the case.

### Not built

- **Same-binary checkpoint/restore.** Tried, and it cannot be done: a
  component's memory, globals and tables are unreachable from wasmtime's public
  API. See [ADR-0010](docs/adr/0010-reload.md) for what would have to change.

## [0.2.0] — 2026-09-04

Everything here is additive: a 0.1.0 manifest and a 0.1.0 plugin still work.

### Added

- **`wasi:logging` as a granted capability** (ADR-0006). `logging = "warn"` in
  the manifest, absence denies, and the application supplies the sink. Adopting
  the proposal rather than inventing `watoots:log` means a plugin written for
  another host logs correctly here. `limits.log_bytes` and `limits.log_messages`
  cap volume per call, because fuel bounds iterations and not the bytes each one
  pushes into your log pipeline.
- **`watoots inspect` answers "what can this plugin do"** rather than listing
  imports: a granted filesystem names its directories, an interface *your
  application* must serve is separated from a permission you failed to grant,
  and a capability granted but never imported is reported — over-granting is
  invisible in an import list because the evidence is an import that is absent.
  `--imports` keeps the old per-import view.
- **`Host::check_targets` and `watoots inspect --targets`** (ADR-0007), closing
  the half the import-intersection check never covered: whether a plugin
  *exports* what you are about to call. Also `watoots wit semver-check`.
- **`Plugin::stats`** (ADR-0006): calls, fuel consumed, peak memory, log volume,
  imports declared and denied. Observed at the boundary, so a guest can neither
  forge nor inflate them — a refused memory growth does not raise the peak.
- **`Plugin::profile` and `watoots profile`** (ADR-0009): time split into guest,
  host call, and boundary marshalling, per WIT function, plus `--firefox` for a
  Firefox Profiler JSON. Off by default and refused alongside a trace hook,
  since a trace recorded under a profiler records a run nobody can reproduce.
- **Property tests** (ADR-0008), run by `cargo test`, whose oracle is that
  recording a session and replaying it reports faithful, plus `watoots fuzz` for
  longer campaigns against a real plugin.

### Fixed

Three of four defects the property tests found on their first run:

- The trace text encoding kept a manifest byte for byte. It used `lines()`,
  which cannot tell `"a\nb"` from `"a\nb\n"`, so a manifest recorded from a
  TOML file with no final newline gained one. The only one of the four
  reachable from a real recording.
- An `arg` or `value` line carries its value verbatim. An empty value used to
  render as a line the parser then rejected — a file the encoder produced and
  the decoder refused.
- Replay steps over crossings it does not serve. A plugin that both logged and
  called an application host function stalled the cursor on its own log events
  and reported the next real import as a divergence.

The fourth is upstream: `wasm-wave` collects flag labels into a `BTreeMap`, so a
flag set of two or more comes back alphabetically. Record and replay are
unaffected, since traces compare rendered text.

- The profiler no longer charges instantiation to the first call. Start
  functions and allocator setup run before any call exists, and counting them
  put `guest` at 365% of `wall` on a single-call run — which forced the
  marshalling remainder, the one number the profiler exists to report, to zero.

### Changed

- `wt_host_inspect` returns the capability summary; `wt_host_inspect_imports`
  returns the per-import list.
- clang-format and clang-tidy are pinned to LLVM 22 (ADR-0003). Ubuntu's archive
  ships 18, whose Google style disagrees with recent releases.
- `tools/tidy.sh` reconfigures its build tree every run. It used to reuse a
  stale compile database, which silently dropped translation units — it checked
  four while CI checked six, and reported clean while CI failed.

## [0.1.0] — 2026-09-03

First release. Both halves of the project work end to end.

### Host library (`watoots`)

- Manifest-driven permissions: `fs.read` / `fs.write`, `net`, `env`, `clocks`,
  `random`, with everything denied unless granted.
- **Import-intersection check at load time.** A component's declared imports are
  intersected with the manifest before instantiation, so an ungranted capability
  is a load error rather than a runtime trap. `Host::inspect` answers the same
  question without instantiating anything.
- Per-call, per-plugin limits: memory, fuel, and an epoch deadline, re-armed
  before every call.
- Dynamic calls via `Val` and WAVE text, alongside the typed path.
- Serving the application's own WIT interfaces to plugins.
- Precompile cache keyed on the engine's compatibility hash plus the component
  bytes, so reusing a `.cwasm` is sound and not merely fast.
- A registry: many plugins, one engine, a store each.
- Determinism knobs on by default: NaN canonicalisation, deterministic
  relaxed-SIMD, a pinned wall clock, a stepping monotonic clock, and seeded
  random generators.
- A trace hook over every host/plugin crossing.

### C API (`watoots-capi`)

- `wt_*` C surface generated by cbindgen and committed, so consumers need
  neither cargo nor cbindgen.
- `watoots.hpp`: a C++20 RAII wrapper. `wt::Result<T>` is `std::expected` where
  the standard library has it and a shim otherwise.
- An installable CMake package; `find_package(watoots)` and link
  `watoots::capi`.
- Panics are caught at every entry point and reported as `WT_ERR_INTERNAL`.

### Record and replay (`watoots-trace`)

- A WIT-level trace format in two encodings, text and binary, losslessly
  interconvertible. Values are WAVE, so a trace diffs cleanly and can be edited
  by hand.
- A recorder that fails at `finish` rather than returning a trace with holes.
- A replay runner that answers a plugin's imports from the recording and reports
  the first divergence. The manifest travels in the trace header, so replay
  needs only the trace and the component.

### CLI (`watoots`)

- `inspect`, `run`, `record`, `replay`, `trace fmt`.
- `replay --assert` exits non-zero on divergence; `--emit-test` writes a Rust
  test that performs the replay.

### Examples

- One WIT world implemented in Rust, JavaScript and Python, three policies, and
  a C++ host application that runs all three.

### Known limitations

- A non-empty `permissions.net` allowlist is refused rather than over-granted;
  `net = []` grants the socket interfaces with nothing reachable.
- Resource handles have no WAVE spelling, so worlds passing resources across the
  boundary cannot be traced.
- No host-to-guest reentrancy, and no async or stream imports.

See [docs/SECURITY.md](docs/SECURITY.md) for what the sandbox does and does not
protect against.

[Unreleased]: https://github.com/vchance/watoots/compare/v0.7.1...HEAD
[0.7.1]: https://github.com/vchance/watoots/releases/tag/v0.7.1
[0.7.0]: https://github.com/vchance/watoots/releases/tag/v0.7.0
[0.6.1]: https://github.com/vchance/watoots/releases/tag/v0.6.1
[0.6.0]: https://github.com/vchance/watoots/releases/tag/v0.6.0
[0.5.0]: https://github.com/vchance/watoots/releases/tag/v0.5.0
[0.4.0]: https://github.com/vchance/watoots/releases/tag/v0.4.0
[0.3.0]: https://github.com/vchance/watoots/releases/tag/v0.3.0
[0.2.0]: https://github.com/vchance/watoots/releases/tag/v0.2.0
[0.1.0]: https://github.com/vchance/watoots/releases/tag/v0.1.0
