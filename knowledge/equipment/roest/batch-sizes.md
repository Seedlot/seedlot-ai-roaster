# ROEST Batch Size Parameters

Parameters for different batch sizes on ROEST sample roaster.

**Related**: [[density]] | [[interface-controls]] | [[reference-profiles]]

## 50g Batch (Primary) [VERIFIED]

| Parameter | Value |
|-----------|-------|
| Power | 55% |
| Fan | 80% |
| Drum | 65 RPM |
| Total time | 6:00-6:30 |
| First crack | 5:00-5:30 |
| FC bean temp | 200-206°C |
| Development | 60-80 sec |

### 50g Air Temp Curve Template

| Time | Air Temp | Phase |
|------|----------|-------|
| 00:00 | 225-235°C | Charge (by density) |
| 00:30 | 160°C | Post-charge drop |
| 00:45 | 160°C | Hold/stabilize |
| 01:30 | 172°C | Begin rise |
| 03:00 | 195°C | Drying complete |
| 04:30 | 218°C | Approaching FC |
| 05:15 | 228°C | First crack window |
| 06:00 | 238°C | Development |
| 06:30 | 242°C | DROP |

## 100g Batch

| Parameter | Value |
|-----------|-------|
| Power | 63% |
| Fan | 75% |
| Drum | 55 RPM |
| Total time | 7:00-8:00 |
| First crack | 5:30-6:30 |

## Scaling Formulas

### Power Adjustment
```
Power reduction ≈ 8% per 50g decrease
50g: 55%
100g: 63%
150g: ~68-70%
200g: ~73-75%
```

### Time Scaling
```
50g: 85-90% of 100g time
100g: baseline
150g: 105-110% of 100g
200g: 110-115% of 100g
```

### Fan & Drum Scaling
Smaller batches benefit from:
- Higher fan (better convection with less mass)
- Higher drum speed (more agitation)

## Why 50g Roasts Faster

- Less thermal mass
- Faster heat penetration
- Quicker response to changes
- More surface area per unit mass

## Key Differences Summary

| Parameter | 50g | 100g | Reason |
|-----------|-----|------|--------|
| Power | 55% | 63% | Less mass needs less energy |
| Fan | 80% | 75% | More convection for smaller batch |
| Drum | 65 | 55 | More agitation needed |
| Time | 6:00-6:30 | 7:00-8:00 | Faster heat absorption |

---
*Source: ROEST documentation*
*[VERIFIED]: 50g parameters confirmed working well*
