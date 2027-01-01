A stock KX3 tunes 0.31–32 MHz and 44–54 MHz. It snaps past the 32–44 MHz gap and
blocks TX outside the ham-band limits. These firmware patches open the gap and
the TX gate.

Note that 8 m (including 32–44 MHz) 
and LF is not supported KX3 bands. 
See **Hardware limits** before you proceed.

The files are checked byte by byte and by disassembly (MCU 3.02, `fmcu0302.hex`),
but **not flashed and not tested on a KX3**.

The 11m `BND_END` patch was tested on a KX2
with good results, so it *should* be safe on
the KX3 as well since it works the same way.
The same goes for the "MARS" mod, as it 
removes only the `BND_END` flag.
Opening up the 8m patch is more experimental,
the same goes for the sub 160m (472 KHz) patch. I would
steer away from it, but still included for
those who wish to try 

This is an unofficial user patch. Elecraft does not support it.

## The change (MCU 3.02 only)

Open the official `fmcu0302.hex` in a text editor. Each line below is one row.
Replace the stock row with the patched row. The last two hex digits are a
checksum, so they change too.

### 8 m (32–44 MHz) — 3 rows

**Row 1 — VFO A gap snap** — line 1527, `0x005F53`, `E2` → `D0`

```
stock   :105F5000C45D0EE2260EC45D02E2200E01D02C0EBE
patched :105F5000C45D0ED0260EC45D02E2200E01D02C0ED0
```

**Row 2 — VFO B gap snap** — line 1534, `0x005FC1`, `E2` → `D0`

```
stock   :105FC0000EE2260EC95D02E2200E01D02C0EC96F32
patched :105FC0000ED0260EC95D02E2200E01D02C0EC96F44
```

**Row 3 — TX gate for 32-44 MHz** — line 3198, `0x00C7C0`, `0A` → `09`

```
stock   :10C7C0000A0802E2F36A1BD0630EE66E020EE66E02
patched :10C7C000090802E2F36A1BD0630EE66E020EE66E03
```

Rows 1 and 2 change `bc` to `bra`. The VFO then stops snapping 32–44 MHz to 32
or 44 MHz. Row 3 changes the band-limit compare from 10 to 9. Band 10 (38–56
MHz, the 6 m filter path) then skips the band-limit check and is allowed.

### 11 m (25.000–27.999 MHz) — 1 row

**Row 4 — 11 m** — line 3193, `0x00C77D`, `E1` → `D0`

```
stock   :10C7700006E21C0EDF5C03E29651010B23E1E5BDEE
patched :10C7700006E21C0EDF5C03E29651010B23D0E5BDFF
```

This changes `bnz` to `bra` so 25–27 MHz always reaches the allow path and not `BND_END`.

### All-band open TX — add 3 more rows

**Row 5 — 1.x MHz reject branch,FOR LF NOT RECOMMENDED** — line 3191, `0x00C75E` / `0x00C75F`

```
stock   :10C75000DF5C50E3DF50380835E24CD0DF504AE070
patched :10C75000DF5C50E3DF50380835E24CD0DF5000009A
```

**Row 6 — 1.x MHz fractional reject,FOR LF NOT RECOMMENDED** — line 3192, `0x00C76A` / `0x00C76B`

```
stock   :10C76000DF0404E1460E2BECCAF044E3DF50180866
patched :10C76000DF0404E1460E2BECCAF00000DF5018088D
```

Rows 5 and 6 make two reject branches `nop` (`00 00`).

**Row 7 — all band limits "MARS"** — line 3197, `0x00C7B7`, `E1` → `D0`

```
stock   :10C7B00021E32B50100B06E12E50800B03E02B5190
patched :10C7B00021E32B50100B06D02E50800B03E02B51A1
```

This changes a `bnz` to `bra`. Every frequency that reaches `0x00C7B2` `bnd_end` is then
allowed. 

Everything else in the file stays the same. Settings, memories, calibration and
filters are not touched.



## Which rows open what

- Rows 1 and 2 remove the 32–44 MHz tuning gap for VFO A and VFO B.
- Row 3 opens the band 10 TX gate. Band 10 covers 38–56 MHz (40–44 MHz is
  inside it).
- Row 4 opens 25.000–27.999 MHz.
- Rows 5–6  open the low-frequency rejects 0.31-1.699 MHz (Not recommended)
- Row 7 the general band-limit "MARS" check.
  

## Hardware limits (read before flashing)

These patches change firmware only. They do not add a 40–44 MHz filter or LF filter.

- **Filter path:** 40–44 MHz maps to band 10. TX goes through the 6 m BPF
  (before the PA) and the 6 m LPF (after the PA). Ideal 50 ohm calculation for
  BPF6: about −7.3 dB at 40 MHz, −6.1 dB at 41, −4.8 dB at 42, −3.6 dB at 43,
  −2.4 dB at 44. Expect less PA drive and less output than on a ham band.
  0.310–1.999 MHz is not documented. No information wether it relies on 160M BPF
  or 160M LPF. It's up to the experimenter to try.
- **Harmonics:** LPF6 is designed for 50–54 MHz. An ideal calculation gives
  only about 12 dB rejection of the 2nd harmonic at 80 MHz and about 20 dB at
  88 MHz. Use an external 40–44 MHz low-pass filter, and ideally a 40–44 MHz
  band-pass filter, at the antenna jack. Do not rely on the KX3 6 m LPF alone.
  0.310–1.999 MHz is not documented. Use at your own risk, and use a suitable LPF.
- **ATU and metering:**
-  Use `ATU MD = BYP` and an external wattmeter/SWR meter first. The internal power and SWR readings may be wrong.
-  The internal ATU (KXAT3) is undocumented on
-  how it handles impedance matches on opened frequencies.
  It can be assumed that the ATU cannot handle LF frequencies.
- This can open TX outside every supported band and filter
  range. It is an experimental, not a safe general-purpose mod, although
  Elecraft offers a MARS mod covering these frequencies. Please report back if tried.


## Steps

1. Save your settings with KX3 Utility. Back up the original `.hex`.
2. Download MCU 3.02 from Elecraft:
   `ftp.elecraft.com/KX3/firmware/fmcu0302.hex`
3. Put the modified .hex in the KX3 Utility firmware folder, renamed to
   `fmcu0302.hex`.
4. Run a normal firmware update. Power-cycle the radio.

## Go back

Flash the original `fmcu0302.hex` again. The patches are removed.

## Good to know

- The stock lines above match the official Elecraft file byte for byte.
  The patched lines have valid checksums.
- These rows open ranges, not only amateur bands. Transmit only where your
  licence allows it. In Italy the 8 m band is 40.65–40.75 MHz. Check your
  national rules.
- The KX3 11 m patch is not tested on hardware. The 11 m patch was tested on
  a KX2 only.
- You flash modified firmware at your own risk.
