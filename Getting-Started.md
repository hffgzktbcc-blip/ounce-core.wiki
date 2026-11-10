# Getting Started

## Try instruction stepping in a browser

Open the playground and step a small ARM64 program. The WebAssembly interpreter runs the instruction and returns its register state. The repository records Chromium acceptance for MOV/ADD, a vector FMUL case, and offline execution. [Live playground](https://hffgzktbcc-blip.github.io/ounce-core/playground/) · [Playground guide and evidence](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/PLAYGROUND.md)

## Build the runtime

The README specifies Rust 1.85 or newer (Rust 2024). Use a current stable toolchain, Git, and an x86-64 or AArch64 host running Linux, macOS, or Windows. Linux source builds need native development libraries. For example, install `libasound2-dev` and `libudev-dev` on Debian or Ubuntu. [Repository setup and platform notes](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/README.md#quickstart)

```sh
git clone https://github.com/hffgzktbcc-blip/ounce-core.git
cd ounce-core
cargo run --release --locked -- info
cargo run --release --locked -- test
```

`info` reports the runtime configuration. `test` runs the built-in harness. For an engine comparison with external reference output, use [Testing and Reproduction](https://github.com/hffgzktbcc-blip/ounce-core/wiki/Testing-and-Reproduction).

## Choose the build for your experiment

- **Default runtime** includes the interpreter and Tier-3. Select optional features explicitly when a recipe calls for them.
- **Tier-4** requires `native-jit`. Run `cargo run --release --locked --features native-jit -- jit-selftest` to check the host JIT path. Confirm the engine in the run report because a request for Tier-4 can fall back.
- **Native AArch64 execution** requires the `nce` feature and an ARM64 host, on supported runtime paths.
- **GPU presentation** requires `gpu-present` and a suitable graphics backend. The headless recipes work without a presentation window. [Runtime commands and options](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/README.md#quickstart)

## Use a published tool

The v0.6.1 release lists default-feature CLI archives for Linux x86-64, macOS arm64, and Windows x86-64. Use the published checksums. The native Mac app and optional feature builds are separate. [v0.6.1 downloads](https://github.com/hffgzktbcc-blip/ounce-core/releases/tag/v0.6.1) · [Release scope](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/releases/v0.6.1.md) · [Local Mac app preview](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/MAC_APP.md)

The separate diagnosis toolkit v0.2.0 can inspect its retained examples offline with Python 3.9 or newer. Replay has additional runtime and input requirements. [Toolkit download](https://github.com/hffgzktbcc-blip/ounce-core/releases/tag/diagnosis-v0.2.0) · [Diagnosis CLI guide](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/DIAGNOSIS_CLI.md)
