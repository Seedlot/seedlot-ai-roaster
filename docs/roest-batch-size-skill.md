# SKILL: Creating ROEST Roast Curves for Different Batch Sizes

This document provides parameters and scaling formulas for creating roast profiles on ROEST sample roasters at various batch sizes.

## Baseline: ROEST Standard Profile (100g reference)

| Time | Air Temp |
|------|----------|
| 00:00 | 242°C |
| 00:30 | 160°C |
| 00:40 | 160°C |
| 01:30 | 170°C |
| 05:00 | 235°C |
| 07:00 | 250°C |

**Settings**: Power 63%, Fan 75%, Drum 55 RPM

---

## 50g Batch Parameters

Source: [ROEST Blog - Creating 50g Profile](https://www.roestcoffee.com/blog/creating-50g-profile)

### Key Differences from 100g
- **Faster roast**: 6:00-6:30 total (vs 7:00+ for 100g)
- **Lower power**: 55% (vs 63%)
- **Higher fan**: 80% (vs 75%)
- **Higher drum**: 65 RPM (vs 55)

### 50g Temperature Points
| Time | Air Temp | Notes |
|------|----------|-------|
| 00:00 | 220-230°C | Charge (adjust by density) |
| 00:30 | 155-165°C | Post-charge drop |
| 00:40 | 155-165°C | Hold |
| 01:15 | 165-175°C | Begin rise |
| 04:30 | 220-230°C | Approaching FC |
| 06:00-06:30 | 235-245°C | End point |

### 50g Settings Summary
| Parameter | Value |
|-----------|-------|
| Power | 55% |
| Fan | 80% |
| Drum | 65 RPM |
| Charge temp | By density (see below) |
| Total time | 6:00-6:30 |
| First crack | 5:00-5:30 |
| Development | 60-80 sec |

### Charge Temperature by Bean Density
| Density | Altitude Guide | Charge Temp |
|---------|----------------|-------------|
| Low | <1000 MASL | 145°C |
| Medium | 1000-1500 MASL | 155-160°C |
| High | >1500 MASL | 165°C |

---

## 100g Batch Parameters

Standard ROEST parameters:

| Parameter | Value |
|-----------|-------|
| Power | 63% |
| Fan | 75% |
| Drum | 55 RPM |
| Total time | 7:00-8:00 |
| First crack | 5:30-6:30 |

---

## 200g Batch Parameters [VERIFIED]

**Critical**: 200g batches require **bean/inlet temp profiles**, NOT air temp profiles. See "Profile Type Selection by Batch Size" below.

### Key Differences from 100g
- **Slower roast**: 8:00-9:00 total (vs 7:00-8:00 for 100g)
- **Higher power**: 73-75% (vs 63%)
- **Lower fan**: 72% (vs 75%)
- **Lower drum**: 55 RPM (vs 55 for 100g, same)
- **Must use bean/inlet temp profile** (air temp control is unstable at this batch size)

### 200g Settings Summary
| Parameter | Value |
|-----------|-------|
| Power | 73-75% |
| Fan | 72% |
| Drum | 55 RPM |
| Total time | 8:00-9:00 |
| First crack | 6:30-7:30 |
| Profile type | **Bean/Inlet temp** |

### 200g Bean/Inlet Temp Curve Template (9 Point)
For ROEST bean/inlet profiles, **bean temperature is the x-axis** and **inlet temperature is the y-axis**. Do not clamp inlet temperature to bean-temperature ranges; verified 200g inlet points exceed 260°C.

| Bean Temp | Inlet Temp | Phase |
|-----------|------------|-------|
| 71°C | 296°C | Post-turning drying energy |
| 104°C | 341°C | Drying / yellowing |
| 132°C | 357°C | Maillard ramp |
| 154°C | 366°C | Maillard peak |
| 166°C | 366°C | Maintain momentum |
| 177°C | 360°C | Approach first crack |
| 188°C | 346°C | Ease heat through first crack |
| 193°C | 332°C | Development decline |
| 199°C | 316°C | Drop / coast |

Reference preheat air temp: 191°C. Reference start inlet temp: 232°C.

*Based on a verified ROEST Connect profile named "SR 200g IT/BT".*

---

## Profile Type Selection by Batch Size [VERIFIED]

**This is a critical decision that affects roast controllability.**

| Batch Size | Recommended Profile Type | Why |
|------------|------------------------|-----|
| 50g | Air temp (time-based) | Low thermal mass, fast air temp response, no overshoot |
| 100g | Air temp (time-based) | Standard ROEST approach, adequate control |
| 200g | **Bean/Inlet temp** | High thermal mass causes air temp control instability |

### Why Air Temp Profiles Fail at 200g

Confirmed by real-world testing with a 200g natural-process dark roast using air temp profile:

**What happened:**
- Air temp profile targeted 8:30 total time, 250°C max air temp
- Actual roast finished in **4:50** (43% too fast)
- Yellowing/Maillard phase compressed to **34 seconds** (should be 2-3 min)
- First crack at 03:52 (target 06:45) — 3 minutes early
- Inlet temp spiked to **400-425°C** (uncontrolled)

**Root cause — thermal mass feedback loop:**
1. 200g of beans absorb enormous heat energy from the air
2. ROEST cranks inlet to 400°C+ to maintain air temp targets
3. This stores massive thermal energy in the system (heater, drum, beans)
4. Once beans pass the endothermic drying phase, stored energy releases
5. Beans accelerate uncontrollably through Maillard/yellowing
6. Air temp feedback loop can't respond fast enough to slow things down

**Why bean/inlet temp profiles work better:**
- Control points directly specify inlet temp (no feedback overshoot)
- Bean/inlet mode is reactive to actual bean temperature
- If beans race ahead, the curve naturally applies less inlet heat
- A 200g IT/BT reference profile peaked at 366°C inlet (controlled), vs 400-425°C (uncontrolled) in the air temp log
- Much more predictable and controllable for large batches

### Additional Preheat Note
The failed batch also had preheat air temp set to 0°C (charge drum was only 176.7°C). Always ensure proper preheat for 200g — the cold start forced extreme inlet compensation and worsened the overshoot. Set preheat air temp to at least 200-220°C for 200g batches.

---

## Scaling Formulas

### Power Adjustment
```
Power reduction ≈ 8% per 50g batch decrease
50g: 55%
100g: 63%
150g: ~68-70%
200g: ~73-75%
```

### Time Scaling
Smaller batches roast faster due to:
- Less thermal mass
- Faster heat penetration
- Quicker response to changes

```
Approximate time scaling:
50g: 85-90% of 100g time
150g: 105-110% of 100g time
200g: 110-115% of 100g time
```

### Fan and Drum Scaling
Smaller batches benefit from:
- Slightly higher fan (better convection with less mass)
- Slightly higher drum speed (more agitation)

---

## Profile Creation Workflow

### Step 1: Determine Batch Size
- What sample size do you have?
- Select appropriate power/fan/drum settings

### Step 2: Assess Bean Characteristics
- **Altitude/Density**: Determines charge temp
- **Moisture**: >12% may need drying adjustment
- **Process**: Naturals may need more development

### Step 3: Set Target Outcome
- **Roast level**: Light → Light-medium → Medium → Dark
- **Flavor target**: Bright/acidic vs Sweet/developed
- **Development time ratio**: 10-20%

### Step 4: Select Profile Type
- **50g/100g**: Use air temp profile (time → air temp)
- **200g**: Use bean/inlet temp profile (bean temperature → inlet temperature; see "Profile Type Selection" section)

### Step 5: Adjust Temperature Curve
Starting from baseline, adjust:
1. **Charge point**: Based on density
2. **Drying phase**: Extend if high moisture
3. **Development ramp**: Steeper for shorter dev, gentler for longer
4. **End temp**: Based on roast level target

### Step 6: Set End Condition
Options in ROEST:
- **None**: Manual drop
- **Time**: Drop at specific time
- **Temperature**: Drop at specific bean/air temp
- **First crack + time**: Drop X seconds after FC detected

---

## Troubleshooting

### Roast Too Fast
- Reduce power 2-3%
- Lower starting air temp
- Increase fan slightly

### Roast Too Slow
- Increase power 2-3%
- Raise air temp curve points
- Check preheat procedure

### Underdeveloped (grassy, sour)
- Extend development time
- Raise end temperature
- Ensure adequate drying phase

### Baked (flat, dull)
- Increase RoR through middle phase
- Avoid extended low-RoR periods
- Maintain momentum into first crack

### Scorched (burnt spots)
- Reduce charge temp
- Ensure drum is moving
- Check fan is running

### 200g Roast Runs Away (too fast, compressed Maillard) [VERIFIED]
- **Switch to bean/inlet temp profile** — air temp profiles cause uncontrolled inlet overshoot at 200g
- Check preheat air temp is set (not 0°C) — cold start worsens overshoot
- Verify charge drum temp is adequate (>180°C) before loading beans
- See "Profile Type Selection by Batch Size" section for full explanation

---

## Pre-Roast Checklist

1. [ ] Roaster warmed up (15 min for first batch)
2. [ ] Previous batch cooled (roaster at 70°C)
3. [ ] Batch size confirmed
4. [ ] Profile loaded
5. [ ] Settings verified (power/fan/drum)
6. [ ] Beans weighed and ready
7. [ ] Timer/notes ready
