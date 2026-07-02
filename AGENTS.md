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
`col3_x = col_w * 2 + 30`), so the maximum drawable width in the right column is
`1360 − 936 = 424 px`. Every widget there — text *and* bars — must fit inside
that budget:

- Keep labels short. `"5H: 45%"` fits. `"5-Hour Limit: 45% (Resets in 2h)"`
  (~33 chars ≈ 400 px starting at 936 → reaches ~1336, right at the wall) does
  not — and it corrupts the S controller on the next partial refresh.
- Keep progress bars to `bw ≤ 200` at `bx = col3_x + 110`. This matches the
  `draw_time_progress()` geometry, which is known-good.

> **History:** the Claude usage widget corrupted the right half of the panel for
> ~3 days. Root cause was a one-line text overflow — the limit strings ran past
> `x=1360`. The two controllers are physically separate silicon; treat `x=1360`
> as a hard wall, not a soft clip. Fix was to shorten the labels (`5H:`/`7D:`)
> and narrow the bars to `bw=200`.

### Debugging display corruption

1. Render with `preview.py` first. If the PNG looks right but the panel is
   garbled, it's a hardware/bounds problem, not a render bug — suspect an
   overflow past `x=1360` (or the fork hazard below).
2. Bisect by content: blank frame → short text → long text. The change that
   first corrupts the panel is your overflow.
3. Set `DASHBOARD_DEBUG_RENDER=1` to dump the exact rendered frame to
   `/tmp/dash_render.png` on the Pi for byte-level comparison.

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

## Deployment

This app is deployed to the Pi as a native systemd service by the
`epaper_dashboard` Ansible role in the `chillpad.io` infrastructure repo, which
pins a specific commit SHA of this fork. Bump that pin when landing changes here.
