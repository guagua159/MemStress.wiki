# Usage guide

**中文**: https://github.com/guagua159/MemStress/wiki/使用说明

The full contents of the `使用说明.txt` shipped with the release archive, plus a few details that only make sense on a page.

## Required: install the .NET 10 Desktop Runtime

The program needs the **.NET 10 Desktop Runtime** (.NET Desktop Runtime 10.0).
Without it, double-clicking `MemStress.exe` gives you:

```
You must install .NET to run this application.
```

Download: https://dotnet.microsoft.com/en-us/download/dotnet/10.0

On that page, find the "Run desktop apps" section and get the x64 **.NET Desktop Runtime**.

Two things to note:

1. The plain ".NET Runtime" is not enough — that one is for console programs. This is a GUI app and needs the Desktop Runtime.
2. It must be version 10.x. Versions 8.x and 9.x will not run it.

To confirm it is installed, open a command prompt and run

```
dotnet --list-runtimes
```

The output should include `Microsoft.WindowsDesktop.App 10.x.x`.

## How to use it

1. Extract to any directory (do not double-click it inside the archive)
2. Double-click `MemStress.exe`
3. Pick a profile (default "Quick"), adjust the memory percentage (default 85% of available memory)
4. Click "Start Test"

Running as administrator is recommended: that is what enables large pages (2 MB), which improves coverage. Running without elevation falls back to 4 KB pages automatically, and both the UI and the report state which one was used.

For the full steps to enable large pages, see [Large pages](LargePages-en.md).

## Things that save you time

**Your parameters are remembered.** Passes, duration, thread count, chunk size, error limit, profile and memory percentage all survive a restart. Change whatever you like; it saves as you go.

**Test patterns can be ticked individually.** The profile is just a shortcut: "Quick" ticks 3 patterns, "Thorough" ticks all 8. Every checkbox below can be changed on its own — once you do, the profile switches to "Custom" automatically, so what the interface shows is always what will actually run. Your selection is remembered too.

**You do not have to fill in the chunk size.** The program works it out from your memory, core count and cache size, and shows its reasoning underneath. It is labelled "Auto" or "Manual" next to the field; if you set one by hand, click "Back to auto" to hand it back.

**Passes and duration take only one.** Fill one and the other greys out. Press Enter to apply (or click elsewhere). To switch, set the current one to 0 and press Enter.

Mistypes are fine: type letters into the passes field and the program puts the number back and tells you below the field.

**You can set "stop after N errors".** 1 stops on the first error, which is useful for a quick answer on whether a setting is viable. 0 runs to the end.

**The report is generated automatically** — no button to press.

**Closing the program while a test is running** asks "are you sure?" first. Choosing "No" continues; choosing "Yes" exits, and that run produces no report.

**"Retention test" is opt-in** and only appears when ticked. It writes the data, leaves the memory idle for a while (300 seconds by default), then reads it back — the only way to check whether memory can hold its data over time. The other patterns read back immediately and cannot catch that. It is slow, so leave it unticked for everyday use.

It is always unticked when the program starts (the settle duration is remembered), so you never end up running it by accident after ticking it once.

**The top-right of the window switches between Chinese and English**, following the system language by default.

## Where the results are

Each test creates a session folder under the program's `logs\` directory:

| File | Contents |
|---|---|
| `session.json` | Machine info, parameters, version |
| `errors.csv` | Error details, opens directly in Excel |
| `errors.jsonl` | Same, as JSON Lines |
| `report.md` | The test report (generated automatically) |
| `run.log` | Process log (useful when troubleshooting) |
| `heartbeat.txt` | Where the program got to (kept only after an abnormal exit) |

The "Report" tab shows the report and opens the log folder.

## If the program exits unexpectedly

While running, the program keeps recording where it got to. If the previous run ended in a blue screen, a power loss or a force-kill, the next launch shows a banner telling you which block it stopped at.

The report also has a "previous session ended abnormally" section. It is reference only and does not affect this run's verdict.

## About old logs

To keep a long-running install from piling up tens of thousands of folders, the program prunes old session directories: the most recent 50 GUI tests, 10–20 of each kind of self-test, removing the oldest first.

This happens on first launch and cannot be undone. Back up the `logs` folder first if you want to keep the history.

`logs\dumps` (crash dumps) is left alone, and so are any folders you put there yourself.

## Optional: cross-check with an external tool

The program contains no third-party tools and never downloads any.

For a y-cruncher cross-check, obtain it yourself from its site and put it in `tools\ycruncher\`:

https://www.numberworld.org/y-cruncher/

Without it everything still works — you just lose that one extra cross-check.

While a cross-check is running, the "Start Test" button greys out: two tests cannot run at the same time.

## Caution

A stress test keeps memory and CPU at full load, which can destabilise the system or cause data loss. Please assess the risk yourself.

## License

MIT licensed. Source: https://github.com/guagua159/MemStress
