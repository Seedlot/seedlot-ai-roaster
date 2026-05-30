---
name: roest-roast-profile
description: Build or adjust ROEST roast profiles from green coffee details, target flavor, batch size, and prior roast feedback. Use for profile creation, curve review, 200g bean/inlet-temperature decisions, or ROEST troubleshooting.
---

# ROEST Roast Profile Builder

Create ROEST-ready roast profiles using the repository knowledge base and any supplied roast/QC history.

## Workflow

1. Gather or infer the coffee facts: origin/region, altitude, process, moisture, variety, batch size, target use, and desired flavors.
2. Read only the relevant references:
   - Batch sizing and 200g rules: `docs/roest-batch-size-skill.md`
   - Reference curve patterns: `docs/reference-profiles.md`
   - Density/moisture/process adjustments: `knowledge/variables/`
   - Flavor target guidance: `knowledge/flavor-targets/`
3. Pick the ROEST control mode:
   - 50g, 100g, 150g: air-temperature profiles are acceptable.
   - 200g: use bean/inlet-temperature control.
4. Produce exactly 9 control points, plus power, fan, drum RPM, expected FC, expected drop, DTR, and practical roast notes.
5. Keep control-curve temperatures separate from bean-temperature milestones. Do not insert a bean-temperature FC value as a sudden low control point.
6. State assumptions and confidence. Mark untested guidance as `[THEORY]`; roast-backed guidance as `[VERIFIED]`.

## Critical 200g Rule

For 200g ROEST batches, air-temperature profiles can trigger an unstable thermal mass feedback loop. Use bean/inlet profiles where bean temperature is the x-axis and inlet temperature is the y-axis. Inlet control points can exceed 260C and should not be rejected for that reason. A verified 200g SR IT/BT reference peaks around 366C inlet at 154-166C bean temperature, then declines through development to about 316C inlet at 199C bean temperature.

## Output Shape

Return a concise profile document:

```markdown
# [Profile name]

## Coffee
...

## ROEST Profile
| Point | Time | Bean temp C | Control temp C | Phase |
|---|---:|---:|---:|---|

## Settings
- Profile type:
- Batch:
- Power:
- Fan:
- Drum RPM:
- Expected FC:
- Expected drop:
- Target DTR:

## Rationale
- ...

## Roast Notes
- ...
```

For 50g/100g air-temperature profiles, omit the bean-temp column or mark it as `n/a`. For 200g, populate both bean temp and control temp, and export as ROEST profile type 7 (`[beanTempC, inletTempC]`).

