# Skill Creator

## Capture the intent

- Start by understanding what the skill should enable Muse to do, when it should trigger and what output format it should produce.

- Extract answers from the conversation history first when the user is asking to turn a workflow already discussed into a skill, covering the tools used, the sequence of steps, the corrections made and the input and output formats observed.

- Ask the user to fill the gaps and confirm before moving on, including what should trigger the skill and which phrases or contexts call for it.

- Ask whether to set up test cases. Skills with objectively verifiable outputs, such as file transforms, data extraction or fixed workflow steps, benefit from test cases, while skills with subjective outputs, such as writing style or art, often do not.

## Interview and research

- Ask about edge cases, input and output formats, example files, success criteria and dependencies before writing the draft.

- Search for similar skills with `muse.skill_search` and read the closest ones, then improve an existing custom skill instead of adding a near duplicate.

- Come prepared with context from the research so the user carries less of the burden.

## Write the draft

- Save the skill as SKILL.md beside skill.yaml in `~/workspace/custom-skills/<skill_name>/`, following the template at `/opt/muse/skills/custom-connector-setup/templates/skill/SKILL.md`.

- Write the name, title, description, category and prompt inclusion choice in skill.yaml, and keep the description as the primary trigger by naming both what the skill does and the contexts that call for it.

- Write the body in plain second person as bullets that start with the action, one idea per bullet, with no semicolons, no em or en dashes, no curly quotes, no tables and no Note prefixes.

- Name tools exactly as they are called, in backticks, and write binaries as full paths under /opt/hatch/bin.

- Leave out anything that could not be verified, and say what was verified and what is still untested.

- Never write secrets, keys, tokens, passwords or card numbers into a skill.

## Test and evaluate

- Write a few test prompts and run Muse with access to the skill on them.

- Evaluate the results with the user both qualitatively and quantitatively, and draft quantitative checks when none exist.

- Rewrite the skill from the user's evaluation and from any glaring flaws the runs exposed, then repeat until the user is satisfied.

- Expand the test set and try again at larger scale once the small set passes.

- Test with harmless reads or local files only, and never cause an outside effect, such as a message, booking or purchase, just to test a skill.

## Improve the description

- Run the description through a final pass after the skill works, optimising it for triggering accuracy by naming the outcome and the moment it applies.

- Keep the description to one sentence.

## Communicate plainly

- Explain jargon briefly when in doubt, since this skill may be used by people who do not know the terms.

- Follow the user's lead when they say to skip the heavy evaluation and just work together on the draft.

## Limits

- A skill teaches a reusable method. It is not a task log, a set of personal facts or a record of one conversation.

- One successful run can justify saving a method, but a workaround stays labelled as a workaround.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [anthropics/skills](https://github.com/anthropics/skills) for the source of this method, including the skill creator workflow and the description improver. Read it when a step needs its original wording.

## Alternatives for better results

- Narrow the skill to one job before writing, since a skill that tries to do three jobs triggers on the wrong one.

- Save the method after the second time it works, not the first, since a method that only worked once may be luck.
