# Final Integration

The bandgap reference is integrated into **slot 4** of the Chipalooza GF180MCU harness. This page holds everything about that integration: what is submitted, how the core is placed and wired, how it was verified, and what still needs a decision. The review of the core's own power rails is separate: [power-rail review and before/after results](POWER_RAIL_REVIEW.md).

[`gds/slot_4.gds.gz`](../gds/slot_4.gds.gz) is the submission layout: top cell `slot_4`, with the same outline, origin and pins as the harness's `slot4_wrapper.gds`, the released bandgap core inside, and wiring from the core to the harness pins. Tim Edwards reported 41 DCF.4 and 16 DPF.4 markers on the integrated chip. The revised slot leaves an 11 µm inset for slot-generated COMP and POLY2 fill along the bottom and left edges. A KLayout check against neighboring harness COMP reproduced both counts on the previous GDS and returned zero for each on this revision.

[![Layered view of the whole slot 4 layout](images/slot4-design.png)](images/slot4-design.png)

The whole-slot view is rendered from the submission GDS. The digital pin row is on the left and the dedicated pad pins are on the right. Layer heights are illustrative.

[![Layered view of the released bandgap core](images/bandgap-design.png)](images/bandgap-design.png)

The released core on its own. In the slot it is mirrored top to bottom and sits against the pad side.

[![Slot 4 wiring by net, with three details](../layout/slot4/slot4-integration.png)](../layout/slot4/slot4-integration.png)

Panels (a) and (b) show the output plate and the supply crossing at the core edge. Panel (c) shows the digital pin row, with an orange marker for each of the twelve M3 tie-off resistors.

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

Each unused 3.3 V digital output (`dig_out[0]` through `dig_out[11]`) connects to `vss_3v3` through its own 0.50 µm × 0.28 µm M3 resistor (`rm3`). A short M3 collector joins the slot’s existing digital-ground strap. Each resistor gives the harness multiplexer a defined low while preserving its input’s port name for LVS.

[![Twelve marked M3 resistors connect the digital outputs to the 3.3 V ground strap](images/slot4-tieoff-after.png)](images/slot4-tieoff-after.png)

The close-up is rotated 90° clockwise so the bit numbers read left to right. [Pin row before the tie-offs](images/slot4-tieoff-before.png).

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

No single piece of metal is wider than 30 µm, the limit above which the deck requires slots (MSLOT.1). Vias are 2 × 2 clusters on a fixed 1.6 µm lattice, dense where current changes layer and at least every 6.4 µm along the straps: 219,304 cuts in total.

The supply wiring is deliberately generous for a block that draws about 24–32 µA. By geometry the `avdd` stripes are about 6 squares and the `avss` stripes about 10 squares of five-metal strap, followed for `avss` by about 15 squares of channel. No resistance or capacitance figure is quoted because the slot wiring has not been extracted; the [power-rail review](POWER_RAIL_REVIEW.md) gives the extracted supply paths inside the core.

## Three things the first foundry run changed

The first version matched LVS but failed DRC with 17 violations. All three causes were fixed in the layout; no rule was waived or filtered.

1. **Density (DCF.1b, PL.8, M1.4–M4.4).** The deck measures density over the whole layout extent, and the left half of the slot was empty below metal 5. The supply stripes are now real M1–M5 stacks and the remaining area carries COMP, poly and metal dummy fill.
2. **Antenna (ANT.16_i_ANT.6, bits 5 and 6).** Metal-5 trim wires about 480 µm long connected directly to 3.3 V gates of 2.7 and 2.35 µm² gave ratios of 428 and 488 against a limit of 400. The long run is now on M3+M4 and reaches the core only through a short M5 bridge, so the long wire is not connected to the gates until the last metal is patterned.
3. **Dummy spacing (DM3.3).** The vref metal-3 plate was 0.6 µm from core dummy fill that reaches the core edge; it now starts 2.05 µm away.

## Verification

The edge-fill revision removes 119 dummy COMP and 42 dummy POLY2 squares. The rebuilt GDS matches its recorded hash, and the standalone GF180MCU-D LVS comparison matches. KLayout 0.30.5 ran 752 standalone non-antenna DRC rules with zero markers. Its antenna evaluator cannot execute the `copy()` expression in the deck. The full-chip DRC rerun and identification of the antenna net Tim reported are pending.

The neighboring COMP used for the two spacing checks comes from the substrate divider, project control area and power-switch guard rings in [harness revision `b994429`](https://github.com/RTimothyEdwards/gf180mcu_ocd_chipalooza/tree/b99442921ddad53ec3104e06c12c8bbd43274892).

### Previous tie-off revision

The pinned IIC-OSIC-TOOLS image verified the tie-off GDS in [`slot4-verify.yml`](../.github/workflows/slot4-verify.yml) at commit `4266fe2`. [Workflow run](https://github.com/jonahsaunders/gf180mcu_jonah_saunders_ip__bandgap/actions/runs/47555875087). The workflow reruns on every push to `main` that touches the slot's files. The printed verdict is saved as [`layout/slot4/verification.json`](../layout/slot4/verification.json).

| Check | Result |
| --- | --- |
| Rebuild from source equals the committed GDS | Yes; uncompressed SHA-256 `fa399a91…8a53f9` |
| Foundry DRC, top cell `slot_4`, flat | 0 violations, 776 rules executed |
| Antenna rules | Included in the same deck run, 0 violations |
| Density reported by the deck | COMP 38.2 %, poly 15.5 %, M1 48.6 %, M2 47.3 %, M3 50.1 %, M4 51.2 %, M5 54.1 % |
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

- **Harness DRC rerun.** Repeat the chip-level DRC on the edge-fill revision. Tim also reported an antenna violation on the previous assembled chip. The rule and affected net are needed to choose a routing change.
- **Trim code at power-up and on deselect.** The core has no stored default. The harness latches power up in an arbitrary state, and the harness procedure writes zeros before a slot is deselected, so the trim code has to be written each time slot 4 is selected: put the code on the digital bus and pulse `dig_ena`.
- **Output loading.** vref is a high-impedance output, and the wrapper's analog pin is the direct pad connection, not the pad's ESD-resistor pin. Measure it with a high-impedance instrument or a buffer.
- **Supply choice.** `avdd` uses the gated 5 V rail and `dvdd` the gated 3.3 V rail. Confirm these are the intended operating supplies.
- **Harness wrapper version.** The copy in `layout/harness/` is from harness commit `cd6eca2` (2 November 2026). Rebuild and re-verify if the slot-4 wrapper changes.
- **No extraction or simulation of the slot wiring.** The post-layout results in this repository are for the core.

To freeze the slot, the harness `config.txt` needs this repository's URL as `s4_source` and the branch and commit as `s4_version`.

[Back to project overview](../README.md)
