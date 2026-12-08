# STIRB Rocket Boiler · Heating Test 002

**5 December 2026 · Serbia** | [Water temperature measurements (CSV)](Test-002.csv)

The system contained 263 L of water. The initial water temperature was 14 °C. At 17:05 the upper reading was 76 °C and the lower reading was 75 °C. The reported fuel consumption was 10.5 kg of dry beech.

## Test conditions

The bricks were frozen and the aggregate around the firebox was damp. A short preliminary burn did little to dry the materials. The masonry and insulation were unfinished. The frozen chunks shown separately at the start of the video were not used.

## Recorded water temperatures

Times are local (CET). Ignition was at 15:12 CET, as confirmed by the operator. The initial bulk water temperature was taken as 14 °C. Separate top and bottom readings begin at 15:23.

| Time | Top (°C) | Bottom (°C) |
|---|---:|---:|
| 15:23 | 21 | 17 |
| 15:33 | 22 | 21 |
| 15:43 | 30 | 25 |
| 15:53 | 35 | 30 |
| 16:03 | 42 | 37 |
| 16:13 | 50 | 44 |
| 16:23 | 57 | 51 |
| ~16:35 | 63 | 59 |
| 16:45 | 71 | 66 |
| 16:55 | 76 | 72 |
| 17:05 | 76 | 75 |

The table and CSV reproduce the readings entered in the video editing script (STIRB_Test_002_VSE.py), including the final V5 corrections to the lower readings at 16:55 and 17:05. The time near 16:35 is approximate. The CSV identifies the corresponding phone clips. These are transcribed readings, not a continuous sensor log.

## Comparison with [Test 001](https://www.youtube.com/watch?v=h9uEH_4qo1k)

| Quantity | Test 001 | Test 002 |
|---|---:|---:|
| Water volume (L) | 263 | 263 |
| Initial temperature (°C) | 13 | 14 |
| Final temperature used for calculation (°C) | 50 | 75.5 |
| Temperature rise (K) | 37 | 61.5 |
| Beech consumed (kg) | 9.5 | 10.5 |
| Estimated water energy gain (kWh) | 11.31 | 18.81 |
| Estimated water energy gain per kg of fuel (kWh/kg) | 1.19 | 1.79 |

The estimated water energy gain per kilogram of fuel increased by about 50%. Conditions differed between runs, so the comparison cannot isolate the effect of insulation.

## Calculation and limits

The estimated final mean for Test 002 is (76 + 75) / 2 = 75.5 °C. Two readings may not represent the entire water volume. Assuming 1 kg/L and a specific heat capacity of 4.186 kJ/(kg·K), the estimated net energy gain is

    Q = 263 × 4.186 × (75.5 − 14) / 3600 = 18.81 kWh

At an assumed lower heating value of 4.1 kWh/kg, the fraction of fuel energy stored in water is about 43.7% for Test 002 and 29.0% for Test 001. The fuel heating value was not verified. These estimates exclude heat stored in steel and masonry, heat losses and subsequent heat recovery.

## Average net heating power

From ignition at 15:12 to the final reading at 17:05, 113 minutes elapsed (1 h 53 min).

    P = 18.80735 kWh / (113 / 60 h) = 9.99 kW

The water gained energy at an average net rate of approximately 10.0 kW over this interval. This is an estimate based on the change in stored water energy, not a measurement of peak output or combustion power.
