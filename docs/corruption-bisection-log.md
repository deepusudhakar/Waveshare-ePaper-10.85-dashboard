# Corruption bisection log

Durable record of the time-gated soak-test bisection (see the session plan
for full context/protocol). One entry per step; survives session resets so a
mid-investigation context loss doesn't cost re-derivation.

## Step 1 — `develop` tip (`e91a3a3`)

**Question:** is `develop` itself stable under a real 24h soak, given
corruption has returned (hours-scale, not the earlier seconds-scale
`Clear()`-triggered power bug)?

**Started:** 2026-07-05, service `ActiveEnterTimestamp` 12:50:24 CDT
(Pi `uptime -s` 12:12:08 CDT same day — unchanged across the deploy, i.e. no
reboot at start).

**24h target:** 2026-07-06 ~12:50 CDT.

**Baseline snapshot (2026-07-05 13:09:35 CDT, ~19 min into the run):**

| Signal | Value |
| --- | --- |
| HEAD | `e91a3a3` |
| Service ActiveEnterTimestamp | 2026-07-05 12:50:24 CDT |
| Pi uptime since | 2026-07-05 12:12:08 CDT |
| `vcgencmd get_throttled` | `0x0` |
| Core volts | 1.2563V |
| Temp | 50.5°C |
| Partial Refresh count | 57 |
| Full Refresh count | 0 (expected — needs ~600 cycles) |
| Errors/exceptions in journal | 0 |
| Dashboard process RSS | 100876 KB (~98.5 MB) |

**Checkpoints:**

- **2026-07-05 13:20:32 CDT (~30 min into the run) — FAILED.** User reports
  panel visually corrupted: column dividers crisp, everything else blank
  except a barely-visible ghost of the weather icon/temperature in column 2.
  Confirmed via photo. Matches the "thick strokes survive, thin content
  vanishes" signature from the earlier (pre-Argon-supply) corruption episode.
  **Zero repeated `Clear()` calls** since the single one at boot — only 30
  normal once-a-minute partial refreshes. Snapshot at time of failure:
  `vcgencmd get_throttled=0x0`, core 1.2563V, temp 49.4°C, 0 errors/exceptions
  in the journal, RSS 99804 KB (down slightly from the 100876 KB baseline —
  no leak). The app has no idea anything is wrong; every refresh logged clean.

**Verdict: FAILED at ~30 minutes**, far short of the 24h target. This is a
significantly faster failure than the "hours" timescale that motivated this
whole bisection, and critically happened with **no heavy `Clear()` load at
all** — undermining the theory that insufficient current specifically during
`Clear()` was the sole mechanism. Given zero app-level signal of trouble
(clean power reading, zero errors, stable RSS) on code that is plain
`develop` with none of this session's other changes even present, this points
away from software and toward hardware: either the Argon supply is drifting
under far lighter conditions than previously tested, or the panel/HAT itself
is degrading. See session discussion for next steps.

---

## Housekeeping note

Persistent journald was attempted this session (masking a Raspberry Pi OS
vendor drop-in that forces `Storage=volatile`) and **reverted** — config was
verified correct but the host never actually achieved persistence for reasons
not identified in a reasonable debugging window. See `AGENTS.md` history /
session notes if picking this up again later. Mitigating for this soak via
the checkpoint snapshots above instead of relying on logs surviving a reboot.
