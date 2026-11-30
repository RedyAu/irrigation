# FodorHOME Necessary Water for Irrigation

This site hosts necessary irrigation values that our watering system follows. [About](https://github.com/redyau/irrigation)

Last updated: ✅ `2026-11-30T15:04:42.961294`

---

## Weekly values

| Date | Temperature | Water needed | Rainfall | Watering needed |
|-----|-----|-----|-----|-----|
| 2026-11-23 | 6.200 °C | 1.562 mm | 0.000 mm | 1.562 mm |
| 2026-11-24 | 4.300 °C | 1.635 mm | 0.000 mm | 1.635 mm |
| 2026-11-25 | 1.000 °C | 1.909 mm | 0.4000 mm | 1.509 mm |
| 2026-11-26 | 1.900 °C | 1.815 mm | 12.60 mm | -2.451 mm |
| 2026-11-27 | 3.400 °C | 1.691 mm | 1.700 mm | -0.002795 mm |
| 2026-11-28 | 2.900 °C | 1.728 mm | 0.000 mm | 1.728 mm |
| 2026-11-29 | -0.2000 °C | 2.055 mm | 0.000 mm | 2.055 mm |


Over the last week: `14.70 mm` rainfall, `2.786 °C` average daily maximal temperature.

Total amount of water needed: `12.39 mm`

### [Watering needed over the last week](lastweek.txt) - `0.000 mm`

---

## Today's values

Today's forecast: `0.02000 mm` rainfall, `1.400 °C` maximum temperature.

Total amount of water needed: `1.865 mm`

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
