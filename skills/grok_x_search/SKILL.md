# Grok X Search

Adapted from kgmkm/muse-grok-x-search on GitHub. The original adds X search to Muse by calling the Grok Build command line tool, which carries a built in X search function. Muse has no Grok connector, so this version keeps the read only research method and the sign in flow, and it only works when the user already has a Grok Build subscription.

## Check the prerequisite first

- Check whether the `grok` command exists in the shell before promising a search, and tell the user when it is missing.

- The search needs a Grok Build account, such as a SuperGrok or X Premium family plan, or an `XAI_API_KEY`. Eligible plans change, so check the official information when setting up.

- Never ask for the user's X password or API key in chat. Credentials stay inside the user's own environment.

## Sign in once

- Start the Grok Build device code sign in when the session has expired, and show the user the URL to open on their own device.

- Ask the user to approve the sign in with their own X account, and wait for them to confirm before retrying the search.

- When the search fails with a not signed in message, treat it as an expired session and start the sign in again, not as a broken setup.

## Run a read only search

- Keep every search read only. The search prompt forbids posting, replying, liking, reposting and following.

- Narrow the search with keywords and a date range before running it, since a scoped search took about 26 seconds in the original author's test and broader topics take longer.

- Collect each hit with its date, account, short summary and post URL, and keep the quotes minimal with the source credited.

- When Grok answers that nothing was found, say so and broaden the keywords or widen the date range, instead of inventing posts.

## Verify against the original

- Search results are summaries produced by Grok. For any important decision, open the original post through its URL and check it before quoting it.

- Separate what Grok summarized from what was verified on the original post, and label each claim.

- Keep the search frequency low, since searches consume the user's Grok Build subscription allowance.

## What this version cannot do

- This skill was not tested end to end in this environment. The Grok Build command line tool, the subscription and the sign in flow are all unverified here.

- Grok Build is in beta, so its specifications and eligible plans may change. The method here follows the original author's test from 2026-11-01.

- Muse built in search already covers Instagram, Facebook and Threads, but not X. This skill only fills the X gap, and only while the subscription is active.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use `social.search` and `browser.search` first for topics that also appear on other platforms, and save the Grok search for reactions that only exist on X.

- Pair an X reaction search with the Last 30 Days Research skill when the user wants the X view next to Reddit, YouTube and news.
