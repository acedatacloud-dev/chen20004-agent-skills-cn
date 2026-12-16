# Web Scraping with Scrapling

Adapted from D4Vinci/Scrapling on GitHub. Scrapling is a Python web scraping framework with stealth fetching, smart element tracking, spider templates and built in export to JSON, JSONL, CSV and XML. Muse does not have Scrapling installed and does not run unreviewed scraping code, so this version keeps the method and uses Muse tools first, with Scrapling only as a reviewed script for repeat work.

## Start with Muse tools

- Use `browser.open` for a single public page and `browser.search` for finding pages, since most one off reads need no code at all.

- Use `browser.browse` for pages that need JavaScript, a login or interaction, and carry the exact URL and the fields to read into the browser task.

- Record the URL, the date and the exact value for every fact, and never present a price, a stock level or a date you did not read on the page.

- When a page blocks automated reads, stop and report the block. Do not try to bypass it.

## Design a repeat extraction

- Use a script only when the same pages need reading on a schedule, such as a daily price check or a weekly trend pull.

- Define the fields first: page URL, the element to read, the value to keep and the output format, such as one JSON object per page.

- Keep the run small and polite: one request at a time, a delay between requests, and a clear user agent that identifies the run.

- Respect robots.txt and the site terms. Treat a page that says no scraping as out of scope.

- Never use scraping to bypass a paywall, a login wall or an access control, and never collect personal data such as private messages or non public profiles.

## Write and review the script

- Write the script in the workspace under a clear name, and read it back in full before running it.

- Keep the script to the standard library plus Scrapling, with no credentials, no proxy secrets and no hidden network calls.

- Test it on one saved page first, then on one live page, and check the output against the page by hand before scheduling it.

- Save the output with a date in the filename, so a later run can compare against the previous one.

- When the page layout changes, fix the selector in the script and note the change, since selectors break silently and produce wrong data.

## Present the result

- Give the user a short table of values with dates and source URLs, and flag any value that moved since the last run.

- Keep raw HTML out of the reply. Deliver the extracted values only.

- When a value looks wrong, say so and show the page it came from, instead of smoothing it over.

## What this version cannot do

- Scrapling is not installed in this environment. Installing it and running its MCP server is a setup step the user must approve, and the script must be reviewed first.

- Anti bot bypass is the upstream project claim, not a verified capability here. Do not rely on it and do not use it to defeat a site protection.

- This skill does not replace the live page check skill for one off price or stock questions. Use that route first when the question is about one product today.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Pair a scraping run with the Last 30 Days Research skill when the user wants both the numbers and what people say about them.

- Use the shopping skill for product prices first, since it already covers catalog search and verified offers.
