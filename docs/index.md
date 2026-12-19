# FodorHOME Necessary Water for Irrigation

This site hosts necessary irrigation values that our watering system follows. [About](https://github.com/redyau/irrigation)

Last updated: ✅ `2026-12-19T10:28:53.004620`

---

## Weekly values

| Date | Temperature | Water needed | Rainfall | Watering needed |
|-----|-----|-----|-----|-----|
| 2026-12-12 | 5.800 °C | 1.572 mm | 0.000 mm | 1.572 mm |
| 2026-12-13 | 5.800 °C | 1.572 mm | 0.000 mm | 1.572 mm |
| 2026-12-14 | 7.600 °C | 1.548 mm | 0.1000 mm | 1.448 mm |
| 2026-12-15 | 2.500 °C | 1.761 mm | 0.000 mm | 1.761 mm |
| 2026-12-16 | 10.00 °C | 1.603 mm | 0.000 mm | 1.603 mm |
| 2026-12-17 | 4.700 °C | 1.614 mm | 0.000 mm | 1.614 mm |
| 2026-12-18 | 9.800 °C | 1.594 mm | 0.000 mm | 1.594 mm |


Over the last week: `0.1000 mm` rainfall, `6.600 °C` average daily maximal temperature.

Total amount of water needed: `11.26 mm`

### [Watering needed over the last week](lastweek.txt) - `0.000 mm`

---

## Today's values

Today's forecast: `0.2600 mm` rainfall, `11.90 °C` maximum temperature.

Total amount of water needed: `1.716 mm`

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
