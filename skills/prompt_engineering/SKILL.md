# Prompt Engineering

Adapted from NeoLabHQ/context-engineering-kit on GitHub, prompt-engineering skill. The original is a pattern catalog for writing commands, hooks and prompts for agents. Muse does not run its Python template code, so this version keeps the patterns and applies them to Muse skills, cron instructions and subagent briefs.

## Teach with examples

- Show 2 to 5 input output pairs instead of explaining rules, when the task needs consistent formatting or a specific reasoning pattern.

- Keep examples matched to the real task, since an example that does not match the task teaches the wrong behavior.

- Balance example count against length. More examples improve accuracy but cost context.

## Ask for reasoning before the answer

- Ask for step by step reasoning on multi step problems, math and root cause analysis.

- Give the reasoning steps explicitly when the order matters, such as expected behavior first, then actual behavior, then what changed, then the likely cause.

- Keep the final answer separate from the reasoning, so the reasoning can be checked without rereading the answer.

## Improve prompts by testing

- Start simple, measure accuracy, consistency and length, then add one constraint at a time.

- Test on diverse inputs including edge cases, and compare versions side by side before keeping one.

- Treat prompts as code: version them, document why each part is there, and never change two things at once.

## Structure prompts in layers

- Order the layers as system context, then task instruction, then examples, then input data, then output format.

- Put stable behavior in the system layer, such as role, expertise level, output format and safety rules, so the user message carries only what changes.

- Build reusable templates with variables for the parts that change, and keep the fixed parts identical across runs.

## Plan for failure

- Add fallback instructions for when the input is missing or unclear.

- Ask for a confidence score or an alternative interpretation when the answer is uncertain.

- Tell the model how to say it does not know, instead of letting it guess.

- Add a self verification step at the end, asking the model to check the answer against the criteria before delivering it.

## Avoid the common traps

- Do not start with a complex prompt before trying a simple one.

- Do not leave room for two readings of the same instruction.

- Do not overload context with examples that push out the actual input.

## What this version cannot do

- The original includes Python template code and RAG integration examples. Muse writes prompts as text and stores them in skill files, cron instructions and subagent briefs, not as code.

- A better prompt improves reliability. It does not fix a task that lacks the data or the tool to do it.

- Prompt techniques were read from the source skill file. The claimed accuracy gains in the source were not independently tested here.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Disclose complexity one level at a time: direct instruction first, then constraints, then reasoning, then examples.

- Keep a small test set of real inputs for every production prompt, and rerun it after each change.
