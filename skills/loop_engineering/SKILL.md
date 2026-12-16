# Loop Engineering

Adapted from fltman/loop-engineer on GitHub. The original designs guardrailed agentic loops for Claude Code, where the work shifts from writing source code to writing loops. Muse has no headless loop command, so this version maps the five loop patterns onto Muse cron jobs, subagents and evaluator passes.

## Pick the pattern from the job

- Use a headless while loop when one binary check decides the outcome, and one agent repeats the work until the check passes.

- Use evaluator optimizer when quality is a judgment call, and let a separate critic judge the generator output instead of letting the generator grade itself.

- Use meta prompt refinement when the prompt itself is what needs improving, and let one loop rewrite the prompt another loop runs.

- Use orchestrator fan out when the subtasks cannot be predicted up front, and let one coordinator split the work and verify each piece.

- Use scheduled or triggered loops when the job runs on an interval or while the machine is off, and let a cron job carry it.

## Guard every loop before it runs

- Write the stop condition in one sentence before starting, and refuse to start a loop whose goal is vague.

- Set a hard cap on iterations and on cost, and stop the loop when either cap is hit even if the work looks unfinished.

- Keep the evaluator separate from the generator, with no shared notes between them.

- Add a human checkpoint for any step that sends a message, spends money or publishes anything.

- Log each iteration in one line, so a loop that is stuck can be seen instead of felt.

## Build the loop in Muse terms

- Map a scheduled loop to a cron job with a fixed instruction and a fixed stop time.

- Map a fan out loop to one coordinator subagent that spawns workers and verifies each result.

- Map an evaluator optimizer loop to two subagents, one that generates and one that criticizes, with the parent keeping the verdict.

- Nest loops only one level deep, since a subagent cannot spawn its own subagents.

## Audit a loop after it runs

- Check the loop against the guardrails: did it stop on its own, did it stay inside the caps, did the evaluator stay separate.

- Name the single failure mode that cost the most, such as a vague goal, a missing stop condition or a critic that agreed too easily.

- Rewrite the prompt or the guardrail that failed, and test the fix on one small run before trusting the loop again.

## What this version cannot do

- The original ships shell scaffolds for Claude Code headless mode. Muse does not run those scripts, and this version builds loops from cron jobs and subagents instead.

- Loops cannot run forever here. Every loop needs a cap and an owner who reads the log.

- The method designs loops. It does not guarantee the work inside the loop is correct.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Start with a scheduled loop for a repeating job, since it is the easiest pattern to guard and the easiest to audit.

- Keep a library of loop prompts that passed audit, so the next loop starts from a working design instead of a blank page.
