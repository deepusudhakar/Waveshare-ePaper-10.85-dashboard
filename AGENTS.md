# Agent guidance

Guidance for AI agents — and humans — working on this dashboard. Read the
hardware section **before** touching the render path in `main.py`. These are
constraints that are invisible in the code and in `preview.py`, and that have
already cost multiple days of debugging when violated.

## Display hardware: dual-controller layout (read before editing `render_screen`)

The Waveshare 10.85" panel is driven by **two independent controllers**, each
owning one horizontal half of the 1360×480 framebuffer:

| Controller | X range      | Columns          |
| ---------- | ------------ | ---------------- |
| M (master) | `0`–`679`    | left, middle     |
| S (slave)  | `680`–`1359` | right (column 3) |

The patched `epd10in85` driver's `display_Partial()` splits every frame at
`x=680` into `left_buf` (M) and `right_buf` (S) — 85 bytes/row each (85 × 8 =
680 px) — and clocks them to the two controllers separately.

### The rule: nothing may be drawn at or past `x=1360`

Any pixel drawn past the S controller's right edge (`x=1359`) overflows into the
controller's partial-refresh LUT registers and **corrupts the differential
waveform**. The corruption is permanent for that controller: the right half of
the panel garbles and only a power cycle recovers it.

Two properties make this brutal to diagnose:

- It does **not** appear in a `preview.py` PNG — the Pillow image is perfectly
  fine. It only manifests on real hardware.
- It only manifests on *partial* refresh, so a full-refresh cycle can transiently
  mask it.

**Column 3 starts at `col3_x = 936`** (`col_w = epd.width // 3 = 453`;
`col3_x = col_w * 2 + 30`). The visual right margin used by the divider lines is
`epd.width - 20 = x=1340`; the hard S-controller edge is `x=1360`. So the usable
width is `1340 − 936 = 404 px` (424 px to the hard edge). Every widget there —
text *and* bars — must fit inside that budget:

- **Guard variable-width text.** Any label built from live data (percentages,
  reset times, track names) can grow with the data and overflow. Measure it with
  `draw.textlength(...)` and drop/clip the overflowing part before drawing — see
  `fit_line()` in `render_screen()`, which keeps col-3 text within
  `epd.width - 20`. Prefer integer values (`{int(pct)}%`, not `{pct}%`) so a
  stray decimal can't push it over.
- Full-width bars are fine: the Claude bars use `bx = col3_x, bw = 400`
  (→ x=1336, inside the margin). Bar width was never the hazard — only unbounded
  text was.

> **History:** the Claude usage widget corrupted the right half of the panel for
> ~3 days. Root cause was a *data-dependent* text overflow: the label fit for
> normal values but ran past `x=1360` at worst-case data (`100.0%` + a long reset
> string like `Resetting...`), which is why it ran clean for ~50 min then
> garbled. The two controllers are physically separate silicon; treat `x=1360`
> as a hard wall, not a soft clip. Fix was integer `%` + the `fit_line()` width
> guard — not narrower bars.

### Debugging display corruption

1. Render with `preview.py` first. If the PNG looks right but the panel is
   garbled, it's a hardware/bounds problem, not a render bug — suspect an
   overflow past `x=1360` (or the fork hazard below).
2. Bisect by content: blank frame → short text → long text. The change that
   first corrupts the panel is your overflow.
3. Set `DASHBOARD_DEBUG_RENDER=1` to dump the exact rendered frame to
   `/tmp/dash_render.png` on the Pi for byte-level comparison.

## Power supply: a second, more severe corruption mode

The `x=1360` overflow above is a *rendering* bug — it's column-3-specific and
data-dependent. There is a second, unrelated failure mode that is **not** a
software bug at all: near-total loss of legibility across the **whole panel**
(both controllers, not just column 3) — thin text and icons wash out while
thick strokes (divider lines) barely survive.

**Trigger:** specifically `epd.Clear()` (the full-panel refresh), never plain
partial refresh. `Clear()` drives every pixel on both controllers through a
complete multi-pass waveform simultaneously — a much bigger current draw than
a partial update. Partial refresh alone can run for hours without issue; the
symptom only appears around a `Clear()` call.

**Root cause: insufficient power supply**, confirmed by elimination — the exact
same corruption reproduced identically on: this fork's code at multiple points
in history, pure unmodified upstream code (`waveshareteam/e-Paper`) with zero
fork modifications, both the patched and the stock/buggy driver, and with the
Claude widget fully disabled. Every software variant that can be constructed
failed the same way, which ruled out code entirely. Swapping to the **official
Raspberry Pi power supply (5V/3.5A)** resolved it outright — multiple
back-to-back `Clear()` cycles complete cleanly with no ghosting, on hardware
that reliably ghosted on every other supply tested (including a purpose-built
12W/2.4A USB charger, close to spec on paper).

**Diagnostic pitfall:** `vcgencmd get_throttled` reading `0x0` does **not**
rule this out. It only monitors the Pi's own 5V/3.3V input rail; the Waveshare
HAT has its own onboard boost converter that generates the higher voltage
that actually drives the panel, and that circuit is invisible to the Pi's
undervoltage detection entirely.

**Practical takeaway:** use the official Raspberry Pi power supply for this
Pi + HAT combination. A supply rated close to spec on paper is not a reliable
substitute — regulation quality and transient response under a sudden current
spike matter more than the rated amperage number.

`DASHBOARD_DOUBLE_CLEAR_ON_START=1` (opt-in, off by default — see `main()`)
forces an extra `Clear()` cycle at startup for a guaranteed-clean start. It is
ordinary e-ink ghosting hygiene, **not** a fix for this power issue — it won't
help if the supply is genuinely inadequate, and left on by default it would
burn through the panel's full-refresh cycle life on every `Restart=on-failure`
crash loop for no benefit.

## Subprocess / fork hazard

Do **not** spawn subprocesses (`subprocess`, `os.fork`, external scripts) from
the running dashboard. It drives the panel over SPI/GPIO via `lgpio`; a fork
inherits the C library's SPI/GPIO file descriptors and can corrupt the
controller state when the child races with `display_Partial()` — same
unrecoverable garble as an overflow. Fetch data **inline** instead. See the
Claude usage fetch and the TCP-connect ping in `update_data_thread()`, both of
which were deliberately converted away from subprocesses for this reason.

## Refresh cadence

- The main loop renders once per 60-second interval. Refreshing partial frames
  faster causes ghosting and can permanently damage the panel — see the README's
  *Hardware Refresh Limits* note.
- A full refresh runs every 600 render cycles to clear accumulated ghosting.

## Vendored driver provenance

The e-paper driver in `lib/waveshare_epd/` is third-party Waveshare code (with a
fix by czuryk). Its provenance — pinned upstream commit, SHA-256 of every file,
and the exact czuryk delta as a reviewable patch — is recorded in
[`vendor/waveshare/UPSTREAM.md`](vendor/waveshare/UPSTREAM.md). The runtime files
under `lib/waveshare_epd/` are what actually load; `vendor/waveshare/` is
audit-only. If you ever change the driver, refresh
`vendor/waveshare/epd10in85.czuryk.patch` so the recorded delta stays honest.

## Deployment

This app is deployed to the Pi as a native systemd service by the
`epaper_dashboard` Ansible role in the `chillpad.io` infrastructure repo, which
pins a specific commit SHA of this fork. Bump that pin when landing changes here.
