# MSI Katana 15 B12VFK — Thermal Paste Replacement

Repaste log for the MSI Katana 15 B12VFK (**Intel Core i7-12650H** +
**NVIDIA RTX 4060 Mobile**, 2x16GB DDR5-4800 CL40 Corsair `CMSX32GX5M2A4800C40`,
2TB Samsung 970 EVO M.2 SSD), replacing the factory thermal compound with
**Honeywell PTM7950** (phase-change pad) on the CPU and GPU dies, and
**UPSIREN U6 PRO** thermal paste on the MOSFETs (VRM).

> **Note:** alongside the repaste, this log also covers the [BIOS](#bios-customization)
> and [MSI Center](#msi-center-configuration) tuning done on top of it
> (custom TDP/power limits, VMD disabled, Extreme Performance scenario,
> and a custom fan curve) — worth keeping in mind when comparing the
> before/after results below, since they aren't from the repaste alone.

## Materials

| Component | Stock | Replacement |
|---|---|---|
| CPU die | Factory paste | Honeywell PTM7950 (phase-change pad) |
| GPU die | Factory paste | Honeywell PTM7950 (phase-change pad) |
| MOSFETs / VRM | Factory 1mm thermal pad | UPSIREN U6 PRO |

Honeywell PTM7950 was chosen for the CPU/GPU because it's a phase-change
material rather than a liquid paste — it softens and re-flows at operating
temperature, doesn't pump out or dry up over time, and holds up well under
the sustained high power density typical of thin laptop chassis. UPSIREN U6
PRO was used on the MOSFETs as a conventional high-performance paste.

## Process (overview)

1. Powered down the laptop, disconnected the charger, and removed the
   battery connector.
2. Removed the bottom panel screws and pried off the chassis cover.
3. Removed the heatsink/heat-pipe assembly covering the CPU, GPU, and VRM.
4. Cleaned off the old thermal paste from the CPU and GPU dies, peeled off
   the factory 1mm thermal pads from the MOSFETs, and cleaned the
   corresponding contact points on the heatsink using isopropyl alcohol.
5. Applied Honeywell PTM7950 pads to the CPU and GPU dies, and UPSIREN U6
   PRO paste to the MOSFETs.
6. Reassembled the heatsink, torqued screws in the manufacturer's
   recommended star/diagonal pattern, and reassembled the chassis.
7. Let the system idle briefly before load-testing, to give the PTM7950
   pads time to reach and soften at operating temperature.

![Bare board mid-repaste — PTM7950 applied to the CPU and GPU dies, stock pink thermal pads still in place on the MOSFET/VRM areas before being replaced with UPSIREN U6 PRO](repaste.jpg)

## Testing

Two workloads were used to compare before and after results:

- **AIDA64 System Stability Test** — CPU + FPU + cache + system memory
  stress, run on AC power.
- **Counter-Strike 2** — in-game VProf performance report on the `dust2`
  benchmark map (`cs2_*.png`).
- **3DMark** — benchmark run (`result_*.3dmark-result`).

### AIDA64 Stability Test

| | Before (stock paste, 24°C ambient) | After (PTM7950/U6 PRO, 25.5°C ambient) |
|---|---|---|
| Duration | ~20 min | ~30 min |
| CPU max temp | 81°C | 68°C |
| CPU avg temp | 75.2°C | 64.2°C |
| CPU throttling | Up to 1% — **"Overheating Detected"** | 0% |
| CPU package power (avg) | 35.19 W | 35.04 W |

Despite a longer test duration and higher ambient temperature, the
post-repaste run ran **13°C cooler at peak** and **11°C cooler on average**,
with throttling eliminated entirely. Fan noise was also noticeably lower
after the repaste, both at idle and under sustained high CPU load — lower
die temperatures meant the fan curve no longer needed to ramp as
aggressively to keep up.

| Before | After |
|---|---|
| ![AIDA64 stability test, stock paste — unified graph](stabilitytest_before_24C.png) | ![AIDA64 stability test, after repaste — unified graph](stabilitytest_after_25,5C.png) |
| ![AIDA64 stability test, stock paste — statistics](stabilitytest2_before_24C.png) | ![AIDA64 stability test, after repaste — statistics](stabilitytest_after2_25,5C.png) |

### Counter-Strike 2 (dust2 benchmark, in-game FPS)

Tested on an external 240Hz 1080p monitor.

| | Before | After |
|---|---|---|
| Avg FPS | 361.5 | 365.6 |
| 1% low FPS | 147.1 | 153.4 |

Average FPS improved modestly (~1%), with a more noticeable gain in the 1%
low (~4%), consistent with reduced thermal throttling.

| Before | After |
|---|---|
| ![CS2 VProf performance report, stock paste](cs2_before.png) | ![CS2 VProf performance report, after repaste](cs2_after.png) |

### 3DMark

Raw results captured in [`result_before_24,5C.3dmark-result`](result_before_24,5C.3dmark-result)
(before) and [`result_after_25,5C.3dmark-result`](result_after_25,5C.3dmark-result)
(after).

### Power limit comparison: 35W vs 200W (CPU)

To see whether the 35W daily-driver CPU power limit (documented in
[BIOS customization](#bios-customization)) was leaving meaningful
performance on the table post-repaste, Power Limit 1/2 were temporarily
raised to 200W in BIOS for a side-by-side comparison.

**Cinebench 2026**

| | 35W | 200W |
|---|---|---|
| CPU (Multi Core) | 2220 pts | 2654 pts (+19.6%) |
| CPU (Single Thread) | 413 pts | 419 pts |
| MP Ratio | 5.38x | 6.34x |

**HWiNFO — CPU temps and power (per-run min/avg/max)**

| | 35W | 200W |
|---|---|---|
| Core temp max | 78°C | 90°C |
| Core temp avg | 56°C | 58°C |
| CPU package max | 79°C | 89°C |
| CPU package avg | 64°C | 67°C |
| CPU power draw (max) | 42.3 W | 121.8 W |
| PL1/PL2 limit set | 35.0 W | 200.0 W |

Even with PL1/PL2 set to 200W, actual sustained draw peaked around 122W —
the extra headroom isn't fully used, but it's enough to push core temps
up to 90°C. No CPU thermal throttling ("Tepelné zkrácení jader" in
HWiNFO) was recorded at either power limit during the Cinebench runs.

**Counter-Strike 2 (dust2, in-game FPS)**

| | 35W (repaste baseline) | 200W |
|---|---|---|
| Avg FPS | 365.6 | 368.3 |
| 1% low FPS | 153.4 | 148.2 |

Unlike Cinebench, the longer, sustained CS2 benchmark run did show very
light thermal throttling at 200W: average FPS ticked up marginally
(+0.7%), but the 1% low actually regressed slightly (-3.4%), suggesting
the higher power draw starts to brush against the cooler's limits under
sustained gaming load even though it doesn't show up in the short
Cinebench run.

**Verdict**

At 200W the fans ran noticeably louder to dissipate the extra heat, for
a ~20% Cinebench multi-core gain but essentially no real-world CS2
benefit (marginally better average, worse 1% low). Given the noise and
the light throttling creeping in under sustained load, 35W remains the
better daily-driver setting — 200W is only worth reaching for in short,
CPU-bound bursts rather than as a standing configuration.

| 35W | 200W |
|---|---|
| ![Cinebench 2026, 35W power limit](cinebench_35W.png) | ![Cinebench 2026, 200W power limit](cinebench_200W.png) |
| ![HWiNFO sensors, 35W power limit](hwinfo_35W.png) | ![HWiNFO sensors, 200W power limit](hwinfo_200W.png) |

![CS2 VProf performance report, 200W power limit](cs2_200W.png)

## Files in this repo

- `repaste.jpg` — bare board during the repaste.
- `stabilitytest_before_24C.png`, `stabilitytest2_before_24C.png` — AIDA64
  stability test, stock paste.
- `stabilitytest_after_25,5C.png`, `stabilitytest_after2_25,5C.png` — AIDA64
  stability test, after repaste.
- `cs2_before.png`, `cs2_after.png` — CS2 VProf performance reports.
- `result_before_24,5C.3dmark-result`, `result_after_25,5C.3dmark-result` —
  3DMark result files.
- `cinebench_35W.png`, `cinebench_200W.png` — Cinebench 2026 scores at
  each CPU power limit.
- `hwinfo_35W.png`, `hwinfo_200W.png` — HWiNFO sensor snapshots at each
  CPU power limit.
- `cs2_200W.png` — CS2 VProf performance report at the 200W power limit.

## BIOS customization

BIOS version: `E1585IMS.31.A`

The BIOS ships with most advanced menus hidden. To unlock them, hold
**Right Shift + Right Ctrl + Left Alt + F2** at the MSI splash screen
during boot.

With the hidden menus unlocked, the following settings were changed:

**`Advanced\Power & Performance\CPU - Power Management Control\Config TDP Configuration`**

| Setting | Value |
|---|---|
| Config TDP Configuration | Custom Settings Nominal |
| Power Limit 1 | 35000 |
| Power Limit 2 | 40000 |

**`Advanced\Power & Performance\CPU - Power Management Control`**

| Setting | Value |
|---|---|
| Power Limit 4 Override | Disabled |

**`Advanced\System Agent (SA) Configuration\VMD setup menu`**

| Setting | Value |
|---|---|
| Enable VMD controller | Disabled |

## MSI Center configuration

Alongside the BIOS changes, MSI Center was set up as follows:

- **User Scenario**: `Extreme Performance`
- **GPU Switch**: `Discrete Graphics Mode`
- **Fan Speed**: `Advanced` custom fan curve (Fan 1 / Fan 2), tuned to ramp
  up sooner than the default `Auto` curve.

![MSI Center — Features, User Scenario set to Extreme Performance with Discrete Graphics Mode](msi_center_settings.png)

![MSI Center — Advanced Settings, custom Fan 1/Fan 2 speed curves](msi_center_fans.png)

## Conclusion

Replacing the factory thermal compound with Honeywell PTM7950 on the
CPU/GPU and UPSIREN U6 PRO on the MOSFETs meaningfully reduced sustained
CPU temperatures and eliminated thermal throttling under stress, with
smaller but measurable gains in real-world gaming performance. It also
made the laptop noticeably quieter, both at idle and under load, as the
fans no longer needed to work as hard to hold the same temperatures.
