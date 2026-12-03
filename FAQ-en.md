# FAQ

**中文**: https://github.com/guagua159/MemStress/wiki/常见疑问

## Task Manager shows only a few dozen MB of memory

The tool prefers large pages (2 MB), and **large pages are not counted in the process working set** — which is exactly what Task Manager's "Memory" column reads.

Measured comparison (with about 2.4 GiB allocated):

| Task Manager column | Shows |
|---|---|
| Memory (working set) | roughly 54 MB |
| Commit size (private bytes) | roughly 2400 MB ← this one reflects the real allocation |

To see the real figure, add the **Commit size** column in Task Manager, or watch the overall memory graph on the Performance tab.

The tool's own "System" card and the report state the actual allocation, so you can compare.

## CPU sits at 50% and the fan does not spin up

This is a **memory-bandwidth-bound** workload, not a compute-bound one.

- The engine starts one worker per **physical** core (8 physical / 16 logical here), so total utilisation lands around 50%. Skipping SMT is deliberate: for memory testing hyperthreading only slows the siblings down, and MemTest86 disables it by default too.
- The hot loop is just "vector read → compare → write". The bottleneck is DRAM, not the execution units. At a measured throughput in the low tens of GiB/s, more than half the memory bandwidth is already in use while most of the CPU's execution capacity is idle.
- Compare with Prime95 and similar CPU burners, which run dense floating-point/AES work, draw close to TDP and audibly ramp the fan. This tool draws and heats far less.

### How to confirm it is really running

1. Task Manager → Performance → CPU → right-click and switch to the "Logical processors" view. You should see **half the cores busy and half idle** (physical cores and their SMT siblings come in pairs). All idle would mean it really is not running.
2. The throughput the tool reports, multiplied by two (one read pass, one write pass), should approach more than half your memory bandwidth.
3. The session folder has a complete `run.log`, and `errors.csv` has at least the header row.

If you want the CPU loaded hard enough to hear the fan, run the y-cruncher cross-check — that one is genuinely compute-heavy.

## Large pages

Memory allocated in 2 MB units instead of the default 4 KB.

**Benefit**: far fewer TLB (translation lookaside buffer) entries, so address translation costs less and the same TLB covers a larger address space.

**How to enable**: see [Large pages](LargePages-en.md).

**Without them**: the tool falls back to 4 KB pages automatically, coverage drops slightly, and both the UI and the report say which one was used. It never degrades silently.

## The report's pass / fail / not-tested states

- **Pass**: the run completed, byte-level verification found zero errors, and the WHEA event log was readable with no records.
- **Fail**: memory verification reported errors, or WHEA had records.
- **Not tested**: the test was aborted before finishing.

Two more cases are stated separately:

- When the WHEA event log **cannot be read**, it says "not monitored" — that is not the same as "no events".
- When the y-cruncher cross-check **did not complete**, it says "cannot determine" — not "pass".

## What "previous session ended abnormally" means

While running, the tool keeps recording where it is (`heartbeat.txt` in the session folder, written over in place and deleted on a normal finish).

If that file is still there on the next launch, the previous run **did not reach a normal finish** — possibly a blue screen, a power loss, or a force-kill.

The UI shows a banner and the report has a "previous session ended abnormally" section. That section is **reference only and does not affect this run's verdict**.

"Abnormal end" states a fact; it does not infer a cause.

## Log folders are cleaned up

To keep a long-running install from piling up tens of thousands of folders, old session directories are removed by category:

| Category | Kept |
|---|---|
| GUI tests | the most recent 50 |
| y-cruncher | the most recent 20 |
| various self-tests | 10–20 each |

Anything beyond that is **removed oldest first, and cannot be recovered**. `logs\dumps` (crash dumps) and any folders you create yourself are left alone.

Back up the `logs` folder first if you want to keep the history.

## "Passes" and "Duration" — only one can be filled

The engine's rule is that **the duration is ignored when passes > 0**. The UI makes that explicit: fill one and the other greys out and shows 0.

- **Nothing happens while you are typing** — you can clear and retype freely; it takes effect on **Enter** or when focus leaves.
- **To hand control to the other field**: set the current one to **0** and press Enter.
- Two fields both showing numbers while only one is in effect is the easiest thing to misread. That cannot happen here.

## A few numbers on the UI

| Where | What it means |
|---|---|
| "Auto" / "Manual" | Whether the chunk size was computed by the program or typed by you. When manual, a "Back to auto" button appears next to it |
| "X MiB · N blocks · good parallelism" | The recommended size, how many blocks that yields, and whether there are enough for all workers (fewer blocks than cores leaves workers idle) |
| "Total I/O" | Logical bytes covered — **not comparable across patterns** (each does a different amount of real traffic) |
