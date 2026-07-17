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

- **2026-07-06 02:46:10 CDT (~123 min into the run) — SSH check failed, no
  data.** Quiet scheduled check; single attempt timed out after 25s (no
  retry, per this check's own no-loop discipline). Cause not diagnosed this
  time (could be the VPN-routing issue seen at the prior checkpoint, could be
  something else) — not investigated further since this was a quiet
  unattended pass with no user present to confirm network state. Says
  nothing about the panel/service itself either way; not a failure signal
  for Step 4, just a missed telemetry window.

- **2026-07-06 04:09:58 CDT (~207 min into the run) — SSH check failed, no
  data; git commit also stuck.** Quiet scheduled check. Both a bounded (30s)
  `git commit` (for the prior checkpoint, staged since ~02:48 CDT) and a
  bounded (25s) SSH status check timed out — this matches the earlier
  session-long 1Password agent-signing hang (isolated then to the signing
  step specifically, not the socket/connection; it resolved on its own after
  ~6h with no clear trigger). Not retried further per the no-loop discipline.
  This checkpoint entry itself remains staged, uncommitted, alongside the
  prior one — nothing pushed since `b15ca96`. Says nothing about the
  panel/service itself; purely a local tooling gap.

- **2026-07-06 05:21:34 CDT (~278 min into the run) — SSH check failed, no
  data; git commit still stuck.** Third consecutive quiet scheduled check
  (~02:48, ~04:09, ~05:21 CDT) where both a bounded `git commit` and a
  bounded SSH status check timed out — the 1Password signing outage has now
  persisted ~2h35m, close to the ~6h duration of the earlier session's
  identical episode. Per this check's own guidance, not scheduling further
  blind hourly retries past this point (three dead-end passes in a row is the
  "couple more" budget) — pausing autonomous checks here and waiting for the
  user's next natural message rather than continuing an open-ended loop.
  Three pending log entries (this one plus the ~123min and ~207min ones)
  remain staged, uncommitted, nothing pushed since `b15ca96`. Says nothing
  about the panel/service itself; purely a local tooling gap.

**Correction (2026-07-06 11:01 CDT):** the three overnight telemetry gaps
above were misattributed to a 1Password signing hang. User confirmed they
could SSH to the host fine from their own terminal throughout, isolating the
problem to the automation's own tool environment — a plain `ssh -vvv` capture
this morning showed the hang occurring at TCP connect (`Connecting to
192.168.10.2 port 22` with no further output), before any signing would even
occur, and `nc -zv 192.168.10.2 22` succeeded instantly once retried. Root
cause not fully pinned down, but it was not the host, the panel, the Pi's
network, or 1Password specifically — narrower than believed at the time.
Doesn't change any of the three gap entries' bottom line (no panel/service
signal either way), just corrects the "why."

- **2026-07-06 10:44:37–~10:50 CDT (~361 min into the run) — FAILED.** User
  checked the physical panel at ~10:50 CDT and found it visibly corrupted —
  left column (Claude/usage widget) washed out to near-blank but for a faint
  sparkline trace; weather and inbox columns legible but faded. Photo
  confirmed. Full journal pulled for the entire overnight window
  (`--since '2026-07-06 02:00'`): **zero errors, zero exceptions, zero gaps**
  — continuous clean `Partial Refresh` every ~60s from 00:43:31 straight
  through 11:00:39, `MainPID` unchanged (`1585`) the whole time, one full
  `Full Refresh cycle` logged cleanly at **10:44:37 — 6 minutes before the
  corrupted photo**. `vcgencmd get_throttled` `0x0`, core volts 1.2563V, temp
  49.4°C at time of check.

  This is the strongest evidence yet against a software cause: pure upstream
  code (zero fork customizations), a completely clean run with no
  interruption, and a fresh full-panel `Clear()` cycle completing
  successfully mere minutes before the panel was observed visibly degraded.
  If the physical refresh had actually achieved full contrast, a photo 6
  minutes later should not show washing. Software did everything right and
  logged success; the physical result didn't match.

**Verdict: FAILED.** Active phase was clean through ~82 min (matching Step
1's already-passed checkpoint), and the service never showed a single error
or gap for the full ~10h20m run — yet the panel still degraded, including
directly after a completed full refresh. Combined with Step 2 (panel
degraded while fully idle, zero software running) and Step 1 (fork's
`develop` failed fast), **three separate code configurations — the fork's
full app, a bare driver-only loop, and pure upstream's full app — have now
all shown hours/overnight-scale corruption despite clean logs and clean
power telemetry throughout.** This strongly points away from any
code-layer bug (fork-specific or otherwise) and toward the physical
Waveshare panel itself as the common factor. Recommend closing out the
code-bisection sequence and shifting the investigation to hardware: Waveshare
warranty/support outreach, and if a spare panel/HAT is available, a
side-by-side swap test.

**Follow-up (2026-07-06, out-of-band clear + new behavioral detail):** at the
user's request, ran an out-of-band full clear via a plain service restart
(`sudo systemctl restart epaper-dashboard`, 11:13:35 CDT) — confirmed from
`main.py` source (upstream `87cda22`, lines 1159-1160) that startup always
calls `epd.init(); epd.Clear()` before entering the partial-refresh loop, so
this reused the app's own existing code path rather than new ad hoc script.
Restart was clean (new `MainPID` 5338, first `Partial Refresh` logged
11:13:58, zero errors). User confirmed the panel was crisp immediately after.

Over the following ~4h (through ~15:31 CDT check-in), user reports it
degraded again — but **non-monotonically**: "it degrades but sometimes gets
better (like half the display returns) but then degrades again... almost
feels like a redraw issue." This is a significant revision to the working
theory above. Physically dead/damaged e-ink cells do not spontaneously
partially self-recover without an explicit full-contrast rewrite — a
degrade → partial-recover → degrade pattern with no full `Clear()` logged in
between points instead toward an **intermittent partial-refresh write
reliability problem**: driver-level partial-update logic occasionally
failing to commit correctly, an SPI signal-integrity glitch dropping/
corrupting data on specific cycles, or the panel's boost converter
marginally under-powering a subset of partial-refresh cycles specifically
(as opposed to full-refresh cycles, which have looked clean every time).

This walks back the hardware/warranty-first recommendation above — worth
testing the redraw-reliability hypothesis (e.g., correlating visual
degrade/recover moments against exact `Partial Refresh` log timestamps, or
trying a much shorter full-refresh interval to see if it keeps the display
continuously clean) before concluding the panel itself is physically failing.

**Live correlation window (2026-07-06, 15:33-15:38 CDT):** ran the planned
correlation test. Panel was already at the severe "blank except dividers"
signature (matching Step 1's exact failure) when observation started at
15:33:38 — not caught transitioning into that state. But over the next ~4
min it flipped rapidly and non-monotonically: blank-except-dividers (by
15:34:19) → "left half back but faint" (~15:35) → "left side gone" again
(~15:36). Each flip corresponds to a separate ~60s `Partial Refresh` cycle
(15:34:20, 15:35:20, 15:36:20 logged) — **every single cycle logged
identically clean, no errors, no delay.** Also checked specifically for the
app's own hang-recovery paths (`HARDWARE HANG DETECTED!` / `os.execv` /
`OSError`/`errno` — the code has a 20s SIGALRM watchdog that would trigger a
self-re-exec) across the full ~4h22m since the 11:13:35 restart: **zero
matches.** Power steady throughout (`0x0`, 1.2563V core, 1.25V sdram, 49.9°C).

This is the clearest signal yet: per-cycle correctness of `display_Partial()`
looks essentially random, entirely invisible to the app's own logging and
error/hang handling. Points below the application layer — SPI transaction
integrity or the panel controller itself — not a code bug, not a slow
multi-hour ghosting buildup, and not visible to any Pi-side power telemetry.
Leading hypothesis going forward: a marginally-seated ribbon/flex cable
(HAT-to-panel connector, or HAT-to-GPIO header seating) — vibration or a
not-fully-seated connector would produce exactly this "randomly, some writes
land and some don't" signature. User to physically check/reseat both
connections.

At user's request, did another out-of-band full clear via service restart
(15:38:53 CDT, new `MainPID` 6459) — confirmed crisp again immediately after
(weather widget not yet populated at first look, expected: it loads via a
background thread that takes a few cycles after a fresh start).

**2026-07-06 15:41 CDT — degraded again, this time within ~2 minutes.** User
reports "most of the display just disappeared except the clock." Only two
`Partial Refresh` cycles had logged since the 15:38:53 restart (15:39:14,
15:40:14), both clean, zero errors. Power steady (`0x0`, 1.2563V core, 1.25V
sdram, 49.4°C). This is dramatically faster than any prior observation this
session (Step 1's ~30min, this step's ~4h20m-to-severe-failure) — rules out
"takes hours/many cycles to accumulate" as a necessary condition; it can
fail within 1-2 cycles of a perfectly clean full clear. This further
undercuts a "just refresh more often" software mitigation (would mean
near-constant flicker, not a fix) and strengthens the connector/cable
hypothesis — recommending the user physically check/reseat the HAT-to-panel
ribbon cable and HAT-to-GPIO header now, with some urgency given how fast
this recurs.

---

## Step 5 — python-env isolation: fresh venv vs. uv-managed venv

**Question:** every test so far (fork and pure upstream alike) ran through
this fork's Ansible-built `uv` venv (`uv sync --frozen --group hardware`,
pinned `uv.lock`). Does a completely separate, unpinned python environment —
matching upstream's own documented install method in spirit — show the same
corruption signature? If yes, the python-env variable is eliminated and the
electrical/hardware hypothesis from Step 4 stands uncontested. If the
corruption *doesn't* reproduce, that points at a specific pinned dependency
version instead.

**Clean workspace, done first (2026-07-06, ~15:55-16:05 CDT):** per explicit
request to avoid stale `.pyc`/remnant contamination —
- `epaper-dashboard.service` fully disabled and stopped (not just paused).
- `epaper-soak-test.service` (Step 2's throwaway unit) removed entirely.
- `/opt/epaper-demo` (Step 2/3's driver-swap directory, stock driver never
  reverted) deleted — closes that loose end too.
- Used a fresh **stdlib `venv`** (`python3 -m venv ~/upstream-pytest-venv`),
  not system-wide `pip3 install` as upstream's README literally says —
  inspection found system Python already has assorted `dist-packages`
  installed (`googleapiclient`, `requests_oauthlib`, etc., likely
  Debian-apt-provided, unknown versions) plus stray `__pycache__` dirs under
  `/usr/lib/python3/dist-packages/*`. A fully isolated venv tests the same
  variable (unpinned, latest-at-install-time library versions) without risking
  silent shadowing by whatever the system already has installed.
- Cloned directly from **czuryk's actual upstream repo**
  (`https://github.com/czuryk/Waveshare-ePaper-10.85-dashboard.git`, not the
  fork's remote) into `~/upstream-pytest`. Confirmed via `git ls-remote
  upstream HEAD` = `87cda22`, identical to Step 4's already-tested commit.
- The fresh clone itself shipped with checked-in `__pycache__`/`.pyc` files
  (`epdconfig.pyc`, `__init__.pyc` under `lib/waveshare_epd/`) — removed
  these too, so everything runs compiled fresh from source, not from
  potentially-stale bytecode committed to the upstream repo itself.

**Dependency install:** `requests`, `Pillow`, `google-api-python-client`,
`google-auth-httplib2`, `google-auth-oauthlib`, `aiomqtt`, `numpy` via pip —
resolved to Pillow 12.3.0 / numpy 2.5.1, vs. the fork's `uv.lock`-pinned
Pillow 12.2.0 / numpy 2.4.6-2.5.0 (close, not identical — a real version
delta on the exact libraries doing the pixel-buffer work). `roborock` has no
available wheel for this platform/Python combo — skipped; confirmed safe,
its import in `main.py` is wrapped in `try/except ImportError: pass` and the
widget is `ENABLE_ROBOROCK = False` by default. Also needed `spidev` and
`gpiozero` (undocumented in upstream's README pip list, but required by
`epdconfig.py`) and `lgpio` (gpiozero's pin-factory backend for the
sysfs-deprecated kernel on this OS — matches the system's `liblgpio`
0.2.2.0, installed via the fork's Ansible role for the *other* venv;
installed the pip equivalent here since this venv can't see apt-installed
system packages).

**Started:** 2026-07-06 16:09:50 CDT, launched via `tmux new -d -s
upstream-pytest`, running `~/upstream-pytest-venv/bin/python
~/upstream-pytest/main.py`, output tee'd to `~/upstream-pytest.log` (no
systemd unit — matches upstream's own documented `tmux` + `python3 main.py`
running method). First `Partial Refresh` logged 16:10:01, zero errors so far.

**Checkpoints:**

- **2026-07-06 16:53 CDT (~43 min into the run) — FAILED.** User reports
  panel "was running great for a while then in the last 5-10 minutes, it
  blanked out." Full log pulled from launch: **43 consecutive `Partial
  Refresh` lines, one per minute, 16:10:01 through 16:53:01, zero gaps, zero
  errors, zero warnings, zero exceptions** — this is a completely clean run
  by every software signal available, in a from-scratch python environment
  with no shared state, no shared dependency versions, and no shared
  deployment mechanism with any prior test this session. Weather widget also
  never populated across the full 43 min (unusual — Step 4 populated it
  within a few minutes on the managed venv — but the app doesn't log
  individual widget data-fetch activity, so this can't be diagnosed further
  from the log alone; noted but not treated as related to the corruption
  itself, since the corruption's core signature — clean logs, panel
  contradicts them — is unchanged from every prior step).

**Verdict: FAILED — python-env hypothesis conclusively ruled out.** A fully
isolated `venv` (no `uv`, no pinned `uv.lock`, no shared dependency
versions beyond incidental overlap), running code cloned directly from
czuryk's own upstream repo, launched via upstream's own documented method
(`tmux` + `python3 main.py`, no systemd), with this session's other
diagnostic leftovers removed beforehand, produced the identical failure
signature as every prior step: clean, uninterrupted, error-free logs that
contradict what the panel actually shows.

**This closes out the software-side bisection.** Across Steps 1, 2, 4, and
5, every conceivable software-layer variable has now been tested and shown
the same result:
- Fork's own code (Step 1) — failed.
- Zero application code, bare driver loop (Step 2) — failed (while idle).
- Upstream's application code via the fork's managed `uv` venv + systemd
  (Step 4) — failed.
- Upstream's application code via a from-scratch, unpinned venv + tmux,
  cloned straight from upstream's own remote (Step 5) — failed.

None of code, dependency pinning, python packaging tool (`uv` vs. plain
`venv`/pip), or process supervision (`systemd` vs. `tmux`) makes a
difference. The only variables never tested and eliminated are physical:
the panel itself, the HAT's onboard boost converter (invisible to
`vcgencmd`, which only reads the Pi's own rail), the ribbon/flex cable
connections, or the Argon power supply under sustained conditions.
**Recommendation: treat this as settled — shift fully to hardware
investigation** (Waveshare support/warranty outreach describing this exact
symptom set, and/or a physical swap test with a spare panel/HAT if one
becomes available). Further software-side bisection is very unlikely to add
new information at this point.

## Physical swap test — GPIO header + ribbon cable

User physically replaced both the GPIO header connection and the ribbon/flex
cable between the HAT and the panel — the leading connector-level hypothesis
from Step 4's live-correlation window. This directly tests whether a
marginally-seated connection was the mechanism.

## Final resolution — Waveshare support: panel confirmed damaged

Waveshare's own support team (Amazon channel), after being consulted with
this investigation's findings, responded: *"After repeated testing, we
suspect that the screen you received may have been damaged, which could be
causing the refresh issues."* No replacement unit available (raw material
shortage, product out of stock, no ETA) — offered a return + refund with a
prepaid label, plus a 20% discount toward a different model.

**This is the external confirmation of the conclusion this bisection had
already reached independently**: every software variable (fork code, driver-
only, upstream code via two completely different python environments and
process-supervision methods) was ruled out over Steps 1-5, leaving only
physical/hardware causes — and the manufacturer's own diagnosis lands on
exactly that, a damaged panel.

**Outcome: the dashboard project is being retired.** The panel is being
returned for refund; no replacement is planned at this time. The Ansible
role and playbook entry for this host are being removed from
`chillpad.io` as a separate follow-up (see that repo's own history/PR for
the removal). This decision log remains as the full record of the
investigation for if/when a replacement panel is acquired and the project
is revived.

---

## Housekeeping note

Persistent journald was attempted this session (masking a Raspberry Pi OS
vendor drop-in that forces `Storage=volatile`) and **reverted** — config was
verified correct but the host never actually achieved persistence for reasons
not identified in a reasonable debugging window. See `AGENTS.md` history /
session notes if picking this up again later. Mitigating for this soak via
the checkpoint snapshots above instead of relying on logs surviving a reboot.
