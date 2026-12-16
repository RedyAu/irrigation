# FodorHOME Necessary Water for Irrigation

This site hosts necessary irrigation values that our watering system follows. [About](https://github.com/redyau/irrigation)

Last updated: ✅ `2026-12-16T15:39:45.862877`

---

## Weekly values

| Date | Temperature | Water needed | Rainfall | Watering needed |
|-----|-----|-----|-----|-----|
| 2026-12-09 | 4.300 °C | 1.635 mm | 3.700 mm | -0.2682 mm |
| 2026-12-10 | 7.400 °C | 1.548 mm | 3.100 mm | -0.2352 mm |
| 2026-12-11 | 9.200 °C | 1.573 mm | 0.9000 mm | 0.6734 mm |
| 2026-12-12 | 5.800 °C | 1.572 mm | 0.000 mm | 1.572 mm |
| 2026-12-13 | 5.800 °C | 1.572 mm | 0.000 mm | 1.572 mm |
| 2026-12-14 | 7.600 °C | 1.548 mm | 0.1000 mm | 1.448 mm |
| 2026-12-15 | 2.500 °C | 1.761 mm | 0.000 mm | 1.761 mm |


Over the last week: `7.800 mm` rainfall, `6.086 °C` average daily maximal temperature.

Total amount of water needed: `11.21 mm`

### [Watering needed over the last week](lastweek.txt) - `0.000 mm`

---

## Today's values

Today's forecast: `0.000 mm` rainfall, `8.100 °C` maximum temperature.

Total amount of water needed: `1.551 mm`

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
