# Social Media Research

Adapted from ScrapeCreators/social-media-research-skills on GitHub, which ships 13 workflow skills on top of the ScrapeCreators API. Muse does not have that API connected here, so this version keeps the 13 workflows and replaces the data layer with Muse tools. No API key is needed for the core run. The ScrapeCreators API stays an optional upgrade that needs the user's own key.

## Pick the workflow

- Match the user request to one workflow before gathering anything. Outlier posts need a baseline. Comment mining needs a post with comments. Competitor research needs named accounts. Trend discovery needs a niche.

- When the request mixes workflows, run them in this order: find outliers, read transcripts, mine comments, then write the playbook.

- Tell the user which workflow you picked and what it will produce, so a mismatch surfaces before the work starts.

## Find outlier posts

- Pull a creator's recent public posts with `browser.browse` on the platform or `browser.open` on the profile page, and record views, likes, comments and shares for each post.

- Calculate the account's own baseline as the median engagement of its recent posts, then flag posts that beat the baseline by a wide margin.

- Judge a post against its own account, not against other accounts. A small account's best post teaches more than a big account's average post.

- For each outlier record the hook in the first three seconds, the format, the topic and the source URL, then write the repeatable pattern in one sentence.

## Read transcripts and mine comments

- Open the video or post with `browser.open` and read the transcript or the caption before judging it, so claims come from the material and not from the thumbnail.

- For comment mining, read the top comments and sort them into questions, objections, pain points, buying intent and exact audience language.

- Quote comments and hooks verbatim and keep the source URL with each quote, so the user can check the wording.

- Never invent engagement numbers or quotes. When a page does not expose a number, say so.

## Research competitors and trends

- Pick two to five named competitors and compare the same measures for each: posting cadence, formats that work, topics that repeat and hooks that open their videos.

- Write the comparison as a short brief with content pillars, gaps and one recommendation per competitor.

- For trend discovery, sweep `social.search` and `browser.search` for the niche, then group the hits into topics, sounds, formats and hashtags with one example each.

## Turn findings into a playbook

- End every run with an artifact the user can reuse: an outlier table, a hook swipe file, a competitor brief or a trend brief.

- Put the source URL on every row of a table and every quote, so nothing in the playbook is unverifiable.

- Keep the playbook short. Ten good rows beat fifty unranked ones.

## What this version cannot do

- The original skills call the ScrapeCreators API for bulk feeds, transcripts and ad libraries. Muse has no key for that API here, so bulk pulls and ad library teardowns are limited to what the public pages show.

- Logged in or private data is out of reach. Only public posts, profiles and comments are in scope.

- Do not promise a key or an account the user does not have. When the user supplies a ScrapeCreators key, keep it in the secure connection flow and never write it into a skill or a file.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Douyin Creator Platform](https://creator.douyin.com/) for creator trends, hot topics and the logged in account's own performance. Carry the handles and the date window into the browser task and verify the numbers on the page itself.

## Alternatives for better results

- Run the outlier workflow on the user's own account first, since their own best posts reveal what their audience already rewards.

- Pair a trend brief with the Last 30 Days Research skill when the user wants both what is trending and what people actually say about it.
