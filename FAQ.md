# FAQ

**Is this a Switch or Switch 2 emulator project?**<br>
Ounce-Core's current direction is ARM64 execution and verification research. Its earlier Switch homebrew paths supply regression inputs. The legacy frame-oracle results cover specified first-frame observations. [Project vision](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/VISION.md) · [Evidence and Limits](https://github.com/hffgzktbcc-blip/ounce-core/wiki/Evidence-and-Limits)

**Can I run a normal Linux ARM64 application?**<br>
The experimental `run-elf` path accepts a subset of static little-endian AArch64 ELF executables and models selected syscalls. Dynamic executables and static PIE are rejected. The measured cases and runner contract are the best way to assess a candidate program. [ELF runner limits](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/verify/linux-elf/README.md#honest-limits)

**Do I need an ARM64 machine or a console SDK?**<br>
Use the browser for instruction stepping. The documented static ELF harness works without a console SDK, including on a tested x86-64 host. The hardware reference and native execution paths require AArch64. The NRO differential recipe also needs devkitA64 to build the guest fixtures. [Getting Started](https://github.com/hffgzktbcc-blip/ounce-core/wiki/Getting-Started) · [Testing and Reproduction](https://github.com/hffgzktbcc-blip/ounce-core/wiki/Testing-and-Reproduction)

**What does a match establish?**<br>
The observed output agreed with the declared reference on that case, within the comparison scope. Check the actual engine, skips, oracle, and reference identity before using the result. [Evidence and Limits](https://github.com/hffgzktbcc-blip/ounce-core/wiki/Evidence-and-Limits)

**Why is native agreement tracked separately?**<br>
The native path executes on the host CPU. Agreement there helps check the harness, toolchain, and loader. Interpreter and JIT comparisons test emulated execution. [Project limits](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/LIMITS.md)

**What should I do with a mismatch or unsupported instruction?**<br>
Keep the original result and exact command, record the program or instruction input and actual engine, and share the report with the matching issue or a focused bug report. [Contributing](https://github.com/hffgzktbcc-blip/ounce-core/wiki/Contributing)

**Where can I find current plans and download scope?**<br>
Use the active plan for acceptance criteria and each release page for the exact assets. [Active plan](https://github.com/hffgzktbcc-blip/ounce-core/blob/main/PLAN.md) · [GitHub Releases](https://github.com/hffgzktbcc-blip/ounce-core/releases)
