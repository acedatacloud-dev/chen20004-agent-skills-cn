# Human First Writing

Adapted from LYmmt369/human-first-agent-writing on GitHub. The original splits writing into six roles that research, draft, edit and check each other. Muse does not run its role scripts, so this version keeps the role split and the human voice rules, and runs the roles as steps or as subagents.

## Split the work into six roles

- Let the chief plan the task, break it into stages and run the final review.

- Let the researcher collect information, trends and background, and record the source for every fact.

- Let the writer draft from the research only, without inventing facts to fill gaps.

- Let the editor tighten structure and language, cutting anything that does not serve the point.

- Let the fact checker verify every technical detail and number against a source before the draft goes out.

- Let the archivist file the sources and notes so the next piece on the same topic starts from evidence.

## Run the roles in order

- Start with the chief writing down what the piece must prove and what it must not claim.

- Pass research to the writer as a fact sheet with sources, not as a finished paragraph to copy.

- Draft first, edit second, fact check last, and never let the fact checker rewrite the voice.

- For a small task, run the roles as steps in one pass. For a long article, run each role as a subagent and let the chief merge the results.

## Write in a human voice

- Write concrete and restrained, and allow uncertainty where the evidence is thin.

- Delete stock phrases and empty professional tone, and keep only judgments that have a reason behind them.

- Prefer one specific example over three general claims.

- Read the draft aloud once. Cut any sentence that sounds like it was written to fill space.

## Check before publishing

- Confirm every number, date and quote has a source attached.

- Confirm the draft says what the chief planned, and cut any section that drifted off plan.

- Confirm the piece names its own limits, such as what was not verified or what could change.

## What this version cannot do

- The original is a workflow prompt set for Claude Code. It adds no search, browser or parallel ability of its own. What it can do here depends on Muse tools.

- Roles run by one agent can drift into agreeing with each other. For a genuinely independent check, run the fact checker as a separate subagent with only the draft and the claims to verify.

- The method improves how writing is made, not how fast it spreads.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep a before and after example of the human voice rules, so a new draft can be compared against a real edit instead of a rule list.

- Save the fact sheet from each piece, since the next piece on the same topic reuses it.
