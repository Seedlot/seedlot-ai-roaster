# Example Profile: Light Natural 50g

An example AI-generated profile for a light-medium roast of a natural-process coffee on ROEST at 50g batch size. This demonstrates the profile-building methodology used by the `/roast-profile` skill.

## Coffee Details
| Property | Value |
|----------|-------|
| Origin | Indonesia |
| Altitude | 1300 MASL |
| Process | Natural / Dry |
| Moisture | 12-13% (high) |
| Density | Medium |
| Sample size | 50g |

## Target Flavor Profile
- **Level**: Light-medium
- **Primary notes**: Stone fruit (peach, apricot, plum)
- **Secondary**: Sweetness, light body
- **Avoid**: Grassy/underdeveloped, overly fermented, baked

## Design Rationale

### Density Consideration
- 1300 MASL = medium density
- **Charge temp**: 230°C air (middle of range for medium density)

### Moisture Compensation
- 12-13% is high - beans will absorb more energy early
- May see slower initial RoR
- Drying phase should complete fully before pushing to Maillard

### Natural Process Notes
- Inherent fruit/ferment notes from processing
- Going lighter to preserve bright fruit character
- Some ferment notes acceptable - part of natural character
- Target DTR: 12-13% (lighter end)

### Stone Fruit Target - Light & Bright
- Short development (45 sec) for vibrant acidity
- Drop temp 202-205°C bean for brightness
- Accepting some risk of slight underdevelopment for fruit clarity
- If too grassy/sour, extend dev to 50-55 sec next time

---

## Air Temperature Profile

### Custom Curve for 50g Natural Light

| Time | Air Temp | Phase/Notes |
|------|----------|-------------|
| 00:00 | 230°C | Charge |
| 00:30 | 160°C | Post-charge drop (medium density) |
| 00:45 | 160°C | Hold - stabilize |
| 01:30 | 172°C | Begin gentle rise through drying |
| 03:00 | 195°C | Drying complete, entering Maillard |
| 04:30 | 218°C | Approaching first crack |
| 05:15 | 228°C | First crack expected here |
| 06:00 | 235°C | **DROP** - 45 sec development @ 12% DTR |

*Lighter profile: Dropping at 6:00 for brighter acidity*

---

## ROEST Settings

| Setting | Value |
|---------|-------|
| **Power** | 55% |
| **Fan** | 80% |
| **Drum** | 65 RPM |
| **Preheat** | Standard ROEST warmup |
| **End condition** | Manual @ 6:00 (or FC+45sec) |

---

## Target Metrics

| Metric | Target | Acceptable Range |
|--------|--------|------------------|
| Total time | 6:00 | 5:45-6:15 |
| First crack | 5:15 | 5:00-5:30 |
| FC temp (bean) | 202°C | 200-206°C |
| **Development time** | **45 sec** | 40-50 sec |
| **Development ratio** | **12-13%** | 10-15% |
| Drop temp (bean) | 205°C | 202-208°C |
| Drop temp (air) | 235°C | 230-240°C |
| Weight loss | 12-13% | 11-14% |

*Note: Lighter profile - prioritizing brightness and acidity over developed sweetness*

---

## During-Roast Checklist

### Pre-charge
- [ ] Roaster at operating temp
- [ ] Profile loaded
- [ ] 50g beans weighed
- [ ] Timer ready

### 0:00-1:30 (Charge & Stabilization)
- [ ] Beans charged at 00:00
- [ ] Watch for turning point (~00:20-00:40)
- [ ] RoR should begin climbing after turning point

### 1:30-3:00 (Drying Phase)
- [ ] Gradual color change green → yellow
- [ ] Monitor RoR - should be steady/declining slightly
- [ ] No smoke yet
- [ ] If RoR stalling, beans absorbing moisture - be patient

### 3:00-5:00 (Maillard Phase)
- [ ] Yellow → light brown color
- [ ] Sweet/bread aromas
- [ ] RoR continuing to decline smoothly
- [ ] Approaching first crack temps

### 5:00-5:30 (First Crack)
- [ ] Listen for crack start
- [ ] Note exact time
- [ ] Note bean temp at FC start
- [ ] Crack should be moderate intensity

### 5:15-6:00 (Development)
- [ ] Monitor development time (target: 45 sec)
- [ ] Color progressing to light cinnamon
- [ ] Minimal smoke - we're going light!
- [ ] Watch the clock - short window

### Drop @ 6:00
- [ ] Color check: light cinnamon (lighter than medium)
- [ ] Drop at 6:00 for 12% DTR
- [ ] Don't wait for darker color - trust the timing
- [ ] Cool immediately

---

## Troubleshooting

### If FC comes early (<5:00)
- Roast running hot
- Consider raising fan or reducing power next time
- May need to extend development or risk underdevelopment

### If FC comes late (>5:45)
- Roast running cool
- Development time may be compressed
- Watch for baked character in cup

### If slow start / lagging RoR
- Normal for high moisture (12-13%)
- Don't panic and add heat
- The moisture needs to evacuate first

### If ferment/boozy notes in cup
- Extend development time next roast
- Consider slightly higher drop temp
- Natural process coffees may show ferment - some is expected

---

## Key Decisions Explained

| Decision | Rationale |
|----------|-----------|
| 230°C charge | Medium density (1300m) - middle of range |
| 8 control points | Precise curve shaping for smooth RoR |
| 45 sec development | Short dev preserves stone fruit brightness |
| 12% DTR | Lighter end for fruit clarity |
| 80% fan | Higher convection for small 50g batch |

---

*This is an example profile. Adjust based on your specific coffee and preferences.*
