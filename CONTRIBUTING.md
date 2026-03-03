# Contributing to Seedlot AI Roaster

Thank you for your interest in contributing! This project thrives on community knowledge from roasters using different equipment, origins, and techniques.

## Ways to Contribute

### 1. Equipment Adapters (Most Needed!)

Add support for your roaster by creating an adapter in `equipment-adapters/`. See `equipment-adapters/README.md` for the template and guidelines.

**We especially need**: Aillio Bullet, Ikawa, Probat, Giesen, Loring, Hottop

### 2. Origin Knowledge

Share roasting insights for specific coffee origins:
1. Copy `knowledge/origins/_template.md` to a new file
2. Fill in the origin characteristics and roasting notes
3. Mark confidence levels: `[VERIFIED]`, `[THEORY]`, or `[NEEDS TESTING]`
4. Submit a PR

### 3. Flavor Target Knowledge

Document how to achieve specific flavor profiles (similar to `knowledge/flavor-targets/stone-fruit.md`):
- Target parameters (DTR, dev time, drop temp)
- Which origins work best
- Common mistakes and fixes

### 4. Knowledge Base Improvements

If your roasting experience contradicts or extends existing knowledge:
1. Note what the KB currently says
2. Describe what you've found (with roast data if possible)
3. Submit a PR with the update

### 5. Bug Reports & Suggestions

Open an issue for:
- Skill workflow problems
- Knowledge base errors
- Feature suggestions
- Documentation improvements

## Guidelines

### Knowledge Quality

- **Be specific**: Include actual parameters, not just "use more heat"
- **Mark confidence**: Use `[VERIFIED]`, `[THEORY]`, `[NEEDS TESTING]`
- **Cite sources**: Note where information comes from (your testing, published research, etc.)
- **Include context**: What equipment, batch size, and process were you using?

### Code Style

- Markdown files should be clean and readable
- Use tables for parameters and comparisons
- Use Obsidian-style `[[wiki-links]]` for cross-references in the knowledge base
- Keep files focused - one concept per file when possible

### PR Process

1. Fork the repository
2. Create a feature branch (`git checkout -b add-aillio-bullet-adapter`)
3. Make your changes
4. Test that Claude Code loads the skills correctly
5. Run PII check: `grep -r "personal-info-patterns" .` (no names, addresses, etc.)
6. Submit a PR with a clear description

### What We Won't Accept

- Personal roast logs with identifiable information
- Unverified claims presented as `[VERIFIED]`
- Changes that break existing skill workflows
- Content copied from behind paywalls

## Community Standards

- Be respectful and constructive
- Share knowledge openly
- Credit sources and contributors
- Test before claiming verified

## Questions?

Open an issue with the "question" label.
