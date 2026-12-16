# Authoring a skill

A skill in this repository is a directory under `skills/` with two files.

## skill.yaml

```yaml
name: "my_skill"            # must match the directory name
title: "My Skill"
description: "One sentence: what it produces and when to use it."
category: "Work and knowledge"
```

## SKILL.md

Structure that works well:

1. **Title and one-line summary** — what the skill delivers.
2. **When to use** — trigger situations, and when *not* to use it.
3. **Inputs to collect** — ask for missing inputs instead of guessing.
4. **Workflow** — numbered steps an agent can execute in order.
5. **Checks** — verification steps before delivery (sources, numbers, dates).
6. **Deliverable** — the exact shape of the final answer or file.
7. **Sources** — if the method comes from a public project, link it here and
   add it to `ATTRIBUTION.md`.

## Before you submit

```bash
python3 tools/validate_skills.py
python3 -m unittest discover -s tests
```

Also add your skill to the README index table and regenerate `catalog.json`
entries so the validator's catalog check passes. Never commit secrets, personal
data, or third-party assets you do not have the rights to redistribute.
