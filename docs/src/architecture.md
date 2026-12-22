# Edith G. Read Coastal Observatory: Architecture

**Status:** design draft, December 2026. The shore side is the winter 2026-27 work item; nothing is installed yet, and every installation depends on Westchester County Parks approval.

![Cross-section from land to Long Island Sound with the seven systems and their radio links](figures/cross-section.svg)

## Summary

Seven systems around the Edith Read Wildlife Sanctuary waterfront in Rye, NY. Everything with a computer and a radio receiver ashore lives in one shore station in the visitor center closet, where there is wall power and a 5G uplink; its antennas sit on a short mast on the building. The waterfront bluff keeps only what has to be outside: a METER ATMOS 41 Gen 2 weather station, a solar LoRa node that reads it and sends the readings to the shore station (and relays the small boats if the RF survey shows the need), and a DIY weather station built as a STEM project and compared against the ATMOS. Two systems stay off the shore station by design: a commercial wave and current buoy reports through its vendor's cloud, and an acoustic receiver logs underwater until divers recover its data.

## Sites

| Pair | Distance | Bearing from the first |
| :--- | ---: | :--- |
| Visitor center to bluff point | 256 m | about 131° (southeast) |
| Bluff point to Transport Rock | 710 m | about 205° (south-southwest) |
| Visitor center to Transport Rock | 819 m | about 188° (south) |

The shore station is in the visitor center; the bluff point is on the waterfront below the small bluffs; the acoustic receiver is planned near Transport Rock. The coastline shape is not yet surveyed.

## Systems

| No. | System | Place | Role | Status |
| ---: | :--- | :--- | :--- | :--- |
| 1 | Vessel hub + WIBL | Water: center-console survey boat | Signal K hub for the boat's NMEA 2000 network (Actisense W2K-2, Garmin plotters, GX2410 AIS), WIBL bathymetry logger | In service; Geekworm UPS HAT planned |
| 2 | ASV | Water: BlueBoat ASV | Autonomous scout; Airmar 300WX weather station on the BlueBoat mast (true wind under way) | Bench test bed; Airmar to order |
| 3 | Wave and current buoy | Water: moored | Off-the-shelf reference for waves and, if fitted with a profiler, currents; ground truth for [longhorizon.blue](https://longhorizon.blue) and for [lazy-buoy](https://github.com/lhzn-io/lazy-buoy)'s IMU | To choose: Sofar Spotter, Seacoast Systems, or similar |
| 4 | [lazy-buoy](https://github.com/lhzn-io/lazy-buoy) | Water: moored near shore | DIY buoy for STEM education: telemetry, marine VHF capture, on-device transcription | Rebuild on a StarBoard plate with the 100 W bifacial panel |
| 5 | Shore station | Land: visitor center closet, antennas on the building | Shore station: receives the small boats, buoys and bluff node over LoRa, marine VHF with transcription, AIS, ADS-B; LoRaWAN gateway; 5G uplink | Hardware on hand (Pi 5, Hailo-8); this document |
| 6 | Bluff point | Land: waterfront bluff edge | ATMOS 41 Gen 2 weather station; solar LoRa node that reads it and, if needed, relays the boats; DIY STEM weather station beside it | To site |
| 7 | Acoustic receiver | Water: seabed near Transport Rock | Tag detections for the MATOS and ACT telemetry networks, sponsored by Long Horizon Observatory with a dive operations partner | Partner to find |

## Links

| From | To | Medium | Carries |
| :--- | :--- | :--- | :--- |
| 1 Vessel hub | 5 Shore station (direct, or through the bluff node) | LoRa, 902.5 MHz | Boat telemetry as Signal K deltas |
| 1 Vessel hub (AIS transponder) | 5 Shore station | AIS, 161.975 and 162.025 MHz | Own-ship position, as every AIS vessel broadcasts |
| 4 [lazy-buoy](https://github.com/lhzn-io/lazy-buoy) | 5 Shore station (direct, or through the bluff node) | LoRa, 902.5 MHz | Power, GNSS, IMU and weather packets |
| 2 ASV | 5 Shore station | To choose: LoRa, Wi-Fi, LTE, or the BlueBoat base station | ASV telemetry including Airmar wind, and commands |
| 3 wave buoy | Vendor cloud | Satellite or cellular | Waves, currents if fitted; the lab reads them by API |
| 6 ATMOS 41 Gen 2 | 6 bluff node | SDI-12 cable, 5 m | Wind, gusts, rain, solar radiation, temperature, humidity, pressure, lightning |
| 6 DIY STEM station | 6 bluff node | Cable | The same quantities from low-cost sensors, for comparison |
| 6 bluff node | 5 Shore station | LoRa, 902.5 MHz, 256 m | ATMOS and DIY readings every 1 to 5 min; forwarded boat and buoy packets if relaying |
| Vessels and aircraft | 5 Shore station | Marine VHF, AIS and ADS-B receive | Traffic picture and VHF transcripts |
| 5 Shore station | Lab | 5G, VPN | All site data to the lab and [longhorizon.blue](https://longhorizon.blue) |
| 7 acoustic receiver | MATOS / ACT | Diver download | Tag detections |

## Shore Station: Physical Architecture

All compute and receivers sit indoors on wall power; only antennas are outside.

### In the closet

* Raspberry Pi 5 with the Hailo-8 (26 TOPS) HAT, on a StarBoard or HDPE plate in a ventilated enclosure or open rack shelf.
* SDRs, one per band, each at or below 2.048 MSps (a thermal limit for SDRs in enclosures): marine VHF with on-device transcription (RTLSDR-Airband, 1.024 MSps), AIS (two channels at 162 MHz), ADS-B (1090 MHz, 2.0 MSps). The spare Nooelec NESDR Smart v5 can be one of them.
* LoRa: a receiver on 902.5 MHz for the boats, buoys and bluff node, plus a LoRaWAN gateway for the on-site SenseCAP S2105 and future sensors. A gateway needs an 8-channel concentrator (SX1302 class); the single-channel RFM95W used on [lazy-buoy](https://github.com/lhzn-io/lazy-buoy) and the vessel hub cannot serve as one. A concentrator can also receive the 902.5 MHz packets if configured for that channel.
* 5G router or modem with an external antenna, VPN to the lab.
* Load about 12 to 15 W continuous; a small UPS covers short outages.

### On the building

* A short mast on the roof or wall, as high as the building allows, with the marine VHF and AIS antenna (one 156 to 162 MHz antenna into a splitter, or two antennas), the 1090 MHz ADS-B antenna, the 915 MHz LoRa antenna, and the 5G antenna. Separate the antennas vertically by at least 0.5 m.
* Low-loss coax (LMR-400 class) through a weatherproof wall entry; keep runs short, since loss at 1090 MHz and 915 MHz grows quickly with length.
* Lightning: bond the mast to the building's grounding system and fit coaxial lightning arrestors at the wall entry, bonded to the same ground.

### Reception trade-off

The closet is 256 m inland from the bluff, behind trees. ADS-B is unaffected (aircraft are high). Marine VHF, AIS and LoRa depend on antenna height and a view of the water: foliage attenuates 156 to 162 MHz and 915 MHz signals but does not block them. The RF survey (Winter plan, step 2) measures the difference before anything is built at the bluff.

## Bluff Point: Physical Architecture

Three parts on one small solar budget, with no single-board computer.

### ATMOS 41 Gen 2

* METER ATMOS 41 Gen 2, $2,305 list (2026-12-15), at the bluff edge on a mast that puts the head clear of the open-water sector (see Weather Siting).
* Measures wind speed and gusts (0 to 60 m/s, the greater of 6% or 0.3 m/s), wind direction (±5°), rain (dual tipping spoon and drop count, 0 to 1,500 mm/h), solar radiation (±5%), air temperature (±0.6 °C from −20 to 50 °C), humidity, vapor pressure, barometric pressure (±0.05 kPa at 25 °C), tilt, and lightning strike count and distance (0 to 40 km).
* Interface: SDI-12 on a 5 m cable (custom lengths to 75 m). A Modbus RS-485 model also exists; SDI-12 is the default here.
* Power: 3.6 to 15.0 V continuous; it must stay powered, and SDI-12 logic levels need 3.9 V or more. Draw is 0.3 mA asleep and 8 mA typical during a 240 ms measurement: about 0.04 Wh a day at 5 V, plus measurements.
* No subscription and no vendor cloud: the readings reach the shore station only through the bluff node.

### Bluff node: SDI-12 logger and LoRa relay

* Adafruit ESP32-S2 Feather with the RFM95W LoRa FeatherWing (parts on hand), in a small IP67 box at the mast. The EnviroDIY Mayfly logger is the alternative if the ESP32 build proves fragile.
* Reads the ATMOS over SDI-12 (1200 baud, one data line; 3.3 V to 5 V level shifting) every 1 to 5 min and sends each reading to the shore station on 902.5 MHz. Supplies the ATMOS from a regulated 5 V rail (see Bluff power).
* Relays boat and buoy packets only if the RF survey shows they cannot reach the building.
* Energy: as a logger only (radio asleep between readings), about 0.1 Wh a day with the ATMOS; as a relay too (radio always listening, about 15 mA at 3.3 V), about 1.2 Wh a day. Charge controller and 5 V converter quiescent draw add about 0.2 Wh a day.

### Bluff power: 12 V AGM and a 5 V rail

* **Panel:** 10 W, facing true south at a 60° tilt, so snow slides off and the low winter sun strikes it nearly square. December on the Sound gives roughly 2.5 kWh/m² a day on that tilt; after losses a 10 W panel yields about 15 Wh on an average day, ten times the relay-mode load. 20 W only if the site visit finds afternoon shade.
* **Battery:** 12 V 7 Ah sealed lead-acid (AGM), 84 Wh, about 40 Wh usable at 50% depth of discharge: about 30 days without sun as a relay, over 100 days as a logger. AGM accepts charge below 0 °C; LiFePO4 and Li-ion cells must not be charged below freezing, which on an exposed bluff means a heater or lost charging on the coldest days. Capacity falls 20 to 30% at −10 °C; the margin covers it.
* **Charge controller:** a small lead-acid controller with temperature compensation, a load output with low-voltage disconnect, and self-consumption under 1 mA (for example Genasun GV-5, lead-acid version; confirm the figure). Typical 10 to 20 mA controllers would use more than the whole load.
* **Fusing:** blade fuses within 150 mm of the battery positive (2 A) and on the panel lead (2 A).
* **5 V rail:** a low-quiescent buck converter (for example Pololu D36V6F5; confirm quiescent current under 1 mA) from the controller's load output feeds the ATMOS and the ESP32. The ATMOS does not run straight from the battery: an AGM under charge sits at 14.4 to 14.7 V, too close to the ATMOS 15.0 V maximum. The rail rises well faster than the ATMOS's required 1 V/ms.
* **SDI-12 data:** a bidirectional level shifter (BSS138 type) between the ESP32's 3.3 V pin and the 5 V SDI-12 line, then an SDI-12 surge protector where the cable enters the box.
* **Lightning:** mast, box ground bar, surge protector and antenna arrestor bonded to one ground rod. Wire colors come from the Gen 2 manual before anything is connected.

Build drawings, mast, foundation, loads and parts list: [bluff-build.md](bluff-build.md).

### DIY STEM weather station

* An ESP32 box built with students as part of the [lazy-buoy](https://github.com/lhzn-io/lazy-buoy) STEM program: temperature and humidity (SHT45 with a filter cap) and pressure (BMP390) in a commercial multi-plate radiation shield, a cup or 3D-printed anemometer and vane, a tipping-bucket rain gauge, and a light sensor.
* Mounted 2 to 3 m from the ATMOS on a line across the open-water sector (northeast to southwest), heads at the same height, never above the ATMOS pyranometer. It reports through the bluff node.
* Purpose: every reading has a calibrated reference beside it. The comparison is the lesson: what calibration means, where the low-cost sensors match (temperature, humidity and pressure, if the shield is good) and where they drift (wind, rain, radiation).
* Its readings are labeled as experimental and do not feed [longhorizon.blue](https://longhorizon.blue).

### ATMOS 41W: not selected

Checked against the METER product page, the 41W user manual and the 41W Wi-Fi quick start (2026-12-15):

* The 41W sends data only to ZENTRA Cloud (paid subscription), over LTE-M or NB-IoT (hourly uploads by default, more often at extra cost) or 2.4 GHz Wi-Fi (an upload after each measurement interval, 5 min at the shortest).
* Its Bluetooth (BLE 5.2) serves only METER's phone app, with an unpublished protocol; the manual documents no data protocol for its micro-USB port. It has no SDI-12 output and no way to attach a logger, so a node at the bluff cannot read it.
* Wind and gusts top out at 30 m/s, below strong nor'easters and tropical storms; it has no lightning sensor.
* Power: 6 AA NiMH on its own solar cells, rated for "3+ years with an unobstructed view of the sun", and it needs no added electronics. Against that: data reaches the site only through the vendor cloud, at best 5 min after measurement, at $2,620 list plus the subscription.

### Airmar 300WX: assigned to the ASV, not the bluff

The Airmar 300WX ($1,850 from Blue Robotics) combines ultrasonic wind (1.5 kt RMS at 20 kt; 2.5° RMS), air temperature (±1.1 °C), pressure (±1 hPa), GNSS, a 3-axis compass, and pitch and roll, so it reports true wind on a moving platform. It draws under 0.66 W continuous at 12 V (about 16 Wh a day), roughly 400 times the ATMOS standby power, and has no humidity, rain or radiation sensor. On a fixed mast its motion features are unused; on the BlueBoat it mounts on the accessory mast, reads through the BlueOS extension, and runs on the boat's battery.

## Weather Siting (ATMOS 41 Gen 2)

The ATMOS combines wind (sonic), rain, solar radiation, air temperature, humidity, pressure and lightning in one head. Exposure matters for some of these and not for others:

| Quantity | Sensitive to trees and bluffs | Why |
| :--- | :--- | :--- |
| Wind speed and direction | Yes | Shelter lowers speed and adds turbulence. WMO siting keeps obstacles about 10 times their height away from an anemometer; METER's minimum is 3 times |
| Rain | Yes | Canopy and wind eddies change the catch |
| Solar radiation | Yes | Any shade in the sun's path |
| Air temperature, humidity, pressure | Little | Shielded measurements; pressure is unaffected |

Decision rule: the station is for over-water conditions, so the open-water sector (roughly south through southeast from the bluff) must be unobstructed. Trees to the north and west spoil only the land-breeze sector; readings from those directions are flagged rather than avoided.

Installation (METER): pole 31.8 to 50.8 mm (1.25 to 2.0 in) diameter, level within 4.5°, the engraved N toward true north, head 2 m above ground or higher as needed. METER advises against rooftops, so the building mast carries antennas only.

Placement, in order of preference:

1. **Mast at the bluff edge**, the head above the bluff and clear of the open-water sector.
2. **An existing structure over the water**, such as a pier, a piling or a channel marker, if one is within reach and its owner agrees.
3. **The intertidal zone below the bluffs**, only after permits and not in winter. Then:
   * Mount on bedrock: a 316 stainless or hot-dip galvanized pole set in holes drilled into the rock with marine-grade chemical anchors, or a base plate on four chemical anchors. Weighted bases move under waves and ice.
   * Keep the sensor head above the record storm tide plus wave run-up; take the record from the NOAA Kings Point and Bridgeport tide stations.
   * Expect shore ice in Long Island Sound winters to load the pole.
   * Run any cable up the bluff in conduit; the ATMOS cable reaches 75 m at most, so the bluff node goes with it.
   * Avoid mixing stainless and aluminum without isolation (galvanic corrosion in salt spray).

## Permissions

* Westchester County Parks, which runs the sanctuary: the closet, building access, wall power, the antenna mast on the building, and the bluff masts. The sanctuary protects nesting birds, including ospreys; expect seasonal limits on work near nests.
* Below mean high water (the intertidal zone): state land. Structures there need New York State tidal wetland review (NYSDEC Region 3) and likely a U.S. Army Corps of Engineers permit. Confirm with both before designing anything in the intertidal zone.

## Winter 2026-27 Plan: Shore Side First

1. **Site visit** with County Parks: the closet, a mast position on the building, the bluff-edge mast position, tree heights and distances in the open-water sector, and 5G signal at the closet.
2. **RF survey, building versus bluff:** over the same hours, log AIS message counts, marine VHF signal levels, and LoRa reception from [lazy-buoy](https://github.com/lhzn-io/lazy-buoy) or the vessel hub with a portable SDR and antenna on a pole at the building mast position and at the bluff edge. This decides whether the bluff node also relays.
3. **Bench build** at the lab: the shore station (Pi 5 and Hailo-8, three SDRs, the LoRa receiver or gateway, the 5G router; measure its power draw), and the bluff node reading an ATMOS 41 Gen 2 over SDI-12 and reaching the shore station over LoRa (measure the node's average current).
4. **Install** the shore station in the closet with the building mast.
5. **Bluff point:** the ATMOS 41 Gen 2 and bluff node on the mast; the DIY STEM station beside it once students have built it.
6. **Water side:** the rebuilt [lazy-buoy](https://github.com/lhzn-io/lazy-buoy) (StarBoard plate, 100 W bifacial panel) as the first water-side system reporting to the shore station.

## Open Questions

* ATMOS 41 Gen 2 average current with wind sampled every 3 s between SDI-12 reads: check the Gen 2 integrator guide, then measure on the bench.
* Bluff node board: ESP32-S2 Feather (on hand; SDI-12 library support on ESP32 to confirm) or EnviroDIY Mayfly.
* DIY STEM station sensor list and anemometer design; who builds it with the students.
* Microphone and camera AI, from the original base-station plan: it needs a view of the waterfront, which the closet lacks. Drop it, or add a camera at the bluff later, which would need more than the node's power budget.
* Mast on the visitor center: roof or wall, and its allowed height.
* ASV radio to shore, and the Airmar's path from BlueOS into that link.
* Wave buoy model and whether it carries a current profiler.
* Acoustic receiver: dive operations partner, mooring, and enrollment with MATOS and ACT.
