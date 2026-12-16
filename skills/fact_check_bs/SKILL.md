# Fact Check a Claim

Adapted from SerhiiKorniienko/bullshit-detector on GitHub. The original is a set of agent skills that point at a viral video, article, tweet or PDF and return a claim by claim verification report with sources and a BS score. Muse does not run its Python fetch scripts, so this version keeps the verification method and runs it with Muse tools.

## Split the material into claims first

- Read the video, article or post and list every factual claim as its own line, separating what was actually said from what the speaker only implied.

- Keep numbers, dates, names and quotes as separate claims, since one wrong number can hide inside an otherwise true sentence.

- Skip opinions, jokes and predictions for now, and mark them as not checkable instead of scoring them.

## Check each claim against sources

- Search for each claim with `browser.search` and open the original source with `browser.open`, preferring the primary document, the official announcement or the raw data over a rewrite.

- Give every claim one verdict: confirmed, plausible, misleading, false or unverifiable.

- Give no verdict without a source, not even when the answer feels obvious. A claim with no source found is unverifiable, not false.

- Record the source URL and the exact words that support or contradict the claim, so the user can check the check.

## Score the whole piece

- Score the piece from 0 to 10 for how much unsupported material it contains, where 0 means every checkable claim held up and 10 means the core claims failed or had no source.

- Weight the score toward the central claims. A wrong side detail costs less than a wrong headline claim.

- Write one line per failed or misleading claim, naming the claim, the verdict and the source that contradicts it.

## Turn the report into a usable answer

- Start with the score and the one sentence verdict, then list the failed claims, then the confirmed ones.

- When the user wants to publish on this topic, refuse any claim that came back false or unverifiable, and offer the nearest verified replacement instead.

- Never soften a false verdict to protect the tone of the original piece.

## What this version cannot do

- The original ships Python scripts that fetch and transcribe video and PDF content. Muse reads pages with `browser.open` and `browser.browse` instead, and cannot transcribe audio itself.

- Login walled and paywalled pages cannot be checked from here, and their claims stay unverifiable.

- The BS score is a judgment aid for the user, not a measured prediction of how false something is.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Bullshit Detector example report](https://serhiikorniienko.github.io/bullshit-detector/examples/0.13.0/report-south-korea-ai-bubble.html) for the report format, with 60 claims from one video checked one by one.

## Alternatives for better results

- Check the two or three claims the audience will repeat before checking the rest, since those decide whether the piece spreads.

- Keep a log of checked claims so the same viral claim is not rechecked from scratch next time.
