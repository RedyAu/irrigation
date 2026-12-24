# FodorHOME Necessary Water for Irrigation

This site hosts necessary irrigation values that our watering system follows. [About](https://github.com/redyau/irrigation)

Last updated: ✅ `2026-12-24T11:44:39.782450`

---

## Weekly values

| Date | Temperature | Water needed | Rainfall | Watering needed |
|-----|-----|-----|-----|-----|
| 2026-12-17 | 4.700 °C | 1.614 mm | 0.000 mm | 1.614 mm |
| 2026-12-18 | 9.800 °C | 1.594 mm | 0.000 mm | 1.594 mm |
| 2026-12-19 | 10.40 °C | 1.621 mm | 0.1000 mm | 1.521 mm |
| 2026-12-20 | 13.00 °C | 1.810 mm | 0.6000 mm | 1.210 mm |
| 2026-12-21 | 12.60 °C | 1.774 mm | 12.20 mm | -3.160 mm |
| 2026-12-22 | 9.300 °C | 1.576 mm | 1.500 mm | 0.07643 mm |
| 2026-12-23 | 9.100 °C | 1.571 mm | 1.500 mm | 0.07051 mm |


Over the last week: `15.90 mm` rainfall, `9.843 °C` average daily maximal temperature.

Total amount of water needed: `11.56 mm`

### [Watering needed over the last week](lastweek.txt) - `0.000 mm`

---

## Today's values

Today's forecast: `2.900 mm` rainfall, `7.400 °C` maximum temperature.

Total amount of water needed: `1.548 mm`

### [Watering needed today](today.txt) - `0.000 mm`

Values update every day around midnight.

---

## Config:

| Variable | Value |
|-----|-----|
| squareFactor | `0.0086` |
| linearFactor | `-0.1286` |
| offset | `2.0286` |
| minimumTemperatureForIrrigation | `15.0` |
| inhibitNegativeFactor | `1.1` |

Water needed = `(squareFactor * temperature^2) + (linearFactor * temperature) + offset` - Calcualted for each day separately.

[Edit config](https://github.com/RedyAu/irrigation/edit/main/config.json)
