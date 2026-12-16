# Xiaohongshu Operations

## Set the persona first

- Write a persona file in the workspace before creating anything, holding the account positioning, the audience, the reply tone, the words never used and the taboos.

- Read the persona file at the start of every later task and keep every title, body and reply inside it.

## Analyse the home feed

- Open the home recommendation feed with `browser.browse` and list the high interaction notes shown there.

- Ask why each high like note was recommended: name its hook, its content structure and its title pattern.

- Record reusable title skeletons, such as an emotion word plus a concrete object, and reusable structures, such as emotion conflict first, then a concrete scene, then a comment that invites readers to pick a side.

- Stop at patterns that appear in at least two high like notes, and drop one off examples.

## Analyse an account

- Read an account's recent notes with `browser.browse` and compare the high like notes against the low like ones.

- Name the positioning shift when one appears, such as a move from daily scenery to AI topics, and check whether the high like notes share a topic, a title shape and a posting slot.

- Report the gap plainly, such as pinned AI content at thousands of likes against a history of single digit likes, and say what caused it before suggesting a next move.

## Generate topic ideas

- Combine the persona file, the saved knowledge base and the platform hot topics of the day to propose five topics the user can publish.

- Give each topic a priority, an interaction hook and a three part structure, so it can go straight into drafting.

- Pause low relevance topics when one theme clearly outperforms the rest, and run that theme for a run of posts before switching back.

## Replicate a viral note

- Read the viral note link the user gives, analyse its viral factors, and write a similar note in the user's own voice with the user's own material.

- Never copy the original text verbatim and never claim the original results as the user's own.

- Generate the cover with Muse media tools and verify the text in the generated image by reading it before handing it over.

## Run comment operations

- Read the newest comments with `browser.browse` and draft replies in the persona tone, one reply per comment.

- Match near field replies to the comment in front of them instead of using generic thanks.

- Say which comment to pin and why.

## Save a knowledge base

- Save every analysis result and action as a Markdown file in the workspace, split into feed patterns, account analyses, topic ideas and actions taken.

- Read the knowledge base before the next analysis so the same lesson is not relearned and the same failed topic is not retried.

## Limits

- Muse does not automate the platform, so there is no auto publish, no auto reply and no auto login. Muse reads public pages and drafts, and the user publishes.

- Cover generation with an external image model needs a key the user supplies, so treat that as optional and use Muse media tools by default.

- Xiaohongshu methods transfer to Douyin image text notes where the formats overlap, but the two platforms rank differently, so verify a pattern on Douyin before copying it there.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [xiaohongshu-ops-skill](https://github.com/Xiangyu-CAS/xiaohongshu-ops-skill) for the source of this method, including the feed analysis, account analysis and topic ideation procedures and the comment reply examples. Read it when a procedure needs its original wording.

- [Xiaohongshu](https://www.xiaohongshu.com/) for reading public notes and feeds. Carry the note link into the browser task and verify the page loaded before quoting it.

## Alternatives for better results

- Check the user's own best performing notes first, since a format that already worked for that account beats a platform wide pattern.

- Run three titles in the same skeleton as a small test before committing a whole week to one theme.
