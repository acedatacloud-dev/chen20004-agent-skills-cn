# Travel and Food Planning

Adapted from mistlemma/travel-planner on GitHub. The original coordinates five specialist research agents to produce a travel plan with itinerary, food guide, logistics, safety tips and budget. Muse keeps the five roles and runs them with its own search tools and subagents instead of the original Claude Code setup.

## Take the trip brief first

- Ask the user for the destination, the dates, the trip length, the travel companions and the budget, plus food preferences, allergies and any hard vetoes.

- Record allergies, dietary restrictions, accessibility needs and user marked vetoes as hard constraints that override every ranking.

## Research the five areas in parallel

- Send one research pass per area: itinerary and attractions, local food and restaurants, transport and hotels, safety and culture, and budget.

- Use `browser.search` and `browser.open` for hours, prices and opening dates, and cross check every key fact across at least two sources.

- Prefer primary material such as the venue page or the transport operator page over a summary.

## Build the food guide

- List the must try dishes with where to find the best version and the price range for each.

- Cover street food areas, food markets and the best time to go, plus one cooking class or food tour when the trip allows it.

- Give restaurant tiers for budget, mid range and splurge, and name how to communicate allergies in the local language.

## Assemble one plan

- Write a day by day itinerary with the visit order, the travel time between stops and one rest window per day.

- Add a budget breakdown with daily estimates and money saving notes.

- End with safety warnings, common scams, weather notes and emergency contacts for the destination.

## What this version cannot do

- The original deploys five Claude Code subagents through its own settings file. Muse uses its own subagents or sequential passes, so the exact orchestration differs.

- Muse does not book flights, hotels or restaurants. It writes the plan and hands booking to the user or to the booking skills.

- Prices, hours and visa rules change fast. Verify each one on the day of booking and mark anything that could not be verified.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to pick one food experience per day instead of listing ten restaurants, so the plan stays usable on the ground.

- Keep a short list of backup options near each main stop, so a closed venue never breaks the day.
