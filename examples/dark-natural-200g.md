# Example Profile: Dark Natural 200g

An example AI-generated profile for a dark roast of a natural-process coffee on ROEST at 200g batch size. This demonstrates the Wendelboe-style declining curve approach and the critical 200g batch size considerations.

## Coffee Details
| Property | Value |
|----------|-------|
| Origin | Southeast Asia |
| Altitude | 1300 MASL |
| Process | Natural / Dry |
| Moisture | 12% |
| Density | Medium |
| Sample size | 200g |

## Target Flavor Profile
- **Level**: Dark
- **Primary notes**: Chocolate, caramel, full body
- **Secondary**: Stone fruit undertones (natural process), earthy sweetness
- **Avoid**: Ashy/burnt, hollow/baked, losing all fruit character

## Design Rationale

### 200g Scaling from 50g Baseline
Based on knowledge base scaling formulas:
- Power: 73% (vs 55% for 50g)
- Fan: 72% (vs 80% for 50g)
- Drum: 55 RPM (vs 65 for 50g)
- Total time: ~8:30 (vs 7:00 for 50g dark)

### Tim Wendelboe Declining Curve Philosophy
- Rise to peak temperature (253°C) at 07:30
- Gentle decline through development (253 → 250°C)
- Coast finish prevents harsh/ashy notes
- Natural process coffees benefit from this approach

### Natural Process at 200g
- Natural process adds stone fruit, berry notes
- Extended development helps avoid fermented character
- 12% moisture requires patient start through drying

### Dark Roast DTR Target
- Development: ~1:45 (105 sec)
- DTR: ~21% (105/510)
- First crack expected: ~6:45
- Post-FC development for body/sweetness while just touching second crack

---

## Air Temperature Profile

### 9-Point Wendelboe-Style Curve for 200g Dark Roast

| Time | Air Temp | Phase/Notes |
|------|----------|-------------|
| 00:00 | 250°C | Charge (medium density @ 200g) |
| 00:30 | 170°C | Post-charge drop |
| 01:30 | 185°C | Begin gentle rise |
| 03:30 | 210°C | Drying complete |
| 05:30 | 235°C | Approaching first crack |
| 06:45 | 248°C | First crack expected |
| 07:30 | 253°C | **Peak** - mid development |
| 08:00 | 251°C | Slight decline (Wendelboe style) |
| 08:30 | 250°C | **DROP** - coast finish |

*Declining end curve: Rises to peak at 07:30, then coasts down - targeting just touching second crack*

### Key Curve Features
| Feature | Description |
|---------|-------------|
| Curve shape | Wendelboe declining end |
| Control points | 9 (precise, smooth transitions) |
| Post-charge drop | 250°C → 170°C (sharp) |
| Rise pattern | Gradual 170 → 253°C over 7 minutes |
| Development | 253°C → 250°C (coasting decline) |

---

## ROEST Settings

| Setting | Value |
|---------|-------|
| **Power** | 73% |
| **Fan** | 72% |
| **Drum** | 55 RPM |
| **Preheat** | Standard ROEST warmup |
| **End condition** | Manual @ 8:30 |
| **Profile type** | Air temperature |

---

## Target Metrics

| Metric | Target | Acceptable Range |
|--------|--------|------------------|
| Total time | 8:30 | 8:00-9:00 |
| First crack | 6:45 | 6:30-7:30 |
| FC temp (bean) | 202°C | 200-206°C |
| **Development time** | **1:45 (105 sec)** | 1:30-2:00 |
| **Development ratio** | **~21%** | 18-23% |
| Drop temp (bean) | 218°C | 215-222°C |
| Drop temp (air) | 250°C | 248-255°C |
| Weight loss | 15-17% | 14-18% |

*Note: Dark profile (~21% DTR) with Wendelboe declining curve - just touching second crack for body and sweetness while preserving origin character*

---

## During-Roast Checklist

### Pre-charge
- [ ] Roaster at operating temp (73% power, 72% fan, 55 RPM)
- [ ] Profile loaded
- [ ] 200g beans weighed
- [ ] Timer ready

### 0:00-1:30 (Charge & Stabilization)
- [ ] Beans charged at 00:00
- [ ] Watch for turning point (~00:30-01:00)
- [ ] 200g batch = slower initial response than 50g
- [ ] RoR should begin climbing after turning point

### 1:30-3:30 (Drying Phase)
- [ ] Gradual color change green → yellow
- [ ] Monitor RoR - should be steady/declining slightly
- [ ] 12% moisture - may see slower start, be patient
- [ ] No smoke yet

### 3:30-5:30 (Maillard Phase)
- [ ] Yellow → light brown color
- [ ] Sweet/bread aromas developing
- [ ] RoR continuing to decline smoothly

### 5:30-6:45 (Approaching First Crack)
- [ ] Brown color deepening
- [ ] Caramel aromas
- [ ] Watch for crack around 6:45

### 6:45-7:30 (First Crack & Early Development)
- [ ] Listen for crack start
- [ ] Note exact time and bean temp at FC
- [ ] Crack should be moderate intensity
- [ ] Temperature rising to peak (253°C air)

### 7:30-8:30 (Development - Declining Curve)
- [ ] Peak reached at 7:30 (253°C)
- [ ] Coast down toward 250°C
- [ ] More smoke than light roast - normal for dark
- [ ] Chocolate/caramel aromas intensifying
- [ ] Watch for second crack approach - just touching is OK
- [ ] Color progressing to medium-dark brown

### Drop @ 8:30
- [ ] Color check: medium-dark brown, some oil sheen possible
- [ ] Drop at 8:30 for ~21% DTR
- [ ] Listen for second crack - just touching is target, rolling 2C = too dark
- [ ] Cool immediately

---

## Troubleshooting

### If FC comes early (<6:30)
- Roast running hot
- May overdevelop if you maintain full development time
- Consider dropping slightly earlier

### If FC comes late (>7:30)
- Roast running cool
- Extend total time to maintain 2+ minutes development
- Don't compress development - body requires time

### If you hear sustained second crack
- You're at the edge of very dark territory
- Drop immediately if rolling second crack starts
- A few pops are fine for dark roast

### If roast stalls mid-development
- 200g batch has more thermal mass
- Keep power steady, don't panic
- Color should still be progressing
- Temperature coasting is intentional (Wendelboe style)

---

## Critical: 200g Batch Size Warning

**Air temp profiles can be unstable at 200g.** If you experience the roast running away (finishing 2-3 minutes early, compressed Maillard phase), switch to an **inlet temp or bean/inlet temp profile**. See `docs/roest-batch-size-skill.md` for the full explanation of the thermal mass feedback loop discovered at this batch size.

---

## Key Decisions Explained

| Decision | Rationale |
|----------|-----------|
| Wendelboe declining curve | Coast finish prevents harsh/ashy dark roast notes |
| 73% power | 200g scaling formula from 55% base |
| 72% fan, 55 RPM | Reduced from 50g - less agitation needed for larger mass |
| ~21% DTR | Dark roast territory for chocolate/body |
| 9 control points | Precise curve shaping, especially for declining end |

---

*This is an example profile. Adjust based on your specific coffee and preferences.*
