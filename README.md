# Seedlot AI Roaster

**AI-powered coffee roasting skills for Claude Code, Codex, and OpenAI-based agents.**

Build precision roast profiles, log results, and improve your roasting through AI-assisted feedback loops. Currently optimized for the ROEST sample roaster, with a modular architecture designed for community-contributed equipment adapters.

## What This Is

An agent skill pack that turns Claude Code or Codex into your roasting copilot. Tell it about your green coffee, and it will:

1. Consult a structured knowledge base of roasting principles
2. Build a custom roast curve for your specific coffee and equipment
3. Generate a complete profile with during-roast checklist and troubleshooting
4. Log your results and update the knowledge base with what you learn

## The 200g Discovery

While building this skill, we discovered a critical finding about ROEST sample roasters at 200g batch size:

**Air temperature profiles become unstable at 200g due to a thermal mass feedback loop.** The ROEST compensates for heat absorption by cranking inlet temperatures to 400-425°C. Once beans pass the endothermic drying phase, this stored energy releases uncontrollably - compressing the entire Maillard phase into ~34 seconds and finishing the roast 3 minutes early.

**The fix**: Use bean/inlet temp profiles at 200g. These control inlet heat against actual bean progression, preventing the overshoot feedback loop. Full details in `docs/roest-batch-size-skill.md`.

This is documented with real roast data and is, to our knowledge, **the first public documentation of this specific failure mode and its root cause**.

## Quick Start

### Prerequisites
- [Claude Code](https://claude.ai/claude-code), Codex, or another OpenAI-compatible coding agent
- A ROEST sample roaster (or adapt for your equipment)

### Setup

1. Clone this repo into your project directory:
   ```bash
   git clone https://github.com/seedlotai/seedlot-ai-roaster.git
   cd seedlot-ai-roaster
   ```

2. (Optional) Create `CLAUDE.local.md` or agent-local settings for your machine:
   ```markdown
   machine_name: YOUR_ROEST_MACHINE_NAME
   profile_prefix: YOUR_PREFIX
   seedlot_api_key: YOUR_KEY
   ```

3. Open Claude Code or Codex in the project directory:
   ```bash
   claude
   # or
   codex
   ```

4. Start roasting:
   ```
   /roast-profile
   ```
   In Codex/OpenAI agents, ask directly: "Use the ROEST roast profile skill to build a profile for..."

### Your First Profile

Tell the agent about your coffee:

> "I have an Ethiopian Yirgacheffe, washed, 1900 MASL, 10.5% moisture, 50g batch. I want bright citrus and floral notes."

The agent will:
- Look up density/altitude data → high density, 235°C charge
- Check processing notes → washed, shorter development OK
- Reference flavor targets → bright = 8-12% DTR
- Build a complete 9-point air temperature curve
- Generate a profile document with during-roast checklist

### After Roasting

```
/log-roast
```

Tell Claude your results and cupping scores. The knowledge base updates automatically with what you learn.

## Knowledge Base

The heart of this project is a structured, living knowledge base:

```
knowledge/
├── principles/          # RoR management, development time theory
├── variables/           # Moisture, density, processing method impacts
├── equipment/roest/     # ROEST-specific parameters and scaling formulas
├── flavor-targets/      # How to achieve specific flavor profiles
└── origins/             # Origin-specific roasting knowledge (community-contributed)
```

Every knowledge file uses confidence markers:
- **[VERIFIED]** - Tested and confirmed through roasting
- **[THEORY]** - From literature/research, not yet tested
- **[NEEDS TESTING]** - Hypothesis awaiting validation

This structured approach means the agent can distinguish between proven knowledge and educated guesses.

## Skills & Agents

| Name | Type | Purpose |
|------|------|---------|
| `/roast-profile` | Skill | Build roast curves for specific coffees |
| `/log-roast` | Skill | Log roast results and cupping scores |
| `roast-researcher` | Agent | Research origins, techniques, troubleshoot |

## Project Structure

```
seedlot-ai-roaster/
├── AGENTS.md                     # Codex/OpenAI agent instructions
├── .claude/
│   ├── skills/
│   │   ├── roast-profile/SKILL.md
│   │   └── log-roast/SKILL.md
│   └── agents/
│       └── roast-researcher.md
├── .codex/
│   └── skills/
│       ├── roast-profile/SKILL.md
│       └── log-roast/SKILL.md
├── CLAUDE.md                    # Project config
├── docs/                        # Reference documentation
│   ├── roasting-principles.md
│   ├── roasting-styles.md
│   ├── reference-profiles.md
│   └── roest-batch-size-skill.md
├── knowledge/                   # Living knowledge base
│   ├── MOC.md                   # Map of content
│   ├── principles/
│   ├── variables/
│   ├── equipment/roest/
│   ├── flavor-targets/
│   └── origins/
├── templates/                   # Roast log & cupping templates
├── examples/                    # Anonymized example profiles
└── equipment-adapters/          # Support for non-ROEST roasters
```

## Seedlot Hub (Optional)

Connect to [Seedlot Hub](https://seedlot.ai) to share your roast data with the community and get AI-powered recommendations based on aggregate data from roasters worldwide.

When connected, the skills will offer to:
- Upload profiles for community comparison
- Upload roast logs and cupping scores
- Return insights on how your roasts compare
- Suggest optimizations based on similar coffees

Set up by adding your API key to `CLAUDE.local.md`.

## Equipment Support

**Full support**: ROEST (S100/S200/L200) - 50g, 100g, 200g batch sizes

**Want to add your roaster?** See `equipment-adapters/README.md` for how to contribute an adapter. We'd love support for:
- Aillio Bullet
- Ikawa
- Probat
- Giesen
- And more

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Ways to contribute:**
- Add equipment adapters for non-ROEST roasters
- Contribute origin-specific roasting knowledge
- Share verified roasting parameters
- Improve the knowledge base with tested insights
- Report issues and suggest improvements

## License

Apache 2.0 - See [LICENSE](LICENSE)

## Acknowledgments

Built on roasting principles from Scott Rao, Tim Wendelboe, Matt Winton, and the specialty coffee community. Equipment parameters derived from ROEST documentation and hands-on testing.
