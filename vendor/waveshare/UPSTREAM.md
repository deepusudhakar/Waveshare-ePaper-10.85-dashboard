# Vendored Waveshare e-paper driver — provenance

The e-paper driver under [`lib/waveshare_epd/`](../../lib/waveshare_epd/) is
third-party code. This file records exactly where it came from and what was
changed, so the whole chain is auditable:

**pristine Waveshare (pinned commit, hashed) → czuryk's patch → vendored driver**

## Upstream source

- **Repo:** `waveshareteam/e-Paper` — <https://github.com/waveshareteam/e-Paper>
- **Commit:** `86aa9932f471a50157cf02fafadc2c1b4a965449`
- **Path:** `E-paper_Separate_Program/10.85inch_e-Paper/RaspberryPi/python/lib/waveshare_epd/`
- **License:** MIT-style permission notice retained in each source file's header.
- **Fetched:** 2026-07-04

Raw-file URL pattern used to obtain the exact bytes and hashes below:

```text
https://raw.githubusercontent.com/waveshareteam/e-Paper/86aa9932f471a50157cf02fafadc2c1b4a965449/E-paper_Separate_Program/10.85inch_e-Paper/RaspberryPi/python/lib/waveshare_epd/<file>
```

## Per-file status

| File                    | Status                                                                          |
| ----------------------- | ------------------------------------------------------------------------------- |
| `epd10in85.py`          | **Modified by czuryk** — see `epd10in85.czuryk.patch`. Also shipped with CRLF.   |
| `epdconfig.py`          | Content-identical to upstream; differs **only** by line endings (CRLF vs LF).    |
| `__init__.py`           | Identical to upstream (empty file).                                              |
| `DEV_Config_32.so`      | Identical to upstream. Waveshare binary, **unused** on Raspberry Pi.             |
| `DEV_Config_64.so`      | Identical to upstream. Waveshare binary, **unused** on Raspberry Pi.             |
| `sysfs_gpio.so`         | Identical to upstream. Waveshare binary, **unused** on Raspberry Pi.             |
| `sysfs_software_spi.so` | Identical to upstream. Loaded only by the `JetsonNano` path; unused on this Pi.  |

On a Raspberry Pi, `epdconfig.py` selects the `RaspberryPi` implementation, which
drives the panel via `spidev`/`gpiozero`. The four `.so` binaries are only
referenced by the `JetsonNano` path and never load on this hardware; they are
kept in place (unmodified Waveshare originals, hashed below) rather than removed.

## What czuryk changed (`epd10in85.py`)

The stock Waveshare `display_Partial` mishandles this panel's two controllers
(M = left half, S = right half). czuryk rewrote it (see the patch), fixing:

1. **Old-data register**: primes the first partial update with `0x10` (old data)
   instead of `0x00`, which the stock code used — the documented cause of the
   right (S) controller garbling.
2. **Simultaneous refresh**: both controllers are refreshed together rather than
   sequentially.

`init_Part` also gains `self.partFlag1 = 1` (initialise the second controller's
flag). The vendored `epd10in85.py` is byte-identical (content) to czuryk's
reference at <https://github.com/czuryk/Waveshare-ePaper-10.85-demo>.

## Hashes (SHA-256)

**Upstream**, at the pinned commit (LF line endings):

```text
25d63cdc3100dac5aa26d8643e591de25914b62ccdfba78918049fe35b6e960c  epd10in85.py
16794f58cc0ee66930aff94298d511bc0aa65694e141cfd481db98188e25c916  epdconfig.py
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855  __init__.py
4ac74760865cfca1b2e9a8e58529cfa7f13194bf650e0d447466031d8562c9f6  DEV_Config_32.so
b3d06cdd1e5fc02a4c2aa3a3de8b3d79c720e7bc2956aeca2f9b634bdbbefe6b  DEV_Config_64.so
e119d7be670abba2345cb21ec0c5b12276a0ad55997576a13c9082a5b2cf7600  sysfs_gpio.so
0a5360cc2269d39c6b24443f7e4982fccabc484e8c3780a4410e6edcf17533d6  sysfs_software_spi.so
```

**Vendored**, as shipped in `lib/waveshare_epd/` (Python files carry CRLF):

```text
8d0097966caa658908adfbb4d6048076a1e1e7d28bf01fd0d58c1c2308ae35f3  epd10in85.py
f135c7b15d338a790c218cfb3fc44037151cc05e72bd66c45c46ddaa52cbb788  epdconfig.py
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855  __init__.py
4ac74760865cfca1b2e9a8e58529cfa7f13194bf650e0d447466031d8562c9f6  DEV_Config_32.so
b3d06cdd1e5fc02a4c2aa3a3de8b3d79c720e7bc2956aeca2f9b634bdbbefe6b  DEV_Config_64.so
e119d7be670abba2345cb21ec0c5b12276a0ad55997576a13c9082a5b2cf7600  sysfs_gpio.so
0a5360cc2269d39c6b24443f7e4982fccabc484e8c3780a4410e6edcf17533d6  sysfs_software_spi.so
```

The `.so` and `__init__.py` hashes match upstream exactly. `epd10in85.py` and
`epdconfig.py` differ from upstream only as described above (czuryk's patch, and
CRLF line endings respectively).

## Reproducing the delta

`epd10in85.orig.py` in this directory is the pristine upstream file (byte-identical
to the upstream hash above). Applying the patch to it reproduces the vendored
driver's content (line endings normalised):

```bash
cp vendor/waveshare/epd10in85.orig.py /tmp/check.py
patch /tmp/check.py < vendor/waveshare/epd10in85.czuryk.patch
diff <(tr -d '\r' < lib/waveshare_epd/epd10in85.py) /tmp/check.py   # no output = match
```

If the driver is ever changed, regenerate `epd10in85.czuryk.patch` so this record
stays honest.
