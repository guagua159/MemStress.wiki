# Tuning timings

**中文**: https://github.com/guagua159/MemStress/wiki/调时序

How to use MemStress while overclocking memory. Applies after changing XMP/EXPO, DDR4/DDR5 timings, DRAM voltage or SoC voltage.

## The four-step workflow

### 1. Screen fast

Pick the "Quick Check" profile, set "Stop after N errors" to `1`, run for a few minutes.

If it errors, look at where the errors land in the report; if it's clean, continue. The point of this step is to **discard obviously unstable settings quickly**, rather than running the full duration every time.

### 2. Locate

Read the error table in the report (both `errors.csv` and `report.md` have it).

| What you see | Usually points at |
|---|---|
| Errors clustered in a few blocks / one address range | A bad region, or an address-decoding problem |
| Errors spread across the whole range | A timing, voltage or IMC margin problem |
| Errors within seconds | The margin is already thin; consider loosening tCL/tRCD/tRP or raising DRAM voltage |
| Errors only after a long run | More likely temperature or a cumulative effect; check cooling and `tREFI` |
| Only one pattern failing | A data- or access-pattern-sensitive fault |
| Every pattern failing | Something global |

### 3. Confirm

Set "Stop after N errors" back to 0, pick the "Deep" or "Thorough" profile, and let it run for a few hours.

Re-run after every parameter change.

### 4. Cross-check

Tick "Run y-cruncher cross-check after the test".

Pure memory verification cannot reach CPU-side or some controller behaviour; y-cruncher covers that gap.

## Which patterns each profile covers

| Profile | Patterns | Covers |
|---|---|---|
| Quick Check | 2 | moving inversion, address-as-data |
| Standard | 4 | adds random fill, block copy |
| Deep | 6 | adds walking ones, checkerboard |
| Thorough | 7 | adds modulo-X (~4x slower) |
| — | 8 | "Retention test" must be ticked and run on its own |

**Why "Retention test" is not in a profile**: it needs several minutes of idle time, so putting it in a profile would make every ordinary test start with a five-minute wait.

What each pattern stresses: see [Test patterns](Patterns-en.md).

## A note on DDR5

DDR5's on-die ECC corrects single-bit errors **inside the memory chip** and **does not report them to the system**. That means:

- Some weakened cells are quietly repaired by the hardware and software never sees them;
- On a double-bit error, on-die ECC may mis-correct it into a triple-bit error, which is even more subtle;
- So "zero errors" is **weaker evidence on DDR5** than on DDR4.

DDR5 users should soak longer.

## It cannot tell you which stick is at fault

This is a hard limit of the tool, not a defect. The address-to-slot mapping is not public on Intel and requires reading PCI registers on AMD, none of which user-mode code can do.

The only practical method is **swapping and bisecting**: exchange sticks in pairs and see whether the errors follow them.
