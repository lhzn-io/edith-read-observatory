# Bluff Point Build: Mast, Foundation, Power and Wiring

**Status:** design draft for the County Parks site visit, December 2026. Part of the [architecture](architecture.md). Loads below are first estimates, not an engineered design; a permanent structure may need a stamped design.

## Layout

![Plan view of the bluff station: setback from the crest, open-water sector, tripod, DIY station and ground rod](figures/bluff-plan.svg)

* **Station position:** at least 3 m back from the bluff crest and behind any fence line, so the anchors sit in stable ground and visitors cannot reach the bluff face around the station. Confirm the setback with County Parks.
* **Orientation:** the ATMOS engraved N toward true north. Magnetic declination at Rye is about 13° W (check the NOAA calculator on install day): true north reads about 13° on a compass.
* **Open-water sector (south through southeast):** nothing taller than 1 m below the ATMOS head stands in it. The solar panel faces south below the head; the enclosure and antenna sit on the north (land) side.
* **DIY STEM station:** 2.5 m northeast of the ATMOS (a line across the open-water sector), head at the same height, never above the ATMOS pyranometer.
* **Ground rod:** about 1.5 m northwest of the mast, out of the tripod footprint and away from foot traffic.
* **LoRa path:** the shore station is 256 m away at a bearing of 311°. The first Fresnel zone at 915 MHz is about 4.6 m in radius at mid-path, so trees between the bluff and the building will cost signal; the RF survey measures it.

## Mast and Tripod

![Elevation looking west: mast, tripod, ATMOS 41 Gen 2, antenna arm, panel, enclosure, ground rod and DIY station](figures/bluff-elevation.svg)

* **Mast:** 1-1/2 in Schedule 40 hot-dip galvanized steel pipe (48.3 mm OD, within the ATMOS 31.8 to 50.8 mm range), 2.5 m long, foot on the ground pad, ATMOS on top. Head at about 2.5 to 2.8 m. Cut longer (to 3.0 m) if shrubs in the open-water sector need clearing.
* **Tripod:** steel weather-station tripod with a clamp at the apex (1.2 m) and a lower collar near the foot; legs at 1.0 m radius, oriented north, 120° and 240° so the south face between two legs stays clear for the panel.
* **Antenna arm:** 0.5 m arm on the north side at 1.9 m; 915 MHz fiberglass antenna (about 3 dBi, N connector) pointing up, its tip below the ATMOS head.
* **Panel:** 10 W, about 0.36 by 0.25 m, on a tilt bracket on the south face, lower edge at 0.85 m, 60° tilt. A noon mast shadow across series cells would cut output sharply, so the panel goes in front of the mast, not behind it.
* **Enclosure:** polycarbonate IP66 (NEMA 4X), about 250 by 200 by 130 mm, pole-mounted on the north face at 0.55 to 0.80 m, in the panel's shade in summer. Cable glands and a breather vent on the bottom.
* **Hardware:** stainless U-bolts and clamps on galvanized steel; insulating washers between the aluminum panel frame and steel.

## Foundation Options

![Three foundation options: tripod on earth anchors, ground screw, concrete pier](figures/bluff-foundations.svg)

| Option | Description | Ground disturbance | Use |
| :--- | :--- | :--- | :--- |
| A. Tripod on earth anchors | Three screw-in earth anchors, 0.6 to 0.75 m, one per leg, legs strapped to the anchor eyes | Three hand-turned anchors, fully removable | Recommended for the first season and the trial |
| B. Ground screw | Helical ground screw, 1.0 to 1.5 m, with a socket for the mast; 2 in Schedule 40 lower section to 1.5 m, swaged to 1-1/2 in above | One machine- or hand-driven screw, removable | Permanent option without concrete or tripod |
| C. Concrete footing | 300 mm diameter pier to 1.1 m (below the 36 to 42 in Westchester frost depth; confirm), galvanized sleeve cast in | Excavation | Permanent option if County Parks prefers it |

Ballast in place of anchors (option A) needs about 90 kg per leg to resist the design wind with a 1.5 safety factor; anchors are the practical choice.

## Wind Loads (First Estimate)

Design wind: 3 s gust of about 54 m/s (115 to 120 mph for Risk Category II in coastal Westchester; confirm with the ASCE Hazard Tool), velocity pressure q = 0.613 V² ≈ 1.8 kPa, drag coefficient 1.2 on every part.

| Part | Area (m²) | Force (N) | Height (m) | Moment at ground (N·m) |
| :--- | ---: | ---: | ---: | ---: |
| ATMOS head | 0.028 | 60 | 2.6 | 156 |
| Mast, 2.5 m of 48 mm pipe | 0.12 | 257 | 1.25 | 321 |
| Panel, 10 W | 0.09 | 195 | 1.0 | 195 |
| Enclosure | 0.05 | 108 | 0.7 | 76 |
| Antenna and arm | 0.014 | 30 | 2.2 | 66 |
| **Total** | | **650** | | **about 810** |

* **Tripod (A):** the mast cantilevers 1.3 m above the apex clamp, carrying the ATMOS, the upper pipe and the antenna: about 175 N·m, a bending stress near 35 MPa in 1-1/2 in Schedule 40 (section modulus 5,350 mm³) against a 240 MPa yield. Overturning about two leg feet (lever 1.5 m for a 1.0 m leg radius) lifts the third leg by about 570 N (58 kgf), within a 0.6 m earth anchor's rating in firm soil.
* **Single post (B, C):** the full 810 N·m at ground level gives 150 MPa in 1-1/2 in pipe, a safety factor of 1.6, too thin. The 2 in lower section (section modulus 9,200 mm³) brings it to 89 MPa (factor 2.7).
* A 20 W panel doubles the panel load and adds about 200 N·m; keep 10 W unless the site visit finds shade.

## Power and Signal Wiring

![Enclosure layout](figures/bluff-enclosure.svg)

![Power, signal and ground wiring](figures/bluff-wiring.svg)

* Panel (10 W) to 2 A blade fuse to the charge controller PV input.
* Controller battery terminals to the 12 V 7 Ah AGM through a 2 A blade fuse within 150 mm of the battery positive.
* Controller load output (low-voltage disconnect) to a 1 A fuse to the 5 V buck converter.
* 5 V rail to the ATMOS supply wire and the Feather USB/5 V pin.
* ATMOS SDI-12 data wire through the SDI-12 surge protector at the gland, then the BSS138 level shifter (5 V side) to an ESP32 GPIO (3.3 V side).
* DIY station: its own cable to the box, 5 V and I2C or a second SDI-12 address, through its own surge protector.
* Antenna coax (LMR-240, about 1.5 m) to an N bulkhead lightning arrestor on the box, then a short pigtail to the RFM95W.
* Ground bar in the box: battery negative (single-point), surge protector grounds, arrestor body, and a #6 AWG bare copper lead to the 2.4 m (8 ft) copper-clad ground rod; the mast bonded to the same rod with a listed pipe clamp.
* Wire colors from the Gen 2 manual, checked on the bench before the first power-up.

## Energy Budget

| Mode | Load (Wh/day) | Controller and buck (Wh/day) | Days on 40 Wh usable |
| :--- | ---: | ---: | ---: |
| Logger only | 0.1 | 0.2 | about 130 |
| Logger and relay | 1.2 | 0.2 | about 30 |

10 W panel at 60° in December: about 15 Wh on an average day after losses.

## Parts List

| Item | Specification | Qty | Status |
| :--- | :--- | ---: | :--- |
| Weather station | METER ATMOS 41 Gen 2, SDI-12, 5 m cable | 1 | To order ($2,305 list) |
| Mast | 1-1/2 in Sch 40 hot-dip galvanized pipe, 2.5 to 3.0 m | 1 | To buy |
| Tripod | Steel weather-station tripod, apex clamp for 48 mm pipe, 1.0 m leg radius | 1 | To choose |
| Earth anchors | Screw-in, 0.6 to 0.75 m, with straps or turnbuckles | 3 | To buy |
| Ground rod | 5/8 in by 8 ft copper-clad, acorn clamp, pipe ground clamp, #6 AWG bare copper | 1 set | To buy |
| Solar panel | 10 W 12 V monocrystalline with tilt bracket, stainless U-bolts | 1 | To buy |
| Battery | 12 V 7 Ah AGM, F2 terminals | 1 | To buy |
| Charge controller | Lead-acid, temperature-compensated, load output with LVD, self-consumption under 1 mA | 1 | To choose |
| 5 V converter | Low-quiescent buck, 12 V in, 5 V 600 mA out | 1 | To buy |
| Fuses | Inline blade fuse holders, 1 A and 2 A fuses | 3 | On hand |
| Enclosure | Polycarbonate IP66, about 250 by 200 by 130 mm, mounting plate, pole kit, glands, breather vent | 1 | To buy |
| Node | Adafruit ESP32-S2 Feather, RFM95W LoRa FeatherWing | 1 | On hand |
| Level shifter | BSS138 bidirectional, 2 channels or more | 1 | To buy |
| Surge protection | Low-voltage data line protector (SDI-12), N bulkhead coaxial arrestor | 2 + 1 | To choose |
| Antenna | 915 MHz fiberglass, about 3 dBi, N female; 0.5 m side arm; LMR-240 jumper | 1 | To buy |
| Wire | Power wire, crimp splices | | On hand |

## Install Sequence

1. Bench: wire and run the full box with the ATMOS for a week; measure average current in both modes.
2. Site: mark true north, set the station point at the agreed setback, check the open-water sector for obstructions.
3. Set the earth anchors and tripod; plumb the mast; level the ATMOS within 4.5° (its tilt reading confirms); align N to true north.
4. Drive the ground rod and bond the mast before mounting any electronics.
5. Mount the enclosure, panel and antenna arm; run cables through drip loops into the bottom glands.
6. Connect the battery last; confirm readings arrive at the shore station.
7. Photograph the install from four directions and log heights, bearings and serial numbers.

## Open Items

* Setback from the crest, fence line and the station point: County Parks site visit.
* Soil at the station point (sand, till or rock) decides anchor type.
* Gen 2 average current with 3 s wind sampling (from the integrator guide, then the bench).
* Charge controller and 5 V converter quiescent currents, measured.
* Whether County Parks wants the station removable (option A) or permanent (B or C), and whether a permanent option needs a stamped design.
