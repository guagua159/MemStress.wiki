# Large pages

**中文**: https://github.com/guagua159/MemStress/wiki/大页

## What they are

The operating system allocates physical memory in **2 MB** units instead of the default 4 KB.

**Benefit**: far fewer TLB (translation lookaside buffer) entries, so address translation costs less and the same TLB covers a larger address space.

For this tool, better coverage means **more of the physical memory can actually be tested**.

**Run as administrator if you can** — that is what makes large pages (2 MB) available. Running without elevation falls back to 4 KB pages automatically, and both the UI and the report state which allocation was used.

## How to enable them

This needs administrator rights and goes through the Windows "lock pages in memory" privilege (`SeLockMemoryPrivilege`).

1. Press Win+R, type `secpol.msc` and press Enter.
2. Expand **Local Policies** → **User Rights Assignment**.
3. Find **Lock pages in memory** and open it.
4. Click "Add user or group" and add the Windows account you actually use.
5. Confirm, then **sign out and back in** (or reboot) — the privilege is assigned at logon, so it does not take effect otherwise.
6. Run MemStress as administrator.

To check whether the privilege is in place:

```powershell
whoami /priv | Select-String Lock
```

Seeing `SeLockMemoryPrivilege` there means it is active.

## What they buy you

| | 4 KB pages | 2 MB large pages |
|---|---|---|
| TLB coverage | 512× as many entries for the same memory | An order of magnitude fewer entries |
| Address translation cost | Relatively high | Low |
| Share of physical memory testable | Slightly lower | Slightly higher |

The report's "allocation method" field states which one was used, so a downgrade is never silent.

## Without them

The tool falls back to 4 KB pages automatically. Nothing breaks; coverage is simply a little lower, and both the "System" card in the UI and the report say so.

## NUMA

On multi-socket or large-memory machines the tool allocates per NUMA node, and the "System" card shows `NUMA nodes: N`.
