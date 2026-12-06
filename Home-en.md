# MemStress Wiki (English)

**中文**: https://github.com/guagua159/MemStress/wiki/Home

Depth documentation, looked up on demand. The README covers "what it is, how to start, how to read the result"; this wiki covers the details.

## Pages

| Page | Contents |
|---|---|
| [Usage guide](Usage-en.md) | The full guide: prerequisites, step-by-step operation, how to use each feature |
| [Tuning timings](Tuning-en.md) | The four-step workflow while overclocking, and how to read the error distribution |
| [Test patterns](Patterns-en.md) | What each of the 8 fault models stresses, which real fault model it maps to, and why it is built that way |
| [FAQ](FAQ-en.md) | What Task Manager shows for memory? CPU at 50%? The three report states? Log cleanup? |
| [Command line](CLI-en.md) | Every self-test flag, CI integration, log formats |
| [Contributing](参与开发.md) | Environment setup, code layout, the verification checklist, adding a new pattern |

## Three rules (what this project does and does not do)

1. **No third-party binaries are downloaded.** External tools (y-cruncher and friends) are placed by the user in `tools\<id>\`; the program only discovers and invokes them. If third-party binary files are genuinely needed (kernel drivers, toolchains and the like), the maintainer's agreement comes first. NuGet packages are not covered by this — see [Contributing](参与开发.md) for the dependency policy.
2. **If it cannot be measured, say so.** An unreadable event log is written as "not monitored", never as "no events"; an aborted test never gets a "pass".
3. **Performance is detection power.** No locks, no logging, no allocation in the stress hot path. Throughput is not the goal in itself — trading throughput for coverage is allowed, but the trade-off must be stated.

## Glossary

| Term | Meaning |
|---|---|
| **Pattern** | One fault model, i.e. one way of stimulating the memory. There are 8 — see [Test patterns](Patterns-en.md) |
| **Block** | A contiguous chunk of allocated memory, roughly 128 MiB. The number of blocks decides how many workers can run in parallel |
| **Slice** | The length read/written at a time within a block, default 4× the smallest L3. Slicing exists to make the read-back bypass the cache |
| **Settle** | The idle period in the Retention pattern: write, leave the memory alone, then read it back |
| **WHEA** | Windows Hardware Error Architecture — hardware-level memory errors that were detected and corrected |
| **Cross-check** | Running an external tool (y-cruncher) to cover what pure memory verification cannot reach |

## Feedback

- Problems: open an [Issue](https://github.com/guagua159/MemStress/issues)
- Discussion: [Discussions](https://github.com/guagua159/MemStress/discussions)
