# FodorHOME Necessary Water for Irrigation

This site hosts necessary irrigation values that our watering system follows. [About](https://github.com/redyau/irrigation)

Last updated: ✅ `2026-12-17T11:12:33.816734`

---

## Weekly values

| Date | Temperature | Water needed | Rainfall | Watering needed |
|-----|-----|-----|-----|-----|
| 2026-12-10 | 7.400 °C | 1.548 mm | 3.100 mm | -0.2016 mm |
| 2026-12-11 | 9.200 °C | 1.573 mm | 0.9000 mm | 0.6734 mm |
| 2026-12-12 | 5.800 °C | 1.572 mm | 0.000 mm | 1.572 mm |
| 2026-12-13 | 5.800 °C | 1.572 mm | 0.000 mm | 1.572 mm |
| 2026-12-14 | 7.600 °C | 1.548 mm | 0.1000 mm | 1.448 mm |
| 2026-12-15 | 2.500 °C | 1.761 mm | 0.000 mm | 1.761 mm |
| 2026-12-16 | 10.00 °C | 1.603 mm | -999.0 mm | 1001 mm |


Over the last week: `-994.9 mm` rainfall, `6.900 °C` average daily maximal temperature.

Total amount of water needed: `11.18 mm`

### [Watering needed over the last week](lastweek.txt) - `0.000 mm`

---

## Today's values

Today's forecast: `0.000 mm` rainfall, `7.400 °C` maximum temperature.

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
