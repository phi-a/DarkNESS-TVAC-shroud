# DarkNESS TVAC shroud

The shroud provides a temperature-controlled surface around the DarkNESS CubeSat during thermal-vacuum (TVAC) testing. A laboratory cryocooler supplies cooling without liquid nitrogen. Wall heaters add heat.

The rebuild aims to reproduce this thermal function. Panel geometry and fabrication remain design choices. One option is to join flat panels with thermally conductive corner joints. Changing how heat flows through the corners can affect temperature uniformity across the walls.

## Rev A design baseline

- **R1 — Chamber fit.** The assembled shroud shall fit within the chamber's 12 × 12 × 20 in internal envelope (width × height × depth). Rounded corners are acceptable.
- **R2 — Wall regulation.** In the defined laboratory TVAC configuration, the shroud shall hold each wall's designated reference RTD within ±2 K of any commanded setpoint from 140 K through 343.15 K, inclusive, for 30 continuous minutes after stabilization.
- **R3 — Temperature sensing.** The shroud shall provide calibrated resistance temperature detector (RTD) measurements at eight locations distributed across each of its four wall surfaces.
- **R4 — Overtemperature protection.** An independent hardware thermal cutoff shall interrupt heater power at the specified overtemperature trip point even while normal control commands heat.
- **R5 — Test-article fit.** The shroud shall accommodate the DarkNESS CubeSat test article in its installed test configuration.
- **R6 — Cold-head interface.** The shroud shall provide a conductive thermal path to the external laboratory cryocooler's cold head through the interface defined by the mating drawing.

The ±2 K band and 30-minute hold are Rev A engineering judgments. The normal range applies with the specified chamber pressure, loaded cold-head conditions and test-article configuration. Use 353.15 K only for hot-end sizing headroom. The 32 sensing locations support either paired or individual wall control. See the [steady-state power budget and proposed sensor layout](power-budget.md).

**Verification.** Check chamber fit, installed article fit and cold-head mating geometry against drawings, then by trial fit when hardware is available. Check the sensor map and calibration records for all 32 channels. Designate one reference RTD per wall before the run. At both endpoints and representative intermediate setpoints, log all four reference readings for the same uninterrupted 30-minute hold after settling. Record chamber pressure, loaded head temperature and article configuration and dissipation. Use the other readings to characterize spatial spread. Verify the hardware trip independently by observing heater current cease while the normal controller still requests heat.

## Original design and components

Phoenix and a collaborating scientist designed the original shroud. Two identical formed aluminum heater panels make four walls. The original shroud's approximate outside dimensions were 411.4 × 254 × 254 mm (length × width × height).

- Each wall has a copper resistive heater with its own pair of power leads.
- Rigol DP832A supplies powered the original heaters. CH1 and CH2 are each rated for up to 30 V and 3 A. The original channel assignments and test settings are unknown. [Rigol DP800 data sheet, p. 4](https://www.rigol.com/dam/global/downloads/brochures/en/data-sheet/dc-powers/DP800_DataSheet_EN.pdf#page=4)
- Resistance temperature detectors (RTDs) sense temperature along the walls. The readout circuit is unverified.
- A thermal cutoff disconnects heater power independently of normal control. Its placement and wiring are unverified.
- An external laboratory cryocooler removes heat from the shroud.

The exact flat pattern, bend geometry and routing across the bends remain unverified. An aluminum insulated metal substrate (IMS) is a candidate for the rebuild. The original dielectric and layer stack remain unverified.

## Inputs to close the design

- Obtain the installed article and fixture envelope, cold-head mating drawing, and cooler lift available at the loaded head temperature. Define chamber pressure and payload heat load for the reference test.
- Confirm heater supply and channel allocation. Check endpoint capacity with the power budget and readout uncertainty against the ±2 K regulation band.
- Set the fuse trip band from the lowest qualified upper temperature limit among the protected parts. Allow for device tolerance, mounting gradients and thermal lag. Confirm normal operating margin, DC interruption rating and cryogenic-vacuum suitability.

Drafting guidance from the [NASA Systems Engineering Handbook, Appendix C](https://www.nasa.gov/reference/system-engineering-handbook-appendix/) and [Ivy Hooks, *Writing Good Requirements*](https://doi.org/10.1002/j.2334-5837.1994.tb01834.x).
