# FodorHOME Necessary Water for Irrigation

This site hosts necessary irrigation values that our watering system follows. [About](https://github.com/redyau/irrigation)

Last updated: ✅ `2026-12-28T12:59:08.976981`

---

## Weekly values

| Date | Temperature | Water needed | Rainfall | Watering needed |
|-----|-----|-----|-----|-----|
| 2026-12-21 | 12.60 °C | 1.774 mm | 12.20 mm | -1.354 mm |
| 2026-12-22 | 9.300 °C | 1.576 mm | 1.500 mm | 0.07643 mm |
| 2026-12-23 | 9.100 °C | 1.571 mm | 0.000 mm | 1.571 mm |
| 2026-12-24 | 8.300 °C | 1.554 mm | 0.9000 mm | 0.6537 mm |
| 2026-12-25 | 5.600 °C | 1.578 mm | 0.3000 mm | 1.278 mm |
| 2026-12-26 | 8.100 °C | 1.551 mm | 0.000 mm | 1.551 mm |
| 2026-12-27 | 1.700 °C | 1.835 mm | 0.2000 mm | 1.635 mm |


Over the last week: `15.10 mm` rainfall, `7.814 °C` average daily maximal temperature.

Total amount of water needed: `11.44 mm`

### [Watering needed over the last week](lastweek.txt) - `0.000 mm`

---

## Today's values

Today's forecast: `3.280 mm` rainfall, `5.600 °C` maximum temperature.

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
