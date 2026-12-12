# FodorHOME Necessary Water for Irrigation

This site hosts necessary irrigation values that our watering system follows. [About](https://github.com/redyau/irrigation)

Last updated: ✅ `2026-12-12T19:37:43.888368`

---

## Weekly values

| Date | Temperature | Water needed | Rainfall | Watering needed |
|-----|-----|-----|-----|-----|
| 2026-12-05 | -0.1000 °C | 2.042 mm | 0.000 mm | 2.042 mm |
| 2026-12-06 | 2.100 °C | 1.796 mm | 0.000 mm | 1.796 mm |
| 2026-12-07 | 0.7000 °C | 1.943 mm | 0.000 mm | 1.943 mm |
| 2026-12-08 | 1.600 °C | 1.845 mm | 0.000 mm | 1.845 mm |
| 2026-12-09 | 4.300 °C | 1.635 mm | 3.700 mm | -0.6259 mm |
| 2026-12-10 | 7.400 °C | 1.548 mm | 3.100 mm | -0.7055 mm |
| 2026-12-11 | 9.200 °C | 1.573 mm | 3.800 mm | -2.024 mm |


Over the last week: `10.60 mm` rainfall, `3.600 °C` average daily maximal temperature.

Total amount of water needed: `12.38 mm`

### [Watering needed over the last week](lastweek.txt) - `0.000 mm`

---

## Today's values

Today's forecast: `0.01000 mm` rainfall, `4.600 °C` maximum temperature.

Total amount of water needed: `1.619 mm`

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
