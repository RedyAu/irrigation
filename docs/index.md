# FodorHOME Necessary Water for Irrigation

This site hosts necessary irrigation values that our watering system follows. [About](https://github.com/redyau/irrigation)

Last updated: ✅ `2026-12-07T14:54:45.213517`

---

## Weekly values

| Date | Temperature | Water needed | Rainfall | Watering needed |
|-----|-----|-----|-----|-----|
| 2026-11-30 | -0.2000 °C | 2.055 mm | 0.000 mm | 2.055 mm |
| 2026-12-01 | -0.2000 °C | 2.055 mm | 0.000 mm | 2.055 mm |
| 2026-12-02 | -2.500 °C | 2.404 mm | 0.000 mm | 2.404 mm |
| 2026-12-03 | -4.200 °C | 2.720 mm | 0.000 mm | 2.720 mm |
| 2026-12-04 | -0.3000 °C | 2.068 mm | 0.000 mm | 2.068 mm |
| 2026-12-05 | -0.1000 °C | 2.042 mm | 0.000 mm | 2.042 mm |
| 2026-12-06 | 2.100 °C | 1.796 mm | 0.000 mm | 1.796 mm |


Over the last week: `0.000 mm` rainfall, `-0.7714 °C` average daily maximal temperature.

Total amount of water needed: `15.14 mm`

### [Watering needed over the last week](lastweek.txt) - `0.000 mm`

---

## Today's values

Today's forecast: `0.01000 mm` rainfall, `0.6000 °C` maximum temperature.

Total amount of water needed: `1.955 mm`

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
