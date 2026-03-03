# ROEST Reference Profiles

Reference profiles from the ROEST public library for learning curve design patterns.

---

## Tim Wendelboe Kenya
**Rating**: 4.83 stars (6 ratings, 1187 downloads)
**Type**: Air temperature profile
**Batch size**: Not specified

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

### Fan & RPM
- **Fan**: ~75% constant
- **RPM**: Starts ~25%, increases to ~60-65% (gradual ramp)

### Key Observations
1. **Lower charge temp** (200°C vs 242°C standard) - gentler start
2. **Very fast initial drop** (9 seconds to reach bottom)
3. **Declining end curve** - temperature actually decreases in final minutes
4. **Variable RPM** - increases drum speed throughout roast
5. **9 control points** - very precise curve shaping

### Philosophy
The declining curve at the end is characteristic of Tim Wendelboe's approach - allowing the roast to coast into development without adding heat. This prevents scorching and promotes even development.

---

## Light Profile
**Rating**: 5.00 stars (1 rating, 67 downloads)
**Type**: Inlet temperature profile (different from Air temp!)
**Batch size**: 100g

### Inlet Temperature Curve (estimated from chart)
| Time | Inlet Temp | Notes |
|------|------------|-------|
| 00:00 | ~175°C | Lower charge |
| 01:00 | ~220°C | Rising |
| 02:00 | ~240°C | Peak |
| 03:00 | ~235°C | Begin decline |
| 05:00 | ~225°C | Continuing decline |
| 07:00 | ~215°C | Further decline |
| 08:30 | ~210°C | End |

### Fan & RPM
- **Fan**: 100% constant (maximum)
- **RPM**: ~50% constant

### Key Observations
1. **Uses Inlet temperature** - not Air temperature (different control method)
2. **Declining curve after peak** - similar philosophy to Tim Wendelboe
3. **Maximum fan** - aggressive airflow throughout
4. **Longer total time** (~8:30) - slower development
5. **100g batch size** specified

### Inlet vs Air Temperature
- **Inlet temp**: Temperature of air entering the drum
- **Air temp**: Temperature measured in the roasting chamber
- Inlet profiles may behave differently and require adjustment

---

## ROEST Standard
**Rating**: 4.67 stars (3 ratings, 1153 downloads)
**Type**: Air temperature profile
**Batch size**: Not specified (designed for 100g)

### Air Temperature Curve
| Time | Air Temp | Notes |
|------|----------|-------|
| 00:00 | 242°C | High charge |
| 00:30 | 160°C | Standard drop |
| 00:40 | 160°C | Brief hold |
| 01:30 | 170°C | Begin rise |
| 05:00 | 235°C | Mid-roast |
| 07:00 | 250°C | End - high finish |

### Fan & RPM
- **Fan**: ~75% constant
- **RPM**: ~50% constant

### Key Observations
1. **Higher charge and end temps** - more aggressive heat
2. **Fewer control points** (6 total) - simpler curve
3. **Ascending end curve** - continues adding heat to the end
4. **7-minute total time** - standard duration

---

## Lessons for Profile Design

### Curve Shape Patterns
1. **Traditional/ROEST Standard**: Rising curve throughout
2. **Tim Wendelboe style**: Rise then decline at end
3. **Light roast style**: Moderate rise, long plateau/decline

### Number of Control Points
- **Minimum (6)**: ROEST Standard - basic curve
- **Recommended (9+)**: Tim Wendelboe - precise control
- More points = smoother transitions and better RoR control

### Fan Settings
- **75%**: Standard - balanced airflow
- **80%**: Recommended for 50g batches - slightly more convection for natural process
- **100%**: Light profile - maximum convection for even heating

### RPM Patterns
- **Constant**: Simpler, predictable
- **Increasing**: Tim Wendelboe style - starts slow, speeds up for development

### Charge Temperature
- Lower charge (200°C) = gentler start, longer drying
- Higher charge (242°C) = aggressive start, faster roast
- For 50g batches, reduce by ~12°C from 100g profiles

---

## Applying to Natural Process Coffees

Based on these reference profiles, natural process coffees benefit from:
1. **More control points** (9) for smoother curve
2. **Slightly declining or plateau end** vs continuing rise
3. **80% fan** for better convection with natural process
4. Consider **variable RPM** like Tim Wendelboe (start ~30%, end ~65%)

### Design Insight
The Tim Wendelboe approach of declining temperature at the end could help:
- Prevent scorching of the natural-process sugars
- Allow more even development
- Reduce risk of over-fermented flavors
