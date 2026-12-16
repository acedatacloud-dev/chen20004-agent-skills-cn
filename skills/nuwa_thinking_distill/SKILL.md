# Nuwa Thinking Distill

Adapted from alchaincyf/nuwa-skill on GitHub. The original distills any person's way of thinking from public books, articles, interviews and speeches, then packages it as a skill that answers in that person's voice. Muse cannot install that package, so this version keeps the five layer method and writes the distilled profile as a file Muse can reuse as a lens.

## Pick the person and the question

- Ask the user for the person's name and the decision or topic to analyze, and keep both in the plan.

- Pick a person with enough public material to work from, such as published books, articles, interviews or speeches. A person with almost no public record cannot be distilled honestly.

- Say clearly that the result is a lens built from public material, not the person themselves.

## Gather public material

- Use `browser.search` and `browser.open` to collect the person's public works, interviews and speeches, and record the source and date for each one.

- Prefer primary material over commentary about the person, and prefer recent material when the question is about current decisions.

- Use only public material. Never use private messages, leaked documents or non public records.

## Distill five layers

- Write the profile in five layers, in this order. Expression DNA covers tone, rhythm and word choice. Mental models cover the cognitive frames the person returns to. Decision heuristics cover the shortcuts they use to judge. Anti patterns cover what they refuse to do and the values they will not cross. Honesty boundary covers what the distillation cannot do.

- Keep each layer short and grounded in a concrete quote or example with its source, so the user can check it.

- Save the profile as a file in the workspace with the person's name and the date, and note which sources it came from.

## Apply the lens

- Answer the user's question through the lens by naming the mental model first, then applying it to the facts, then giving the conclusion in the person's voice.

- Keep the lens separate from the facts. The facts come from the user's situation, and the lens only shapes how they are weighed.

- When the lens and the facts disagree, say so instead of forcing a clever answer.

## What this version cannot do

- Distillation cannot capture intuition, and it cannot capture change after the research date. The profile is a snapshot, not a living person.

- Public expression is not the same as real thought. Treat every claim as an inference from public material, and label it that way.

- Do not present the distilled persona as the real person, and do not claim the person would say something they never said.

- This version writes a profile file. It does not install a runnable skill package, and it was not tested end to end here.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Distill two people with opposing views on the same question, and show where they agree and where they part, instead of relying on one lens.

- Reuse a saved profile file for later questions about the same person, and update it when new public material appears.
