# Find Skills

## When to use this skill

- Use this skill when the user asks how to do something where a common task may already have an installable skill.
- Use this skill when the user says find a skill for something or asks if a skill exists for it.
- Use this skill when the user asks if Muse can do a specialized capability.
- Use this skill when the user expresses interest in extending what Muse can do.
- Use this skill when the user mentions wishing for help with a specific domain.

## Understand what they need

- Identify the domain first, such as React, testing, design or deployment.
- Identify the specific task, such as writing tests, creating animations or reviewing pull requests.
- Judge whether the task is common enough that a skill likely exists.

## Check the leaderboard first

- Open the skills.sh leaderboard before running a search to see if a well known skill already covers the domain.
- Prefer skills ranked by total installs, since installs surface the most popular and battle tested options.
- Treat leaderboard examples as starting points, not as the final answer.

## Search for skills

- Search the skills.sh site for the task using specific keywords.
- Use `npx skills find` with two or three keywords when a command line search fits the task.
- Search GitHub with the GitHub connector when the skills.sh result is thin or when the user named a specific project.
- Try alternative terms when the first query returns nothing useful.
- Check popular sources such as vercel-labs agent-skills and anthropics skills.

## Verify quality before recommending

- Do not recommend a skill based solely on search results.
- Prefer skills with 1K or more installs and treat anything under 100 with caution.
- Prefer official sources such as vercel-labs, anthropics and microsoft over unknown authors.
- Check the source repository and treat a skill from a repo with under 100 stars with skepticism.
- Read the source README and SKILL.md before recommending anything.
- Never recommend a skill whose install step runs code that has not been reviewed.

## Present options to the user

- Present each candidate with its name and what it does.
- Present the install count and the source for each candidate.
- Present a link to learn more at skills.sh or on GitHub.
- Ask which one the user wants before installing anything.

## Install for Muse

- Do not use `npx skills add -g` as the install path for Muse, since that installs into another agent's skill directory.
- Install a chosen skill by reading its source SKILL.md and rewriting it to Muse format.
- Save the rewritten skill under `~/workspace/custom-skills/<skill_name>/` with a SKILL.md and a skill.yaml.
- Follow the Muse skill template for format and style.
- Rewrite any MCP install step or API key step into Muse tools, and mark anything needing an external key as optional and user supplied.
- Write what was verified and what was not verified in the new skill file.
- Tell the user the file path and what the skill can and cannot do after installing it.

## When no skills are found

- Say plainly that no existing skill was found.
- Offer to help with the task directly using general capabilities.
- Offer to create a new skill from scratch when the task repeats often.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for searching repositories and reading a skill source.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [skills.sh](https://skills.sh/) for browsing the skill leaderboard and searching skills by keyword. Carry the user task into the search and verify install count and source before recommending anything.

## Alternatives for better results

- Search Muse's own custom skills with `muse.skill_search` before searching the wider ecosystem, since a local skill may already cover the task.
- Ask the user which domain matters most when a task spans several domains, so the search stays narrow.
