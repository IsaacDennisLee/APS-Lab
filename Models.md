# Reading the simulations

[Open APS Lab](https://isaacdennislee.github.io/APS-Lab/) · [Return to the guide](README.md)

## Quantities and comparisons

- **Water content θ** is the volume of water per volume of soil, measured in m³/m³. A change of 0.01 corresponds to one percentage point of volumetric water content.
- **Storage** is the equivalent depth of water in the profile, in millimetres. Cumulative fluxes start at hour zero. Read the selected time before comparing curves.
- **Δ** means the selected treatment minus its reference. A gap in a record is missing data, not a zero flux.
- **Balance residual** checks internal bookkeeping. A small residual does not demonstrate that a simulated response matches observations.

## Experiments

The animated cross section uses hourly model output. Blue arrows show water movement, green arrows show plant uptake or vapour loss and orange arrows show salt transport. Arrows are schematic. For the slope, the diagram reports local fluxes at the selected position, while the chart reports slope averages for cumulative fluxes. For Richards infiltration, the displayed boundary rates come from differences between consecutive hourly totals. The chart and CSV retain cumulative fluxes.

| Model | Reference or boundary | Interpretation |
|---|---|---|
| Vegetated soil | Leaf area index set to zero with the same soil | The reference removes canopy effects and plant uptake together. |
| Slope bypass | Zero bypass | Flux totals are slope averages. Water content and suction refer to the chosen position. The bypass fraction is prescribed. It cannot predict crack formation. |
| Landfill cover | Zero lateral diversion | Three layers of 20, 15 and 25 cm. The simplified routing does not resolve capillary breakthrough. |
| Salinity | Suppression of root uptake by suction and osmotic stress disabled | Salt mixes within each of three layers. Dispersion is omitted. |
| Richards infiltration | Specified pressure head at the top and free drainage below | A 60 cm column without crop uptake. Initial pressure head must not exceed the upper boundary head. |

When exporting, keep a record of parameter values alongside the CSV. The hourly series includes the initial state.

## SWAP archive

The Hupselbrook monthly series and Ruurlo daily series have different periods, soils, crops and boundaries. Totals exclude the initial state. The samples illustrate within-site contrasts. They do not isolate causal differences between sites.

The Andelst storm comparison holds the event total at 33.003 mm. Enabling macropores also changes initial storage. Across the full example, simulated groundwater levels differed from the distribution reference by up to 81.68 cm. Treat the storm comparisons as exploratory.

Texel treatments differ in both salt inputs and irrigation. The concentration units in the input template and output header disagree. Treat concentration series as raw model values until their units are resolved.

The prediction example uses simulated Ruurlo data from 1980–1983 for training and 1984 for evaluation. It uses prior simulated states at every step. Validation against independent field observations remains necessary.
