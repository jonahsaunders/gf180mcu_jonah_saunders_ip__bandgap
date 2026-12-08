# Final Integration

The bandgap reference is integrated into **slot 4** of the Chipalooza GF180MCU harness. This page holds everything about that integration: what is submitted, how the core is placed and wired, how it was verified, and what still needs a decision. The review of the core's own power rails is separate: [power-rail review and before/after results](POWER_RAIL_REVIEW.md).

[`gds/slot_4.gds.gz`](../gds/slot_4.gds.gz) is the submission layout: top cell `slot_4`, with the same outline, origin and pins as the harness's `slot4_wrapper.gds`, the released bandgap core inside, and wiring from the core to the harness pins. Tim Edwards reported 41 DCF.4 and 16 DPF.4 markers on the integrated chip. The revised slot leaves an 11 µm inset for slot-generated COMP and POLY2 fill along the bottom and left edges. A KLayout check against neighboring harness COMP reproduced both counts on the original filled layout and returned zero for each on the M5 bridge revision.

[![Layered view of the whole slot 4 layout](images/slot4-design.png)](images/slot4-design.png)

The whole-slot view shows the original tie-off layout. Panel (c) in the wiring figure below shows the revised bridge. The digital pin row is on the left and the dedicated pad pins are on the right. Layer heights are illustrative.

[![Layered view of the released bandgap core](images/bandgap-design.png)](images/bandgap-design.png)

The released core on its own. In the slot it is mirrored top to bottom and sits against the pad side.

[![Slot 4 wiring by net, with three details](../layout/slot4/slot4-integration.png)](../layout/slot4/slot4-integration.png)

Panels (a) and (b) show the output plate and the supply crossing at the core edge. Panel (c) shows the twelve M3 tie resistors in orange and the M5 bridge into digital ground at the bottom of the pin row.

## What is in the slot

- **Core:** [`layout/release/Bandgap_Core_Res.gds`](../layout/release/Bandgap_Core_Res.gds), unmodified, as a child cell (682.8 × 396.76 µm in a 1274.27 × 412.71 µm slot). It is mirrored about the x axis and placed flush against the pad side of the slot, at (578.6, 401.65) µm, so that its vref port lands at (1261.0, 51.25) µm inside the y span of the `s4_an[0]` pad pin. Mirroring keeps every gate orientation.
- **Wrapper contents:** boundary, pin metal, pin shapes and labels are copied verbatim from the harness wrapper ([`layout/harness/`](../layout/harness/README.txt), harness commit `cd6eca2`), so the cell lines up with the frame when it is dropped over the wrapper.
- **Wiring:** planned rectangles only, declared in [`build_slot4.py`](../layout/scripts/build_slot4.py). Nothing is maze routed.
- **Dummy fill** in the otherwise empty area left of the core, with the same drawing rules as the core's fill.

## Pin map

| Core port | Harness pin | Notes |
| --- | --- | --- |
| `vref` | `s4_an[0]` | Dedicated pad, default 5 V analog pad `gf180mcu_ocd_io__asig_5p0` |
| `avdd` | `vdd_5v0` | 5 V analog supply, switched per slot by the harness; the core is specified for 3.3 V to 5 V |
| `avss` | `vss_5v0` | |
| `dvdd` | `vdd_3v3` | 3.3 V supply for the trim logic, switched per slot by the harness |
| `dvss` | `vss_3v3` | Kept separate from `avss` inside the slot |
| `b0` … `b6` | `dig_in[0]` … `dig_in[6]` | Trim code, 3.3 V logic, `b0` is the LSB; the review simulations use code 72 |

Each unused 3.3 V digital output (`dig_out[0]` through `dig_out[11]`) connects to `vss_3v3` through its own 0.50 µm × 0.28 µm M3 resistor (`rm3`). The twelve ground-side terminals share an M3 collector. A 2 × 2 VIA3 array connects it to a local M4 landing, and a staggered 2 × 2 VIA4 array connects that landing to an M5 bridge. Only the M5 bridge reaches the ground strap. Each resistor gives the harness multiplexer a defined low while preserving its input’s port name for LVS.

[![Matched GDS close-ups of the twelve output ties, showing the original M3 connection to the ground strap and the revised M4 landing and M5 bridge](images/slot4-output-antenna-before-after.png)](images/slot4-output-antenna-before-after.png)

Both panels show the same area at the same scale. The VIA3 totals count every cut connected to the output pins across slot 4 at the VIA3 etch step. [Original GDS](https://github.com/jonahsaunders/gf180mcu_jonah_saunders_ip__bandgap/blob/5045702de4e9f4ae722097e0fd121e924233b1d1/gds/slot_4.gds.gz) · [M5 bridge GDS](../gds/slot_4.gds.gz).

Historical pin-row views show the [original M3 ground connection](images/slot4-tieoff-after.png) and the [pins before the tie resistors](images/slot4-tieoff-before.png).

Only the original pin metal is present on `s4_an[1]`, `dig_in[7..23]`, `analog_bus0..3`, `vbias`, `ibias0`, `ibias1`, `clk`, `reset`, `enable`.

The trim code is bits 6:0 of slot 4's 24-bit digital word. The harness RTL, the wrapper symbol and the frame's extracted layout netlist all connect `dig_in[k]` to bit `k` of that word (harness commit `cd6eca2`). The trim inputs drive transistor gates only, so a latched high bit cannot feed current into the block while its supplies are switched off.

## Traces

The output was the priority: the core's vref strap ends on the core edge and opens into the pad plate 0.6 µm later. The supplies then have to cross the 575 µm of empty slot between the pin row and the core, so they are wide and strapped on every metal.

| Net | Path | Width | Metals |
| --- | --- | ---: | --- |
| `vref` | 0.6 µm neck from the core's own 2 µm strap, then a plate 44.32 µm tall onto the pin; pin metal starts 8.03 µm from the core | 2 µm, then 44.32 µm | M5 and M4 to the plate, M5/M4/M3 plate, full via fields |
| `avdd` | Three stripes from the pin, 535 µm, into a vertical collector; two taps onto the PREF supply ring and one onto the M11–M13 spine | 3 × 30 µm; collector 30 µm; taps 30, 30 and 19 µm | M1–M5 strapped; taps M5 |
| `avss` | Two stripes from the pin, 531 µm, then a channel above the core that merges with the core's ground rail along 442.5 µm | 25.5 + 25.6 µm; channel 11.2 µm | Stripes M1–M5; channel M5 with 9.4 µm of M4 and M3 |
| `dvdd` | Stripe from the pin, 58.6 µm underpass below the AVDD collector, plate merged with the core's edge strap | 30 µm; underpass 16 µm | Stripe M1–M5; underpass M4+M3 |
| `dvss` | Stripe and riser from the pin, underpass, plate merged with the core's 50.4 µm edge strap | 30 µm; underpass 2 × 24 µm | Stripe M1–M5; underpass M4, M3 where the trim bits do not run |
| `b0`–`b6` | 0.29 µm pin lines step onto 2 µm pads within 25 µm of the pin row; 463–482 µm run; 23 µm bridge; 77 µm stub into the core pads | 2 µm | Run M3+M4 in parallel, bridge M5, stub M3; 12 cuts at each layer change |

No single piece of metal is wider than 30 µm, the limit above which the deck requires slots (MSLOT.1). Vias are 2 × 2 clusters on a fixed 1.6 µm lattice, dense where current changes layer and at least every 6.4 µm along the straps: 219,312 cuts in total.

The supply wiring is deliberately generous for a block that draws about 24–32 µA. By geometry the `avdd` stripes are about 6 squares and the `avss` stripes about 10 squares of five-metal strap, followed for `avss` by about 15 squares of channel. No resistance or capacitance figure is quoted because the slot wiring has not been extracted; the [power-rail review](POWER_RAIL_REVIEW.md) gives the extracted supply paths inside the core.

## Three things the first foundry run changed

The first version matched LVS but failed DRC with 17 violations. All three causes were fixed in the layout; no rule was waived or filtered.

1. **Density (DCF.1b, PL.8, M1.4–M4.4).** The deck measures density over the whole layout extent, and the left half of the slot was empty below metal 5. The supply stripes are now real M1–M5 stacks and the remaining area carries COMP, poly and metal dummy fill.
2. **Antenna (ANT.16_i_ANT.6, bits 5 and 6).** Metal-5 trim wires about 480 µm long connected directly to 3.3 V gates of 2.7 and 2.35 µm² gave ratios of 428 and 488 against a limit of 400. The long run is now on M3+M4 and reaches the core only through a short M5 bridge, so the long wire is not connected to the gates until the last metal is patterned.
3. **Dummy spacing (DM3.3).** The vref metal-3 plate was 0.6 µm from core dummy fill that reaches the core edge; it now starts 2.05 µm away.

## Verification

Tim traced the integrated VIA3 antenna marker to the harness gates on the twelve unused digital outputs. Physical extraction of the slot GDS treats the marked resistor necks as continuous M3, as the antenna deck does. Both revisions join all twelve pins at that stage. A GDS element comparison confined every change to the 3.25 µm × 9.50 µm tie-off area.

| Slot geometry on the output conductor | Original M3 tie | Revised M5 bridge |
| --- | ---: | ---: |
| VIA3 cuts at the VIA3 etch step | 8,784 | 4 |
| VIA4 cuts at the VIA4 etch step | 8,484 | 4 |
| Ground strap connected through VIA4 | Yes | No |
| Ground strap connected after M5 | Yes | Yes |

The edge-fill check also returned zero DCF.4 and DPF.4 markers against the neighboring substrate and guard-ring COMP in [harness revision `b994429`](https://github.com/RTimothyEdwards/gf180mcu_ocd_chipalooza/tree/b99442921ddad53ec3104e06c12c8bbd43274892).

The pinned IIC-OSIC-TOOLS image rebuilt the M5 bridge GDS and ran the GF180MCU-D decks on `slot_4` at commit `c7ba1c3`. The full-chip DRC rerun is pending. [Verification run](https://github.com/jonahsaunders/gf180mcu_jonah_saunders_ip__bandgap/actions/runs/48152695543) · [Machine-readable verdict](../layout/slot4/verification.json)

| Check | Result |
| --- | --- |
| Rebuild from source equals the committed GDS | Yes; uncompressed SHA-256 `3a08229b…674ff86` |
| Foundry DRC, top cell `slot_4`, flat | 0 violations, 776 rules executed |
| Antenna rules | Included in the same deck run, 0 violations |
| Density reported by the deck | COMP 37.6 %, poly 15.3 %, M1 48.6 %, M2 47.3 %, M3 50.1 %, M4 51.2 %, M5 54.1 % |
| Foundry LVS against [`slot_4.spice`](../layout/slot4/slot_4.spice) | Match, 125 combined devices on each side, including 12 `rm3` resistors |
| Top-level nets extracted by LVS | `avdd,vdd_5v0` · `avss,vss_5v0` · `dvdd,vdd_3v3` · `dvss,vss_3v3` · `s4_an[0],vref` · `b0,dig_in[0]` … `b6,dig_in[6]` · twelve distinct `dig_out` pins |

The extracted net names carry both the core label and the harness label, which shows each harness pin on the intended core net. [`slot_4.spice`](../layout/slot4/slot_4.spice) contains the released core with its ports mapped to the harness and twelve `rm3` instances, one from each digital output to `vss_3v3`.

Before the GDS is written, the builder itself checks every added shape against the flattened core and wrapper: clearances, via enclosure, dummy spacing, the 30 µm slot rule, the density minimums, and extracted connectivity. Each core port must merge with exactly its harness pin. Each of the twelve extracted `rm3` devices must connect one distinct output to the digital-ground rail.

## Rebuild

```sh
python3 layout/scripts/build_slot4.py          # writes gds/slot_4.gds.gz, slot_4.spice, slot_4_summary.json
python3 layout/scripts/build_slot4.py --check  # rebuilds in memory and compares
python3 layout/scripts/draw_slot4.py           # regenerates the wiring figure
python3 layout/scripts/render_slot4_3d.py      # regenerates the whole-slot picture
bash layout/verify_slot4.sh                    # foundry DRC and LVS, inside the pinned image
```

## Open items

These need a decision from the designer or the harness maintainer before the slot is frozen.

- **Harness DRC rerun.** Integrate the M5 bridge GDS and rerun chip-level DRC to confirm that the `dig_out` VIA3 antenna marker and both edge-fill spacing rules clear in the assembled chip.
- **Trim code at power-up and on deselect.** The core has no stored default. The harness latches power up in an arbitrary state, and the harness procedure writes zeros before a slot is deselected, so the trim code has to be written each time slot 4 is selected: put the code on the digital bus and pulse `dig_ena`.
- **Output loading.** vref is a high-impedance output, and the wrapper's analog pin is the direct pad connection, not the pad's ESD-resistor pin. Measure it with a high-impedance instrument or a buffer.
- **Supply choice.** `avdd` uses the gated 5 V rail and `dvdd` the gated 3.3 V rail. Confirm these are the intended operating supplies.
- **Harness wrapper version.** The copy in `layout/harness/` is from harness commit `cd6eca2` (2 November 2026). Rebuild and re-verify if the slot-4 wrapper changes.
- **No extraction or simulation of the slot wiring.** The post-layout results in this repository are for the core.

To freeze the slot, the harness `config.txt` needs this repository's URL as `s4_source` and the branch and commit as `s4_version`.

[Back to project overview](../README.md)
