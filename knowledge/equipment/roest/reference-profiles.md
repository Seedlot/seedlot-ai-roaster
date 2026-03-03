# ROEST Reference Profiles

Reference profiles from the ROEST public library for learning curve design patterns.

**Related**: [[batch-sizes]] | [[ror-management]] | [[development]]

## Tim Wendelboe Kenya [VERIFIED]

**Rating**: 4.83 stars (1187 downloads)
**Type**: Air temperature profile

### Air Temperature Curve

| Time | Air Temp | Notes |
|------|----------|-------|
| 00:00 | 200°C | Charge - lower than standard |
| 00:09 | 151°C | Very quick drop (9 seconds!) |
| 01:00 | 191°C | Recovery begins |
| 02:03 | 221°C | Rapid rise through Maillard |
| 02:58 | 230°C | Approaching plateau |
| 04:19 | 237°C | Peak temperature |
| 05:20 | 236°C | Slight decrease begins |
| 06:00 | 233°C | Continuing decline |
| 07:00 | 230°C | End - declining curve |

### Settings
- **Fan**: ~75% constant
- **RPM**: Starts ~25%, increases to ~60-65% (gradual ramp)

### Key Takeaways

1. **Lower charge temp** (200°C vs 242°C standard) - gentler start
2. **Declining end curve** - temperature decreases in final minutes
3. **Variable RPM** - increases drum speed throughout
4. **9 control points** - precise curve shaping

### Philosophy

Declining curve at end allows roast to coast into development without adding heat. Prevents scorching and promotes even development.

---

## ROEST Standard [VERIFIED]

**Rating**: 4.67 stars (1153 downloads)
**Type**: Air temperature profile (100g baseline)

### Air Temperature Curve

| Time | Air Temp |
|------|----------|
| 00:00 | 242°C |
| 00:30 | 160°C |
| 00:40 | 160°C |
| 01:30 | 170°C |
| 05:00 | 235°C |
| 07:00 | 250°C |

### Settings
- **Fan**: ~75%
- **RPM**: ~50%

### Key Takeaways
- 6 control points (simpler)
- Ascending end curve (continues adding heat)
- Good starting point for modifications

---

## Light Profile

**Rating**: 5.00 stars
**Type**: Inlet temperature (NOT air temp!)
**Batch**: 100g

### Inlet Temperature Curve

| Time | Inlet Temp |
|------|------------|
| 00:00 | ~175°C |
| 02:00 | ~240°C (peak) |
| 08:30 | ~210°C (end) |

### Settings
- **Fan**: 100% (maximum)
- **RPM**: ~50%

### Key Takeaways
- Uses **Inlet** temp - different control method
- Declining curve after peak (like Wendelboe)
- Maximum fan for even heating

---

## Design Patterns Summary

### Curve Shapes

| Pattern | Description | Best For |
|---------|-------------|----------|
| Rising (ROEST Standard) | Heat increases to end | Standard approach |
| Declining (Wendelboe) | Rise then coast down | Even development, naturals |
| Plateau | Rise then hold steady | Light roasts |

### Control Points

| Count | Example | Result |
|-------|---------|--------|
| 6 | ROEST Standard | Basic curve |
| 9+ | Wendelboe | Precise, smooth |

More points = smoother transitions and better RoR control.

### Charge Temperature Scaling

- 100g profiles: Use as-is
- 50g profiles: Reduce charge by ~12°C

---
*Source: ROEST public profile library*
*[VERIFIED]: Studied and applied to profile designs*
