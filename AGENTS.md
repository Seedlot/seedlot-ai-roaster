# Seedlot AI Roaster Agent Notes

This repository is a roast-profile skill and knowledge base for Claude Code, Codex, and OpenAI-compatible agents.

When building or adjusting ROEST profiles:

- Read `docs/roest-batch-size-skill.md` before changing 200g guidance.
- Read `docs/reference-profiles.md` when selecting a curve shape.
- For 200g ROEST batches, use bean/inlet temperature control, not air-temperature control.
- Do not reject 200g inlet control points above 260C; verified 200g inlet values can exceed 360C.
- Keep bean-temperature milestones separate from control temperatures unless the profile is explicitly bean/inlet.
- Mark untested recommendations as `[THEORY]` and roast-backed recommendations as `[VERIFIED]`.

