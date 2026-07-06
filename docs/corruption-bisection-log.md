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

## Step 2 — fallback isolating control (zero app code, ~1h fast test)

**Question:** given Step 1 failed in ~30 min with zero repeated `Clear()`
calls and zero app-level errors, does the panel corrupt even with *no
dashboard application code at all* — just the vendored driver + a minimal
clock loop? Given the fast failure signal from Step 1, this uses a short
(~65 min) window instead of a full 24h soak — plenty of margin over the
30-minute failure timescale just observed.

**Setup:** `/opt/epaper-demo/disp_soak.py` — modified from the existing demo
script (`disp.py`) to loop 65 times at a realistic ~60s cadence (matching the
real dashboard's refresh rate) instead of 10 rapid-fire iterations, with a
single `Clear()` at start and end only — no repeated heavy-load calls during
the loop. Uses the demo repo's existing vendored driver (czuryk's patched
version, byte-identical to the dashboard fork's — driver-patch-status is a
separate, already-tested axis; the point here is zero *application* code).
Runs as its own throwaway systemd unit (`epaper-soak-test.service`) so it
survives independently of any SSH session. The dashboard's own
`epaper-dashboard.service` was stopped first so nothing contends for the SPI
bus.

**Started:** 2026-07-05 13:23:58 CDT (`ActiveEnterTimestamp`).

**~65 min target:** 2026-07-05 ~14:29 CDT.

**Checkpoints:**

- **2026-07-05 14:30:02 CDT — service completed successfully.** Full journal
  reviewed: all 65 iterations logged, once/minute cadence (60-62s apart),
  zero errors, clean final `Clear()` + `sleep()`, systemd `Result=success`.
  Pi `uptime -s` unchanged (12:12:08) — zero reboots the entire time.
  `vcgencmd get_throttled=0x0`, temp 45.1°C at check time. By this evidence
  alone, the isolated zero-app-code test looked completely clean.
- **User watched the first few minutes live**: clock rendered correctly.
  Then left the house for several hours with no one watching.
- **On return (next day, 2026-07-06), panel photographed showing:** old
  dashboard content (System Load, weather, Claude AI usage widget, clock)
  bleeding back through — **not** blank, despite both
  `epaper-dashboard.service` and `epaper-soak-test.service` having been
  stopped/inactive since 14:30:02 the prior day. **Zero software has run
  since then** — no refresh, no `Clear()`, no draw of any kind, for a period
  of many hours.

**Verdict: the panel's image state changed while completely idle, with no
software running at all.** This cannot be a code, driver, or `Clear()`-power
issue — there was no operation for any of those to be responsible for. This
is the single clearest evidence in the whole investigation and reframes
everything: it points at the physical e-ink panel degrading/retaining images
on its own (a known failure mode in damaged or aging e-ink hardware —
"image persistence"/burn-in getting worse over time), not anything
fixable in software or by a different power supply. Every prior test
(all app-code versions, both driver variants, multiple power supplies,
zero-app-code isolation) failing in some form is consistent with a marginal
or defective panel underlying all of it. **Recommend shifting from further
code/power bisection to physical hardware investigation — panel
inspection/warranty/replacement.**

---

## Step 3 — true pure-upstream driver (stock, unpatched)

**Question:** re-run the isolation test properly with the actual unmodified
Waveshare driver (not the demo repo's already-patched copy used in Step 2),
per explicit request to go back to testing pure upstream first before
accepting the hardware-degradation conclusion. Given Step 2's real finding
was about **idle-state** degradation (not the active-refresh phase, which
was clean), this run explicitly checks both phases: during active refresh
*and* idle afterward — the idle check is what actually mattered last time.

**Setup:** swapped `/opt/epaper-demo/lib/waveshare_epd/epd10in85.py` for the
pristine stock upstream file (`vendor/waveshare/epd10in85.orig.py` in the
dashboard repo — confirmed via the `0x00` register signature, absent the
`0x10 FIX`/"Simultaneous Partial update" markers of czuryk's patch).
`epdconfig.py`/`__init__.py` unchanged (already confirmed byte-identical to
upstream). Same `disp_soak.py` script (65 iterations, ~60s cadence).

**Note:** the Pi rebooted on its own between Step 2 and this run (new
`uptime -s` 2026-07-06 00:29:45) — auto-started `epaper-dashboard.service`
on boot, which had to be stopped again to free the GPIO before this test
could start. Not something I did; possibly the user power-cycled it.

**Started:** 2026-07-06 00:33:00 CDT (`ActiveEnterTimestamp`), after one
failed attempt at 00:31:45 (`GPIO busy` — dashboard service was still
holding it from the reboot).

**~65 min target (active phase):** 2026-07-06 ~01:38 CDT.

**Checkpoints:**

- **2026-07-06 00:39:07 CDT — stopped early by request, after ~6 minutes.**
  User wanted to go back to running the real dashboard (having seen the demo
  clock and expecting the real app instead). 6 clean iterations logged,
  zero errors, no failure observed in that short window — inconclusive
  either way given how short it ran. Not resumed; superseded by Step 4 below.

**Verdict: inconclusive (stopped early, not a failure).**

---

## Step 4 — upstream tip (`87cda22`), real full-featured app

**Question:** per explicit request — real dashboard app (Claude widget,
weather, etc.), but czuryk's upstream tip instead of this fork's `develop`,
so zero of this fork's own customizations are present. Middle ground between
Step 1 (fork's `develop`, failed at ~30 min) and Steps 2/3 (bare driver-only
demo, active phase clean, idle phase failed after hours).

**Setup:** Ansible pin temporarily set to `87cda22` (still reachable in this
fork's own git history — the fork started from it). Predates `uv`; deploy
checkout succeeded, `uv sync` failed as expected (no `pyproject.toml`),
existing venv reused via manual service restart — same pattern as the
earlier diagnostic pins this session.

**Started:** 2026-07-06 00:43:31 CDT (`ActiveEnterTimestamp`). First
`Partial Refresh` logged 00:43:53, zero errors since.

**Checkpoints:** (appended as they happen — active phase check, then idle
check afterward per the Step 2/3 lesson)

- **2026-07-06 01:22:02 CDT (~38 min into the run) — active phase clean.**
  Quiet SSH check (no user interruption — matches the timescale of Step 1's
  original ~30 min failure). `systemctl is-active`: `active`. `MainPID`
  unchanged (`1585`) and `ActiveEnterTimestamp` unchanged (`00:43:31 CDT`) —
  confirms this is one continuous run, not a restart. 15 consecutive clean
  `Partial Refresh` log lines, one per ~60s, `01:07:55` through `01:21:55`, no
  gaps, zero errors/tracebacks. `vcgencmd get_throttled` `0x0`, core volts
  1.2563V, temp 49.4°C. **Not a pass verdict** — per the Step 2 lesson, a
  clean active-refresh phase alone proved insufficient last time (Step 2's
  active phase was 100% clean too, and the real signal only showed up after
  hours idle with zero software running). Still need: (a) your own visual
  check of the panel during/after this active phase, and (b) an idle-state
  check after several hours of the panel sitting untouched, post-active-phase,
  before this step can be called anything more than "no failure yet."

- **2026-07-06 02:02 CDT (~79 min into the run) — user visual check, clean.**
  User checked the physical panel directly and confirmed it's looking good.
  This satisfies the outstanding visual-confirmation need from the prior
  checkpoint for the active phase. SSH-based telemetry unavailable at this
  check (both attempts hung/timed out after 20-25s). **Root cause identified
  afterward:** the user was on a VPN at the time, which broke routing for
  fresh outbound connections to the dashboard host — not the 1Password
  signing hang seen earlier this session. A fresh non-multiplexed connection
  (`-o ControlMaster=no`) hung; the pre-existing SSH master control socket
  (already connected, no new route needed) worked instantly once retried
  without that flag. Not a recurrence of the earlier signing issue.

- **2026-07-06 02:05:42 CDT (~82 min into the run) — active phase clean.**
  SSH retry succeeded (see root-cause note above). `systemctl is-active`:
  `active`. `MainPID` unchanged (`1585`), `ActiveEnterTimestamp` unchanged
  (`00:43:31 CDT`) — still one continuous run. 25 consecutive clean
  `Partial Refresh` log lines, one per ~60s, `01:40:56` through `02:04:58`,
  no gaps, zero errors/tracebacks. `vcgencmd get_throttled` `0x0`, core volts
  1.2563V, temp 48.9°C.

**Verdict:** pending — active phase clean through ~82 min (user-confirmed
visually at ~79 min, telemetry-confirmed at ~82 min), well past Step 1's
~30 min failure point. Idle-state behavior still not yet observed for this
step — that check remains the key outstanding gate before calling Step 4 a
pass.

---

## Housekeeping note

Persistent journald was attempted this session (masking a Raspberry Pi OS
vendor drop-in that forces `Storage=volatile`) and **reverted** — config was
verified correct but the host never actually achieved persistence for reasons
not identified in a reasonable debugging window. See `AGENTS.md` history /
session notes if picking this up again later. Mitigating for this soak via
the checkpoint snapshots above instead of relying on logs surviving a reboot.
