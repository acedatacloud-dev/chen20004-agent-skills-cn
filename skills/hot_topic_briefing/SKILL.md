# Hot Topic Daily Briefing

Adapted from KKKKhazix/AIHOT on GitHub. The original is a self hosted site that finds hot topics and writes a daily briefing on its own. Muse does not run that site, so this version keeps the editorial pipeline and runs it with Muse tools on the topics the user cares about.

## Fix the sources and the standard first

- Ask the user which field the briefing covers and list the sources that count for it, mixing official announcements, major outlets and social discussion.

- Write the selection standard in plain words before collecting anything, and keep it fixed for the whole run so the picks stay comparable.

- Never add a source mid run to rescue a thin day.

## Collect and remove duplicates

- Gather items with `browser.search` and `social.search`, and open the full text with `browser.open` for anything that might make the cut.

- Record the date, the outlet or author and the URL for every item.

- Treat an official announcement, ten rewrites of it and a day of social argument as one event, not eleven stories.

## Score each event twice

- Score each event independently on two passes: once for importance to the audience and once for how widely independent sources are talking about it.

- Count hotness by event, not by article. Inside 48 hours, each independent source counts once, and the contribution halves after 24 hours.

- Keep an item only when it passes the threshold on both passes and is not a repeat of something already selected.

## Group and write the edition

- Group related reports into one event and write one Chinese title and one short summary per event, with the source links attached.

- Order the edition by event hotness, and put the single most important event first.

- Publish the edition on a fixed schedule, daily in the morning, with a weekly edition assembled from the daily ones.

## Turn a hot event into a video idea

- For the top one or two events, add a hook, an angle and a 30 to 60 second script outline in the same edition.

- Skip any event whose facts cannot be verified, and move to the next event instead of guessing.

## What this version cannot do

- The original runs on Docker with Node.js, PostgreSQL and a model API key. This version has no server, no database and no stored key.

- Muse cannot watch sources continuously. It runs the pipeline when asked or on a schedule the user sets, and each run starts fresh.

- The 18 demo sources in the original are overseas AI news. Replace them with sources for the user field before trusting the output.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [AIHOT](https://aihot.news/) for the live example of the briefing format. Read one edition to see the title, summary and event grouping style before writing one.

## Alternatives for better results

- Run a short sweep for velocity first, then spend the deep scoring pass on the five to ten events with the strongest momentum.

- Keep a log of past editions so the same event is not picked twice on consecutive days.
