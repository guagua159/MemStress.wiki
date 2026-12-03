# Test patterns

**中文**: https://github.com/guagua159/MemStress/wiki/测试模式

8 fault models, each stressing something different. Algorithm correctness follows the [MemTest86 official algorithm description](https://www.memtest86.com/tech_memtest-algoritm.html).

## Quick reference

| Pattern | What it stresses | Fault model class |
|---|---|---|
| `MovingInversion` | Data bus, write buffer | General read/write |
| `AddressAsData` | Address decoding | Address decoding |
| `RandomFill` | Data integrity | Data integrity |
| `BlockCopy` | Memory controller, cache coherence | Block copy |
| `WalkingOnes` | Bit lines, adjacent-bit crosstalk | General read/write |
| `Checkerboard` | Directional adjacent-cell coupling | General read/write |
| `ModuloX` | Stepping around the write buffer and cache | General read/write (cache-independent) |
| `Retention` | Insufficient refresh, weak retention | Cell behaviour |

The first 7 are grouped into profiles automatically (see [Tuning timings](Tuning-en.md)); `Retention` must be ticked and run on its own.

## The patterns in detail

### MovingInversion

Walks the block, verifies each location, then writes the complement; forward and reverse passes. Stresses the data bus and the write buffer.

### AddressAsData

Writes the in-block offset into memory and verifies it back — **specifically targeting address-decoding errors**. This pattern has a special property: it writes the address itself into the data, so the error content tells you which address bit was decoded wrongly. No other pattern has that.

### RandomFill

Writes a seeded random byte stream and compares the whole block back. The broadest coverage, and the slowest.

### BlockCopy

Copies whole blocks between neighbouring blocks in both directions and verifies. Stresses the memory controller and cache coherence.

### WalkingOnes

Walks a single bit through each byte position, covering the whole block. Stresses bit-line faults and adjacent-bit crosstalk.

### Checkerboard

Fills with 0x55/0xAA and runs both polarities. Targets directional adjacent-cell coupling — coupling faults are usually directional, so testing only one polarity misses half of them.

### ModuloX

Writes and reads with a full-block traversal in between, stepping around the cache and the write buffer.

**Why it exists**: algorithms that read back immediately have an inherent weakness — the write may still be sitting in the store buffer, or the data may still be in cache, so the read returns the buffered/cached value rather than what is actually in DRAM. The memory has a fault, yet the test reports a pass.

MemTest86 designed Modulo-X for exactly this, and says:

> "caching, buffering and out of order execution will interfere with the moving inversions algorithm and make [it] less effective"

The cost is roughly 4x slower, and the strided access wastes bandwidth — that is inherent to the pattern, not an implementation flaw.

### Retention

Fill → **leave the memory idle for a while** → read back and verify.

**What it catches**: the other 7 patterns are all "write, then read straight back". Such stimulation is inherently blind to charge leakage and weak refresh — the data was just written, the charge has not had time to leak, so of course it reads back correctly.

The real failure looks like this: write → a long stretch with no access → read back and the charge is no longer there. During that stretch DRAM relies on its own refresh to preserve the data; if the refresh interval (tREFI) is too long or the voltage too low, bits drop out.

MemTest86's Test 10 (Bit Fade) is the same idea, with `BITFADESECS` defaulting to 300 seconds and ranging from 180 to 600000 seconds.

**Implementation notes**:

- Writing uses a deterministic 0x55/0xAA pattern with **non-temporal stores** — the data must actually be in DRAM, otherwise you are idling cache lines rather than memory cells.
- The idle wait is cancellable rather than a `Thread.Sleep`, so pressing stop responds immediately.
- `SetThreadExecutionState` blocks system sleep during the wait — sleeping would make the elapsed-time baseline wrong.
- `BytesDone` does not advance while idling (no reads or writes happen). The progress bar stopping is accurate, not a bug.

## Where the fault models come from

The `FaultKind` enum maps onto the classic fault model set: stuck-at, transition and coupling.

Source: [EDN — Memory fault models and testing](https://www.edn.com/memory-fault-models-and-testing/).
