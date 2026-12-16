# Debate and Dual Blind Review

Adapted from tianwdong/neon-carbon-debate on GitHub. The original pairs two evenly matched flagship models for adversarial debate and dual blind review. Muse has one model, so this version runs the two sides as separate subagents with no shared notes, and the host keeps the verdict.

## Route the request first

- Send competing directions, trade offs or strategies to the debate track.

- Send a single proposal, design doc, plan or draft with no opposite direction to the review track, and never force one side to defend flaws it does not hold.

- Pin the target and its version before starting, and ask one short clarification when several candidates exist.

## Run round one blind

- Give each side the same target and the same question, with no access to the other side work.

- On the debate track, each side argues its own direction in round one.

- On the review track, each side audits the proposal alone and returns a verdict with numbered findings.

- Bar the host own bias from the round one baseline, and keep the host out of the arguments until the cross check.

## Cross feed verbatim in round two

- Hand each side the other side full round one output, word for word, with no summary in between.

- On the debate track, each side attacks the other case directly.

- On the review track, each side triages every numbered peer finding as confirm, downgrade or refute, and withdraws its own finding when the peer proves it wrong.

- Stop early only when both verdicts match, every blocking item is jointly caught with a compatible fix, and no subjective dispute or unverified assumption remains.

## Let the host decide with evidence

- Check every disputed claim against a source before accepting it, since a confident debater is not evidence.

- Write the result as a plain language brief in five parts: the decision, the strongest reason for it, the strongest reason against it, what would change the decision, and what to do next.

- For a visual review, attach screenshots of the same version to both sides, and mark visual coverage unverified when no capture is available.

## What this version cannot do

- The original uses two different flagship models. Here both sides run on the same model through subagents, so the independence is weaker and the host fact check matters more.

- Subagents cannot spawn their own subagents, so keep the debate to two sides plus the host, and do not nest further rounds inside a side.

- The method improves the quality of a decision, not the speed of making one.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use the debate track when the user is choosing between two real options, and the review track when the user wants holes found in one plan.

- Save the five part brief with the decision, so a later revisit starts from the reasons instead of rearguing them.
