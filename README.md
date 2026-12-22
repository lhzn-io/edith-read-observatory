# Edith G. Read Coastal Observatory

A small coastal observatory planned for the Edith Read Wildlife Sanctuary waterfront in Rye, NY, on Long Island Sound: seven systems on land, on the water and on the seabed, reporting to one shore station. A project of Long Horizon Observatory.

**Status:** design draft, December 2026. Nothing is installed; every installation depends on Westchester County Parks approval.

![Cross-section from land to Long Island Sound with the seven systems and their radio links](docs/src/figures/cross-section.svg)

## Systems

1. **Vessel hub + WIBL** on a center-console survey boat: Signal K hub and bathymetry logger.
2. **ASV** (BlueBoat) with an Airmar 300WX weather station.
3. **Wave and current buoy**, off the shelf.
4. **[lazy-buoy](https://github.com/lhzn-io/lazy-buoy)**, a DIY buoy for STEM education.
5. **Shore station** in the visitor center: LoRa, marine VHF, AIS and ADS-B receivers, a LoRaWAN gateway and a 5G uplink.
6. **Bluff point:** a METER ATMOS 41 Gen 2 weather station, a solar LoRa node that reads it, and a DIY weather station students build beside it.
7. **Acoustic receiver** near Transport Rock for the MATOS and ACT tag networks.

## Documents

* [Architecture](docs/src/architecture.md): systems, links, the shore station, the bluff point, weather siting, permissions, the winter plan and open questions.
* [Bluff point build](docs/src/bluff-build.md): plan and elevation drawings, foundation options, wind loads, enclosure and wiring, energy budget, parts list and install sequence.

## License

Documents and drawings: [CC BY 4.0](LICENSE). The drawings embed a subset of Josefin Sans, renamed "LHO Plate", under the [SIL Open Font License 1.1](docs/src/figures/OFL-JosefinSans.txt).
