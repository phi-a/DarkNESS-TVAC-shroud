# Shroud steady-state power budget

**Concept to draw.** Carry forward four flat panels, a common cold spreader, and a cold link with a high-conductance cold mode and a low-conductance warm mode. Model a switchable link first. A fixed strap is simpler if the cooler's allowable warm-head mode and its lift curve show both endpoints fit the budget. Both options keep the cryocooler mechanically attached. The Rev A normal range is 140 K through 343.15 K in the defined laboratory configuration. Endpoint capacity and regulation await verification. Size at 353.15 K for headroom. All cases below are illustrative steady holds.

## Heat balance for four walls

Use the original outside dimensions only to estimate the four chamber-facing sides: `A = 4 × 0.4114 × 0.254 = 0.41798 m²`. Assume isothermal walls at T, an isothermal chamber at Tc = 293.15 K, and an illustrative loaded head temperature Th = 100 K. Take heat leaving the wall as positive. At equilibrium, required wall heater power equals the sum of these signed flows:

| Heat path | Reproducible model (W, temperatures in K) |
| --- | --- |
| Outer faces to chamber | Qrad = εeff × 5.670374419e−8 × A × (T⁴ − Tc⁴). εeff includes enclosure and view effects. |
| Supports and wiring to chamber | Qsupports = 0.05 × (T − Tc), using an assumed combined conductance in W/K. |
| Other loads | Qother = −5 W cold, +5 W hot as sensitivity allowances for inner-face exchange with the payload and openings, residual gas and unmodeled paths. Actual signs and magnitudes depend on the configuration. |
| Cold link | Qlink = G × (T − Th). G is the effective end-to-end conductance including contacts, averaged over the temperature interval. |

| Hold case (εeff = 0.10) | Outer radiation | Supports/wiring | Other | Cold link | Required heater power, total |
| --- | ---: | ---: | ---: | ---: | ---: |
| 140 K, G = 0.80 W/K | −16.6 W | −7.7 W | −5.0 W | +32.0 W | **2.7 W** |
| 343.15 K normal maximum, G = 0.05 W/K | +15.4 W | +2.5 W | +5.0 W | +12.2 W | **35.0 W** |
| 353.15 K sizing, G = 0.80 W/K | +19.4 W | +3.0 W | +5.0 W | +202.5 W | **229.9 W** |
| 353.15 K sizing, G = 0.05 W/K | +19.4 W | +3.0 W | +5.0 W | +12.7 W | **40.0 W** |

Totals use unrounded values. Varying εeff alone from 0.05 to 0.30 changes cold radiative gain from 8.3 to 49.8 W and hot radiative loss from 9.7 to 58.1 W. The effective emissivities, conductances and temperatures of the chamber and loaded head are scenario inputs. This balance predicts neither heater transients nor spatial uniformity. [NIST Stefan–Boltzmann constant](https://physics.nist.gov/cgi-bin/cuu/Value?sigma)

**Cold feasibility.** At 140 K the example gains 29.25 W before heater trim. A head at 100 K needs at least 29.25 W of available lift after other head loads, and a link of at least 29.25/(140 − 100) = 0.73 W/K. Equality leaves zero trim. The table's 0.80 W/K case needs 32 W of net lift at 100 K. Check the two conditions at the *same loaded head temperature* on the cooler map. A no-load minimum temperature cannot establish either condition.

**Warm feasibility.** At 353.15 K the non-link loss is 27.36 W. With 120 W actually deliverable to the walls, at most 92.64 W remains for the link before control margin, so G ≤ 92.64/(353.15 − 100) = 0.366 W/K. Even an ideal 180 W gives only 0.603 W/K, below the cold case's 0.73 W/K minimum. This rules out a single constant G **for these boundary conditions**. Recalculate if the head warms, the conductance changes with temperature, or the available power changes. Turning the cooler off does not open the thermal path.

## Panels, control and protection

- **Mechanical concept.** Give the four panels thermally conductive corner joints. Sketch overlapping edges or a baffle where a seam would give the payload a direct view of the chamber. Model open ends and other sightlines explicitly. Compare a low-emittance outer face to reduce chamber exchange with a higher-emittance inner face to couple the payload to the wall temperature. Include the resulting payload load and corner temperature gradients in a four-wall model. [NASA thermal-control guidance](https://www.nasa.gov/smallsat-institute/sst-soa/thermal-control/)
- **Two-zone option.** Bring out a heater lead pair per wall. Series-connect opposite walls into two independently commanded pairs on one Rigol DP832A, using CH1 and CH2. Each channel is rated 30 V and 3 A, hence at most 90 W per pair or 180 W total under ideal matching. A series pair shares current, and its higher-resistance wall dissipates more power. Check each wall reference against the Rev A ±2 K band throughout the common 30-minute hold with a transient model. If paired control misses the criterion, provide four independently current-limited drives or four controlled branches with a verified shared power budget. [Rigol DP800 data sheet, p. 4](https://www.rigol.com/dam/global/downloads/brochures/en/data-sheet/dc-powers/DP800_DataSheet_EN.pdf#page=4)
- **Electrical check.** For pair resistance R at the trace temperature, ideal channel power is capped at `min(30²/R, 3²×R)`. For example, an assumed hot R = 15 Ω per pair gives 60 W per channel, or 120 W total. If the cold pair has half that resistance, a 30 V step requests 4 A. A 3 A current limit instead delivers 22.5 V and 67.5 W per pair. These are sensitivity examples. Size the driver, leads and feedthroughs against minimum credible cold resistance with foil and etch tolerances, contact drops and actual current-limit behavior. Check instantaneous current for any pulsed drive. Use foil-specific resistivity versus temperature for sizing. [NIST copper properties](https://doi.org/10.6028/NIST.MONO.177)
- **Independent cutoff.** Draw a wall-mounted thermal fuse or cutoff that interrupts heater power independently of the RTD readout, software and normal drive. In the series-pair option, a cutoff on either wall could open the pair if a drive sticks on. A conventional branch fuse responds to excess current. Overheating can occur at normal current. Allowable fault temperature, trip band, mounting site, DC interruption rating and cryogenic-vacuum suitability are open. Evaluate normal hot spots, sensor lag and component temperature limits before choosing the trip band.

## Proposed RTD layout and readout

Rev A calls for eight calibrated RTD locations per wall, or 32 measurement points. Designate one location on each wall as its reference for regulation. At the front and rear stations, place three across each wall (top, middle, bottom). At mid-length, place two toward opposite seams. On horizontal panels use near-edge, center and far-edge bands across the width. Adjust the sketch to sample the cold-link attachment, the far end and seam gradients. The 3/2/3 pattern is a layout option. Check measurement uncertainty against the regulation band. Report spatial spread as characterization.

For two-zone control, test a mean of representative readings from both walls in each pair as feedback. Record all 32 individually so a pair average cannot hide a hot wall in the test data. Four-zone trim would instead use one feedback value per wall. Size the readout for 32 sensors. Direct wiring would use 64, 96 or 128 signal conductors for two-, three- or four-wire RTDs, respectively, before shields or spares. Compare feedthrough capacity, lead error and harness heat leak with multiplexed alternatives. The independent thermal cutoff has its own trip path.

## Evidence that would change the choice

Use the cooler's lift curve, allowed warm-head temperature, strap geometry and joint conductance estimates to solve the two endpoint balances. A fixed link becomes attractive if it passes both with margin. Use the chamber and payload geometry, finish data, estimated support and harness conductances, and payload dissipation to replace the radiation and parasitic assumptions. Use foil resistance bounds, actual drive mode, channel allocation and losses to establish deliverable power for each zone. Compare a four-node wall model with paired and independent drive against the agreed temperature tolerances before choosing the zone count or routing copper. These analyses can proceed from drawings and vendor data.
