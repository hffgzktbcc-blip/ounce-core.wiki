# Architecture

```text
Pinned source and shared cases
  ├─ Reference build → host output or hardware trace ──────────────┐
  └─ Guest build → loader → memory and ABI → engine → observation ─┤
                                                                  ↓
                                            Compare, report, retain evidence
```

The oracle depends on the experiment. Library harnesses can compare output bytes, instruction tests can compare register values, and legacy graphics cases can check a frame hash or named pixels. [Differential manifest](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/verify/differential.json) · [Frame oracle design](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/corpus-oracles.md)

| Layer | Role and boundary |
|---|---|
| CPU execution | The AArch64 interpreter executes individual instructions. Tier-1 caches blocks, Tier-2 uses decoded blocks, and Tier-3 fuses operations. Tier-4 optionally recompiles blocks to host machine code. The separate native execution path runs selected guest code on an AArch64 host CPU. [Interpreter](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/src/cpu/interpreter.rs) · [Tier-3](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/src/cpu/tier3_jit.rs) · [Recompiler](https://github.com/hffgzktbcc-blip/ounce-core/tree/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/crates/ounce-recompiler) · [Native execution](https://github.com/hffgzktbcc-blip/ounce-core/tree/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/crates/ounce-nce) |
| Loading, memory, and ABI | A paged memory model and selected kernel, IPC, and service models support legacy homebrew cases. The Linux runner loads a subset of static little-endian AArch64 ELF executables and models a small syscall surface. [Memory model](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/src/mmu/memory.rs) · [ELF runner contract](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/verify/linux-elf/README.md) |
| Graphics, audio, and input | The runtime has software graphics and frame capture, host presentation, and selected audio/input models. A separate experimental graphics path can translate supported guest SASS to WGSL and read the render target back into guest memory. A software adapter is recorded separately from physical GPU execution. [Layer inventory](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/architecture/layers.json) · [GPU qualification](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/guest-host-gpu.md) |
| Evidence and diagnosis | Ounce-Verify validates evidence and emits canonical reports. Diagnosis can compare retained reports and replay certain cases with content checks. The evidence format records observations and the applicable comparison scope. [Ounce-Verify](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/verify/README.md) · [Instruction dossier format](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/INSTRUCTION_DIAGNOSIS.md) |
| Browser execution | The playground builds shared safe Rust CPU and memory source to WebAssembly. The browser steps the interpreter and displays the returned state. [Implementation and browser checks](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/PLAYGROUND.md) |

The project keeps `src/` in safe Rust. Unsafe operations are confined to isolated crate boundaries. The guest runtime should be treated as a research runtime. Use trusted inputs. [Contribution rules](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/CONTRIBUTING.md#sources-and-integrity) · [Implementation boundaries](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/README.md#the-system)
