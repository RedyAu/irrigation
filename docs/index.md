# FodorHOME Necessary Water for Irrigation

This site hosts necessary irrigation values that our watering system follows. [About](https://github.com/redyau/irrigation)

Last updated: ✅ `2026-12-03T03:45:29.636502`

---

## Weekly values

| Date | Temperature | Water needed | Rainfall | Watering needed |
|-----|-----|-----|-----|-----|
| 2026-11-26 | 1.900 °C | 1.815 mm | 12.60 mm | -1.401 mm |
| 2026-11-27 | 3.400 °C | 1.691 mm | 1.700 mm | -0.001398 mm |
| 2026-11-28 | 2.900 °C | 1.728 mm | 0.000 mm | 1.728 mm |
| 2026-11-29 | 1.200 °C | 1.887 mm | 0.000 mm | 1.887 mm |
| 2026-11-30 | -0.2000 °C | 2.055 mm | 0.000 mm | 2.055 mm |
| 2026-12-01 | -0.2000 °C | 2.055 mm | 0.000 mm | 2.055 mm |
| 2026-12-02 | -2.500 °C | 2.404 mm | 0.000 mm | 2.404 mm |


Over the last week: `14.30 mm` rainfall, `0.9286 °C` average daily maximal temperature.

Total amount of water needed: `13.63 mm`

### [Watering needed over the last week](lastweek.txt) - `0.000 mm`

---

## Today's values

Today's forecast: `0.000 mm` rainfall, `-0.1000 °C` maximum temperature.

Total amount of water needed: `2.042 mm`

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
