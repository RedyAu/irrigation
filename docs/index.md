# FodorHOME Necessary Water for Irrigation

This site hosts necessary irrigation values that our watering system follows. [About](https://github.com/redyau/irrigation)

Last updated: ✅ `2026-12-10T19:38:05.550638`

---

## Weekly values

| Date | Temperature | Water needed | Rainfall | Watering needed |
|-----|-----|-----|-----|-----|
| 2026-12-03 | -4.200 °C | 2.720 mm | 0.000 mm | 2.720 mm |
| 2026-12-04 | -0.3000 °C | 2.068 mm | 0.000 mm | 2.068 mm |
| 2026-12-05 | -0.1000 °C | 2.042 mm | 0.000 mm | 2.042 mm |
| 2026-12-06 | 2.100 °C | 1.796 mm | 0.000 mm | 1.796 mm |
| 2026-12-07 | 0.7000 °C | 1.943 mm | 0.000 mm | 1.943 mm |
| 2026-12-08 | 1.600 °C | 1.845 mm | 0.000 mm | 1.845 mm |
| 2026-12-09 | 4.300 °C | 1.635 mm | 3.400 mm | -1.605 mm |


Over the last week: `3.400 mm` rainfall, `0.5857 °C` average daily maximal temperature.

Total amount of water needed: `14.05 mm`

### [Watering needed over the last week](lastweek.txt) - `0.000 mm`

---

## Today's values

Today's forecast: `0.9400 mm` rainfall, `5.600 °C` maximum temperature.

Total amount of water needed: `1.578 mm`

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
