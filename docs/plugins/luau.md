# The Luau plugin runtime

Yapfast's plugin runtime is moving from Extism (WebAssembly on Wasmtime) to
[Luau](https://luau.org/) embedded through `mlua`. While the migration is in
progress, Extism stays the default and the new backend is opt-in behind
`yapfast-plugin-host`'s `luau` Cargo feature.

The decision rests on the empirical comparison in
[Extism (Rust, AssemblyScript) and Luau](../measurements/README.md#extism-rust-assemblyscript-and-luau):
Luau cuts the runtime binary delta by **7.3×** (+2.09 MiB vs +15.23 MiB), runs
30 plugins on **1 OS thread** instead of 32, reclaims temporary memory spikes
in-place without eviction, loads from source in **0.50 ms** with no on-disk
compile cache, and beats Extism + Rust and Extism + AssemblyScript by **2.6–65×**
on chat hooks, events, and host-call crossings.

## Architecture

Everything outside the runtime crate stays unchanged: the helper process,
framed JSON pipe, scheduler lanes, budgets, permissions, network gate, UI
slots, settings, and OS sandbox. Only the [`Backend`](../../crates/yapfast-plugin-host/src/backend.rs)
implementation changes:

- **One sandboxed `Lua` VM per active plugin** (`lua.sandbox(true)`), keeping
  memory limits (`set_memory_limit`), byte-exact accounting (`used_memory`),
  garbage collection, and fault eviction isolated per plugin.
- **Pure VM by default (no JIT)**. Without runtime code generation, no RWX
  pages are mapped, Windows Arbitrary Code Guard (ACG) can stay enabled in the
  helper sandbox, and no on-disk compile cache (`plugins/cache/`) is needed.
- **Preemptive deadlines via `set_interrupt`**. Each live VM shares an
  `AtomicBool` flag with the scheduler's `CancelToken`; the watchdog sets the
  flag on expiry and the VM aborts at the next loop backedge or call within
  ~0.25 ms.
- **Shared host-call channel**. `yf_call` and `yf_post` route through the same
  host-call rate limiter, synchronous answer waiter, timer tracker, and
  `kept` read cache used by Extism.

## Guest module contract

A Luau plugin is a single `.luau` source file returning a table of handler
functions matching the existing ABI names (`yf_activate`, `yf_deactivate`,
`yf_event`, `yf_hook`, `yf_command`, `yf_input`, `yf_decorate`,
`yf_member_decorate`, `yf_identity`, `yf_code_block`, plus any export called
via `plugin.call`).

Host globals exposed inside the sandbox:

- `yf_call(request_json)` → `answer_json` (rate-limited, synchronous or `pending`)
- `yf_post(request_json)` (fire-and-forget log or action)
- `yf_json_decode(text)` / `yf_json_encode(value)` (host `serde_json` helpers)

## Running the Luau backend tests

```sh
nix develop path:./nix --command cargo test --profile fast -p yapfast-plugin-host --features luau luau
```

## Migration checklist

- [x] Empirical benchmark comparison (Extism Rust/AssemblyScript vs Luau VM/JIT)
- [ ] Opt-in `LuauBackend` implementing `Backend` behind `yapfast-plugin-host/luau`
  - [ ] Sandboxed per-plugin VM, byte-exact `used_memory`, hard `set_memory_limit`
  - [ ] `yf_call` / `yf_post` wired to shared host channel + `yf_json_decode` / `yf_json_encode`
  - [ ] Preemptive deadline cancellation (`set_interrupt`) and OOM enforcement tests
  - [ ] In-place GC reclamation + allocator trim on idle/drop
- [ ] Wire `--backend luau` / manifest `entry` (`.luau`) selection in `yapfast-plugin-host`, `yapfast-plugin-api`, and `yapfast-plugins` store/fetch
- [ ] Pass structured payloads as native Lua tables (optional ABI v2 fast path)
- [ ] Port bundled plugins (`plugins/ping`, `plugins/extras`, `plugins/pointer-pal`, `plugins/socket-echo`) and test fixtures (`testing/plugins/`) to `.luau`
- [ ] Enable Windows ACG in `sandbox/windows.rs` once Wasmtime/Cranelift is removed
- [ ] Remove Extism/Wasmtime dependencies, `runtime/memory.rs`, `plugins/cache/`, and Wasm PDKs (`pdk/assemblyscript`, `pdk/rust`, `pdk/tinygo`, `pdk/c`, `pdk/zig`)
- [ ] Update plugin docs (`README.md`, `abi.md`, `host.md`, `manifest.md`, `pdk.md`, `testing.md`) for Luau as the sole runtime
