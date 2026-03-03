# Seedlot AI Roaster

AI-assisted coffee roasting with Claude Code skills and a modular knowledge base.

## System Overview

This project uses Claude Code Skills and a structured Knowledge Base for intelligent coffee roasting decisions.

### Skills Available
- `/roast-profile` - Build roast curves for specific coffees
- `/log-roast` - Log roast results and cupping scores

### Agents Available
- `roast-researcher` - Research origins, techniques, and troubleshoot problems

### Knowledge Base
- `knowledge/` - Living database of roasting knowledge (see `knowledge/README.md`)

## Configuration

### Your Machine Name

Set your machine name in `CLAUDE.local.md`:
```markdown
machine_name: YOUR_MACHINE_NAME
```

### Profile Prefix

Default prefix for AI-created profiles: `SEEDLOT:Claude`

To customize, set in `CLAUDE.local.md`:
```markdown
profile_prefix: YOUR_PREFIX
```

Format: `{PREFIX} [Origin] [Process] [Roast Level] [Batch Size]`
Example: `SEEDLOT:Claude Kenya AA Light Citrus 50g`

### Seedlot Hub (Optional)

Connect to Seedlot Hub for community comparisons and AI recommendations.
Add your API key to `CLAUDE.local.md`:
```markdown
seedlot_api_key: YOUR_API_KEY
```
Get your key at https://seedlot.ai/settings/api

## Proactive Feedback Reminders

**Claude should proactively ask about:**
1. **Cupping results** - After 24-48 hours rest, ask for tasting notes
2. **Pending logs** - Remind about profiles that haven't been logged
3. **Score trends** - Track cupping scores to measure improvement

**When to remind:**
- After creating a profile: "Let me know how this roasts!"
- When user returns: "Did you get a chance to cup that coffee?"
- Before new profiles: "Let's log the previous roast first"

## Profile Versioning

**ALWAYS retain previous profiles** when creating variations. Don't overwrite - create new profiles.

### Roast Level Markers

Include roast level in the profile name:
- `Light` - DTR 10-13%, bright acidity focus
- `Medium` - DTR 14-17%, balanced
- `Dark` - DTR 18%+, body/sweetness focus

### Profile Metadata

When documenting profiles, include these markers:

| Field | Example |
|-------|---------|
| Roast Level | Light / Medium / Dark |
| DTR Target | 12-13% |
| Dev Time | 45 sec |
| Drop Temp (air) | 235°C |
| Total Time | 6:00 |

## Equipment Support

Currently supported:
- **ROEST** (S100/S200/L200) - Full support with batch size scaling

See `equipment-adapters/` to add support for other roasters (Aillio Bullet, Ikawa, Probat, etc.)

## Quick Reference - ROEST 50g Batch

| Parameter | Value |
|-----------|-------|
| Power | 55% |
| Fan | 80% |
| Drum | 65 RPM |
| Total time | 6:00-6:30 |
| First crack | 5:00-5:30 @ 200-206°C bean |
| Development | 60-80 sec |

## Charge Temperature by Density

| Altitude | Density | Charge (Air) |
|----------|---------|--------------|
| <1000 MASL | Low | 220°C |
| 1000-1500 MASL | Medium | 225-230°C |
| >1500 MASL | High | 235°C |

## Key Files

| Location | Purpose |
|----------|---------|
| `.claude/skills/roast-profile/` | Profile building skill |
| `.claude/skills/log-roast/` | Roast logging skill |
| `.claude/agents/roast-researcher.md` | Research subagent |
| `knowledge/` | Living knowledge base |
| `profiles/` | Your roast profile documents |
| `logs/` | Your roast session logs |
| `templates/roast-log.md` | Log template |
| `examples/` | Example profiles to learn from |

## Knowledge Base Structure

```
knowledge/
├── principles/      # RoR, development, phases
├── variables/       # Moisture, density, processing
├── equipment/roest/ # ROEST-specific info
├── flavor-targets/  # How to achieve specific flavors
└── origins/         # Origin-specific knowledge
```

## Workflow

### Creating a New Profile

1. Invoke `/roast-profile` or describe the coffee
2. Claude consults the knowledge base
3. Builds appropriate curve for your roaster
4. Documents in `profiles/`

### After Roasting

1. Log results with `/log-roast`
2. Knowledge base updates with learnings
3. Refine profile if needed

## Learning & Refinement

The knowledge base is **living documentation**:
- Update when you learn new things
- Remove contradictory information (don't accumulate)
- Mark verified vs theoretical knowledge
- See `knowledge/README.md` for guidelines

## ROEST Interface Shortcuts

| Shortcut | Action |
|----------|--------|
| Shift + click | Select multiple points |
| Ctrl + click | Add new point |
| Arrow keys | Move points (Ctrl = ×10) |
| Ctrl + Z | Undo |
| Del | Delete points |
