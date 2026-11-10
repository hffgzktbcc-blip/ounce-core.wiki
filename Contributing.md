# Contributing

| Path | First useful contribution |
|---|---|
| Documentation and usability | Pick a scoped issue and check for existing work. Documentation edits can start in a fork with the browser editor. [Contribute page](https://github.com/hffgzktbcc-blip/ounce-core/contribute) · [Contributor guide](https://github.com/hffgzktbcc-blip/ounce-core/blob/main/CONTRIBUTING.md) |
| Independent testing | Run a documented recipe and share the result, including mismatches and setup failures. [ARM64 testing #248](https://github.com/hffgzktbcc-blip/ounce-core/issues/248) · [RomFS reproduction #190](https://github.com/hffgzktbcc-blip/ounce-core/issues/190) |
| New differential case | Pick a public, appropriately licensed program. Pin the source, share test cases across builds, keep the expected result and record what the oracle covers. [Add a program](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/ADD_A_PROGRAM.md) |
| Runtime and evidence tooling | Preserve an observed failure, add a focused repair and validate against the unchanged expectation. Record engine identity and any fallbacks. [Failure-to-reproduction example](https://github.com/hffgzktbcc-blip/ounce-core/blob/9bec57ba06b9714e6dda944dff65eb1b76b29b7b/docs/FAILURE_TO_REPRODUCTION.md) |

Use a topic branch and open a focused pull request. The contributor guide asks for signed-off commits (`git commit -s`). Include what changed, the command or artifact reviewers can use, the checks that passed, and gaps in validation. Keep runtime inputs within the [Provenance and Licensing](https://github.com/hffgzktbcc-blip/ounce-core/wiki/Provenance-and-Licensing) policy. [Repository contribution workflow](https://github.com/hffgzktbcc-blip/ounce-core/blob/main/CONTRIBUTING.md)

Use [Discussions](https://github.com/hffgzktbcc-blip/ounce-core/discussions) for questions and follow the repository security reporting instructions for vulnerabilities. [Security policy](https://github.com/hffgzktbcc-blip/ounce-core/blob/main/SECURITY.md)
