# Agent Skills CN

A collection of 51 AI agent skills for Chinese-speaking users,
covering short-video creation, research and writing, personal finance, health,
travel and office automation.

Each skill is a self-contained directory: `SKILL.md` defines the trigger,
inputs, workflow, checks and deliverable; `skill.yaml` is a machine-readable
index card. Skills are portable Markdown workflows — map platform-specific
tool steps to your own agent environment (Muse, Codex, Claude Code, ...).

```bash
git clone https://github.com/chen20004/agent-skills-cn.git
cd agent-skills-cn
python3 tools/skillctl.py list
python3 tools/skillctl.py install pc_build_config --to ~/.agent/skills
python3 tools/validate_skills.py
```

See the [Chinese README](README.md) for the full skill index,
[docs/getting-started.md](docs/getting-started.md) to get started, and
[ATTRIBUTION.md](ATTRIBUTION.md) for upstream sources. MIT licensed.
