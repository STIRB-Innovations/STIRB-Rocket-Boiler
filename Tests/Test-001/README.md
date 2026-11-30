# STIRB Rocket Boiler — Test 001

**29 November 2026 | Bojan Štirb | Preliminary experimental record**

## Objective
Assess water heating in the experimental four-channel spiral heat-recovery prototype. This is not a certification or comparative efficiency test.

## Setup and results

| Parameter | Value |
|---|---|
| Test period | 14:40–17:20 (160 min, local time) |
| Ambient | 0–2 °C |
| Water inventory | Approx. 263 L (200 L tank + 63 L boiler, excluding connecting pipes) |
| Circulation | 6 L in 24 s; approx. 15 L/min |
| Initial return / supply | 13 / 18 °C |
| First supply reading of 50 °C | 16:50 (130 min) |
| Both water readings 50 °C | 17:00 and 17:10; reported maintained until 17:20 |
| Fuel | Beech seasoned for two years; moisture not measured |
| Fuel stock | 15 kg initial; 8.4 kg at 16:10; 5.95 kg remaining at end |
| Fuel removed from stock | 9.05 kg by subtraction; earlier rounded report 9.5 kg conflicts |
| Insulation / external chimney | Neither present during this outdoor experiment |

## Energy assessment
Assuming 263 kg of water and a uniform increase of 37 K, Q = 263 × 4.186 × 37 / 3600 ≈ 11.32 kWh. The initial supply was 18 °C, so the initial bulk temperature is uncertain. Average estimated net storage rate: 5.22 kW over 130 min and 4.24 kW over 160 min. At an assumed fuel lower heating value of 4 kWh/kg and 9.05 kg fuel removed, input is 36.2 kWh; the estimated stored-water fraction is 31.3%. With 9.5 kg it would be 29.8%. Neither is a measured boiler efficiency. Remaining fuel/char, metal heat storage, external losses and exhaust energy were not quantified.

## Observations and limitations
Watery condensation without reported odor or stickiness appeared initially and ceased as the system warmed. No visible smoke was reported; this does not establish low emissions. Recorded exhaust readings were 38–67 °C, but sensor placement and calibration are unverified. Surface temperatures cannot establish flow distribution through the four channels. The supply/return readings were taken at the tank and should not be integrated as boiler output. Missing and uncertain readings are preserved in the CSV; the 17:20 water readings are reported retrospectively. Return readings at 16:10 and 16:20 need verification. Thermal footage is qualitative unless calibrated.

## Next test
Before further firing or connection to a building, obtain competent safety review of the flue, pressure and overheating protection, venting and heat removal on pump failure. Measure fuel moisture, actual flow and paired boiler inlet/outlet temperatures, gas temperature with a suitable probe, CO/O₂, residual fuel and cooling losses. Repeat under controlled conditions with insulation and a reference design.

## Files
- [Technical report (PDF)](Test-report.pdf)
- [Transcribed measurements (CSV)](Measurements.csv)
- [Water and exhaust temperature chart](Temperature-chart.png)
- [Boiler temperature chart](Boiler-temperature-chart.png)

![Temperature chart](Temperature-chart.png)

[Watch the test video](https://www.youtube.com/watch?v=h9uEH_4qo1k)

## Provenance
Based on the author's handwritten measurement transcription in STIRB_Test_001_Izvestaj.docx and the matching table in STIRB_AutoMontaza_V5.py. This is a preliminary transcription, not independently validated raw sensor data. Original photos are not included in this package. Blank CSV values mean missing; question marks indicate uncertain transcription. Charts omit uncertain values rather than inventing them.
