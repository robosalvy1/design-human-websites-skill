# Human Web Design

A Codex skill for designing distinctive, brand-aware websites without the generic "AI website" look.

It chooses an appropriate **serious**, **balanced**, or **playful** design mode from the business context, then defines typography, composition, imagery, copy, and purposeful motion before implementation.

## What it changes

- Grounds the visual language in the subject instead of a fashionable template.
- Uses a written design direction before code.
- Assigns animation a role: orient, reveal, explain, navigate, respond, or sustain atmosphere.
- Includes complete reduced-motion and responsive expectations.
- Rejects common defaults such as purple glassmorphism, repeated three-card grids, empty claims, and animation without purpose.

## Install

### Codex skill installer

Ask Codex:

```text
Install the skill from https://github.com/robosalvy1/design-human-websites-skill
```

### Manual

```bash
git clone https://github.com/robosalvy1/design-human-websites-skill.git
mkdir -p ~/.codex/skills
cp -R design-human-websites-skill ~/.codex/skills/design-human-websites
```

Restart Codex after a manual installation so the skill catalog refreshes.

## Use

```text
Use $design-human-websites to redesign this site for a serious financial audience.
```

```text
Use $design-human-websites to make this restaurant site playful, tactile, and animated without hurting ordering usability.
```

## Contents

- `SKILL.md` — workflow and quality bar
- `references/design-language.md` — serious, balanced, playful, and experimental modes
- `references/motion-language.md` — motion roles, budgets, implementation choices, and QA
- `references/reference-sites.md` — research observations from the original reference set
- `agents/openai.yaml` — catalog presentation metadata

## License

MIT
