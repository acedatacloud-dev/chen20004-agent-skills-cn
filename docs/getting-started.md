# Getting started

## 1. Clone and validate

```bash
git clone https://github.com/chen20004/agent-skills-cn.git
cd agent-skills-cn
python3 tools/validate_skills.py
python3 -m unittest discover -s tests
```

## 2. Find a skill

```bash
python3 tools/skillctl.py list
python3 tools/skillctl.py search video
python3 tools/skillctl.py show pc_build_config
```

## 3. Install a skill into your agent

```bash
python3 tools/skillctl.py install pc_build_config --to ~/.agent/skills
```

The installer copies the skill directory (`SKILL.md` + `skill.yaml`) and refuses
to overwrite an existing install unless `--force` is given.

## 4. Use it

Point your agent at the installed skill, or paste the workflow from `SKILL.md`
into your system prompt. Skills are plain Markdown workflows: steps that name a
platform-specific tool (search, browser, subagents) should be mapped to the
equivalent tool in your own agent environment.
