# Command line

**中文**: https://github.com/guagua159/MemStress/wiki/命令行

## Self-test flags

For verifying that the program itself works. Exit code `0` means pass, `2` means fail.

```bash
# Basic run
MemStress.exe --selftest --seconds 8 --percent 0.2

# Deliberately corrupt one byte to verify the error-reporting path
MemStress.exe --selftest --seconds 8 --percent 0.2 --inject-error

# External tool orchestration (does not need a real tool)
MemStress.exe --toolselftest

# WHEA event parsing and verdict logic
MemStress.exe --wheaselftest

# Which tools were found, and which directories were searched
MemStress.exe --toolscan

# y-cruncher log parsing and failure detection
MemStress.exe --yctailtest

# CSV escaping and log-write-failure degradation
MemStress.exe --p0test

# The chunk size recommendation algorithm
MemStress.exe --chunksizingtest

# The chunk size contract
MemStress.exe --arena-guard

# The language-pack guard (duplicate keys / matching zh-en key sets)
MemStress.exe --langpacktest
```

`--selftest` output is fixed Chinese, so scripts can grep for assertions.

## Stress test parameters

```
--seconds N           run time in seconds (default 8)
--percent P           memory fraction 0.01–0.95 (default 0.85)
--chunk N             chunk size in MiB (default 256)
--profile NAME        quick | thorough | custom
--pattern NAME        run a single pattern (see the test patterns page)
--patterns A,B,C      which patterns to run in custom mode (--profile custom),
                       comma separated. Giving none is an error and exits —
                       it no longer silently runs all of them.
--inject-fault NAME   fault type to inject (ByteFlip / StuckAt / BitFlip / BusLane /
                       AddressAlias / Coupling / RowStripe / Burst / Intermittent)
--inject-error        deliberately inject an error (with --selftest)
--retention-seconds N settle time for the retention test (default 300, range 180–3600)
--stop-on-errors N    stop once N errors have accumulated; 0 = never (default)
--stop-on-first-error with --inject-error: stop at the first error (used by the
                       matrix; --seconds becomes an upper bound)
--skip-sysinfo        skip machine-info collection (faster in CI)
--report PATH         report output path (default: report.md in the session folder)
--help                show the full usage text
```

## CI integration

The repository ships a GitHub Actions workflow: build → eight self-tests → fault-injection matrix.

The matrix is a **detection-power regression**: 7 patterns × 9 injected faults, asserting that every combination is detected. A change to the engine, the de-duplication logic or the injection path can turn some combination from "detected" into "silently not reported", and the ordinary self-test only exercises the default patterns, so it would not catch that.

Whether the matrix runs is decided automatically by whether the change touches detection power (`scripts/should-run-matrix.sh`), plus a weekly run on Mondays. To force it: pick the workflow on the Actions page and set `force_matrix=true`.

The matrix script also runs locally:

```bash
bash scripts/matrix-test.sh
```

## Log formats

In the session folder:

| File | Format |
|---|---|
| `errors.csv` | `timestamp,thread,pass,pattern,block,offset,address,expected,actual,width_bytes` |
| `errors.jsonl` | one JSON object per line |
| `session.json` | machine info, parameters, version |
| `report.md` | the report |
| `run.log` | process log |

**Downstream tools parse by column name — do not rename columns.**

## Throughput accounting

`BytesDone` is "logical bytes covered", counted once per 4 MiB slice, so it is **not comparable across patterns** — each pattern does a different amount of real traffic (`WalkingOnes` does 10×len, `MovingInversion` does 3×len).

Compare performance only within the same pattern and the same parameters. To quantify one pattern on its own, use `--pattern <name>`.
