# wireskein-captures

Real captures for measuring [WireSkein](https://github.com/Open-Embedded-Probe/wireskein)'s analysis, each with a truth
taken outside WireSkein (the debugger's or the firmware's own record, what was read or written).

These are the raw streams. WireSkein's algorithm bench (`bench/` of wireskein) reads its own copies under
`bench/data/`: each capture cut to the operation it holds, with the truth beside it; the copy's `SOURCE.json` names
this repository's commit and each file it came from.

Captures are taken here: each directory's `tools/` takes them (`capture.py`), checks the truth (`truth.py`) and cuts them for the bench (`publish.py`). Only what is taken and settled is copied into wireskein's `bench/data/` by `publish.py` (nothing is taken in wireskein's working tree).

| Directory | What |
|---|---|
| `l103-linke-2026-11-17/` | A WCH-LinkE's RVSWD to a CH32L103C8T6, taken by an OEP ESP32-P4X at the LinkE's pins at 160 MS/s: 103 ch32rv operations (the LinkE's speeds high / medium / low, and more), and 4 operations at 26 capture rates (160 MHz to 627 kHz, whole and fractional dividers). Truth: ch32rv's USB record (its DMI operations) and what it read |
| `v003-linke-2026-11-17/` | A WCH-LinkE's SWIO to a CH32V003F4P6, taken by the same P4X on the one SWIO line at 160 MS/s (the LinkE's two-line RVSWD try on attach in 3 runs of their own). The operations of the L103 set, and 5 capture rates. Truth: ch32rv's USB record and what it read |
| `v203-linke-2026-11-17/` | A WCH-LinkE's RVSWD to a CH32V203C8T6, taken by the same P4X on both lines at 160 MS/s (the fast transfers' SWCLK high some 19 ns). The 14 operations at the LinkE's speeds high and low and 9 more (not all: the wiring was loose). Truth: ch32rv's USB record and what it read |
| `x315-linke-2026-11-20/` | A WCH-LinkE's SWIO to a CH32X315MCU6, taken by the same P4X on the one SWIO line at 160 MS/s: the 14 operations at the LinkE's speeds high / medium / low and 3 more target infos (45 runs, 3 of them failed attaches). `two-wire/`: 9 runs switching from one line to two (50 MS/s, SWIO and SWCLK: DMI `0x7E` and `0x7D` written, the LinkE's `ee 02` / `ee 03`). Truth: ch32rv's USB record and what it read |
| `x035-swio-2026-11-21/` | OEP probes' SWIO taken by an OEP ESP32-P4 at 80 MS/s (no target on the line): the ESP32-P4's own frames, which attach a V003, and a CH32X035's builds (three that do not, two that do). Truth: the same build attaching a V003 |
| `x035-rvswd-2026-11-21/` | OEP probes' RVSWD attaches taken by an OEP ESP32-P4 at 80 MS/s (no target on the lines): the ESP32-P4's own and a CH32X035's; with no answer, only the search's slow speed |
| `wire-linke-p4-2026-09-25/` | A WCH-LinkE's RVSWD / SWIO to a CH32L103, V203 and V003, taken by an OEP ESP32-P4 at 50 to 160 MS/s: ch32rv's 12 operations per target and more. Truth: ch32rv's USB record and what it read or wrote. From wch-protocols (its README says how) |
| `v103-linke-long-2026-11-06/` | A WCH-LinkE's long-form RVSWD to a CH32V103 at its three speeds, taken by an OEP ESP32-P4X at 20 / 80 MS/s, with ch32rv's output; an OEP probe's short-form attach the V103 does not answer, and a V208 that does. From wch-protocols |
| `linke-speed-codes-2026-09-25/` | A WCH-LinkE's SWCLK at each of its speed settings, to a CH32L103 / V203, taken by an OEP ESP32-P4 at 50 MS/s. From wch-protocols |

Each run (but in the three from wch-protocols, which keep their own layout) is wireskein-run/1 (`run.json`, `c0001.wireskein`) with `take.json` (how it was taken), `truth.json`
(the truth), `reading.json` (WireSkein's reading at the time: not truth), and the debugger's own files.

MIT License (see `LICENSE`).
