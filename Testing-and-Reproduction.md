# Testing and Reproduction

## Pick the check that answers your question

| Question | Check |
|---|---|
| Does a local change preserve the runtime's tested behavior? | Run `cargo test --release --locked` and, for the CLI self-check, `cargo run --release --locked -- test`. Use the relevant feature suite for changes to optional paths. [CI matrix](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/.github/workflows/ci.yml) |
| Does a pinned library match a fresh host build without a console SDK? | Use the static Linux ELF LZ4 recipe below. |
| Do selected cases match on real ARM64 hardware? | Use the ARM64 differential recipe below. |
| Can I inspect a historical failure? | Run the diagnosis toolkit's offline `example` command on the SDL2 observations, or follow the FMUL instruction replay recipe. [Diagnosis CLI](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/DIAGNOSIS_CLI.md) · [Instruction dossier](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/INSTRUCTION_DIAGNOSIS.md) |
| Do legacy homebrew frame oracles still match? | Use the canonical corpus workflow and its documented setup. [Ounce-Verify corpus run](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/verify/README.md#bounded-corpus-execution) |
| Can another engine consume a published trace? | Use the v0.1.0 conformance seed and its adapter contract. [Conformance suite](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/conformance/arm64-v0.1.0/README.md) |

## Static Linux ELF without a console SDK

From the repository root, use Rust, Python, a host C compiler and Zig. The recorded recipe tested Zig 0.17.1. The work directory must be new.

```sh
git rev-parse HEAD
cargo build --release --locked --features native-jit
python3 scripts/verify_linux_elf.py --work target/linux-lz4 \
  --elf-cc 'zig cc -target aarch64-linux-musl'
```

The script builds the pinned LZ4 cases for the host and as a static AArch64 ELF. It runs Tier-3 and Tier-4 and compares their output with the fresh host output. Read `report.json` in the work directory for the actual engine identities, exit status, binary hashes, and output. A fallback or mismatch fails the comparison. [Prerequisites, variants, and retained reports](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/verify/linux-elf/README.md#lz4-without-a-console-sdk)

## ARM64 hardware differential

Use an Apple Silicon Mac or ARM64 Linux host, Rust, Git, Python, a C compiler, make, and the devkitA64 toolchain. Follow the linked guide for toolchain setup. From the source checkout:

```sh
git rev-parse HEAD
cargo build --release --features "nce native-jit"
python3 scripts/verify_differential.py --nro --json differential-result.json
```

Compare the fresh host result to the committed reference separately from each engine's result. A host/reference disagreement can reflect host or toolchain differences. Record skips explicitly. The NRO execution flag is needed for the guest comparison in this recipe. [Full reproduction guide](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/REPRODUCE.md)

## Preserve the result

Keep the commit, host CPU and OS, toolchain versions, command, pinned inputs and hashes, actual engine, exit status, and reports. For a mismatch, attach the first differing line, register, or pixel observation and preserve the original expectation. For a skipped or blocked case, record the missing prerequisite or error. [External report template](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/community/EXTERNAL_TEST_REPORT.md) · [ARM64 results issue #248](https://github.com/hffgzktbcc-blip/ounce-core/issues/248)
