# Rev F32 LiDAR • board handoff

Start with the [three-page fit guide](RevF_board_guide.pdf). Page 1 prints at actual size on US Letter when scaling is off. Measure the 50 mm bar before cutting a template. Page 2 shows both M01 populations. Page 3 covers the angle readers and range port.

**One scanner uses two profiles and three physical boards.** The nominal laminate thickness is 1.60 mm throughout. The four-layer shared M01 layout is a design goal. Both populations still need full footprint, connectivity and routing review before fabrication.

| Station | Blank | Parts and interfaces |
|---|---|---|
| [E01 • BASE](04_Parts/E01_BASE.csv) | M01 × 1, fixed | External 12 V via E32, PTC and reverse protection, E30 protected output to the slip ring. ESP32-C3, TMC2209 with two sense resistors, E31 stepper, E09 software stop request and E20 service pads. |
| [L01 • ACQ](04_Parts/L01_ACQ.csv) | M01 × 1, rotating | L33 receives the protected pair. STM32G474RET6, ESP32-C3, microSD, AP63205 5 V supply and 680 µF reservoir for L30. DRV8316CT and L31 pitch phases, L03 pitch reader, L32 azimuth input, F06 fan, L40 SWD and L42 radio service pads. |
| [A07 • RING](04_Parts/A07_RING.csv) | A07 / AZ-01 × 1, two layers | Fit two MAQ600A readers below the deck, each with 1 µF, 100 nF and 33 Ω return damping. W12 carries power, ground, shared SPI and two chip selects back to L32. |

Each M01 file already includes its common parts. Fit the AP63203 3.3 V rail, protected bus bypass and TVS, external-antenna C3 module, NTC and service pads on both. E30 and L33 share one polarized site. Only E01 gets the raw inlet. Only L01 gets the two optional 1.5 kΩ I²C pull-up positions, initially unpopulated. The slip ring carries power and return. The rotating MCU timestamps range and both angles locally. Its C3 handles the wireless link.

[Allocation](04_Parts/allocation.csv) counts 177 proposed items across 46 project purchase codes, including the two optional resistors, external antennas and microSD media. Use the [full BOM](../../../../Lidar_Direct_RevF/engineering/purchase/BOM_US.csv) for board stock, plugs, terminals, cable and purchasing quantities. Consult [harness order](04_Parts/harness.csv), [G474 assignments](04_Parts/L05_G474.csv), [C3 assignments](04_Parts/C3_02U.csv) and the [electrical proposal](../../../../Lidar_Direct_RevF/engineering/Electrical.md) before selecting footprints.

## Get the shapes into KiCad

1. The [M01](../RevF_Paste/M01.kicad_pcb) and [A07](../RevF_Paste/A07.kicad_pcb) mechanical starters already include the edges and isolated M3 mounting footprints. Use a copy for each design. Avoid importing duplicate profiles or drills.
2. As a DXF alternative, use **File → Import → Graphics** with the [M01 profile](01_Import/M01_Edge_Cuts.dxf) or [A07 profile](01_Import/A07_Edge_Cuts.dxf) on `Edge.Cuts`. Use mm at 1×. M01 closes with 26 straight segments. A07 uses true circles of Ø39.40 and Ø19.00 mm. Place each standalone origin at (100, 100) mm for the example page coordinates in [NPTH.csv](01_Import/NPTH.csv). Add the [four mounting footprints](../RevF_Paste/RevF_Mount.pretty) per blank. M01 uses Ø3.40 mm nonplated drills and A07 Ø3.45 mm. Grounding through hardware is outside this proposal.
3. Import any [guides](02_Guides) at the same origin and scale on separate user layers. `hole_targets` and `clearance` are references only. `F` and `B` files show package projections viewed from the front. Use the appropriate station. Keep all guide lines off `Edge.Cuts`. Assign actual copper rules, isolation and via restrictions separately. [KiCad PCB Editor manual](https://docs.kicad.org/10.0/en/pcbnew/pcbnew.html)
4. Compare a mechanical export with the matching [STEP blank and proxy assembly](03_STEP). These simplified assemblies reserve space for the modeled hardware. [Package limits](02_Guides/package_limits.csv) give body bounds. The projected guides omit fine MCU leads and duplicate shields. Verify actual land patterns, tail lengths, pin 1 orientations, plug extraction, antenna lead paths and magnetic gaps. No circuit, copper or fabrication outputs are supplied here.

## Datums and fit checks

All coordinates are mm from the board cross on page 1. View the connector side of M01 and the deck side of A07. Positive x points right and y points up. The bottom plane is z = 0 and the front plane is z = 1.60. For a KiCad page datum (a, b), use (a + x, b − y). M01 already includes the single reflection from the legacy service drawing, with (x, y, z) = (−u, v, w + 1.6). The wide notch is on the left. The SD and fan interfaces exit on the right. A07 keeps its original axes.

| Station | Scanner X at home | Scanner Y | Scanner Z |
|---|---|---|---|
| E01 | x − 46.7 | y | z + 15.4 |
| L01 | 7.5 − x | z − 49 | 135.6 + y |
| A07 | x | y | z + 60.6 |

- **M01.** Reserve Ø8.30 around every mount on both sides. The B01 posts contact E01 back and T11 posts contact L01 front. The corresponding heads are Ø5.50 with Ø7.00 tool access. H4 has only 1.673 mm of laminate between the nominal drill and notch. The nominal support overhangs the notch by 0.777 mm. H1 has just 0.55 mm from the L32a connector box to the reserved post. Confirm the printed seat, router radius, connector tolerance and driver access before ordering. Place the L03 sensing centre at (0, 40.40) on the front.
- **A07.** Keep the top flush against H04 except for W12. The 10.30 × 6.00 mm R1.70 opening at (0, −15) belongs to the deck. Leave the ring intact. Fit seven solder lands within the opening and test wire relief. Keep Ø7.00 tool clearance underneath. Match reader orientation with centres at (−13.75, 0) and (13.75, 0).
- **L30.** The B6B-PH-K-S header and PHR-6 housing describe the acquisition board end. Assign nets using the [Garmin v3HP diagram](https://static.garmin.com/pumac/LIDAR-Lite_v3HP_Instructions_EN.pdf#page=2) and verify continuity on the actual cable. The [SEN-14599 listing](https://www.sparkfun.com/lidar-lite-v3hp.html) specifies 200 mm. W14 + W13 is 44.920 + 163.971 = 208.891 mm at neutral, an 8.891 mm nominal deficit before termination and slack. Preserve the sensor end and qualify an extension on the yoke-fixed W13 section. Keep W14 and the moving journal clear of terminations. The Ø8.70 passage and Ø3.26 bundle are assumptions to measure. The [010-01722-13 listing](https://www.ebay.com/itm/287783272772) remains unconfirmed for mechanical and electrical interchangeability.

## Verification scope

Against [RevF32.step](../../../../Lidar_Drawer_F32/output/RevF32.step), the reloaded DXF boundaries with the specified drills match all [three installed substrates](05_Checks/profile_match.csv), [12 screw axes](05_Checks/seats.csv) and [132 projected body references](05_Checks/package_match.csv) within 0.0001 mm in the model. [Standalone starter drill checks](05_Checks/paste_holes.csv) cover both individual boards at (100, 100). [Source hashes](05_Checks/source_SHA256.txt) identify the geometry inputs. These are digital comparisons. Physical tolerances, fit under motion, shared copper feasibility and electrical function remain unverified.

