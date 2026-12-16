# Dashi PPT

## When to use this skill

- Use this skill when the user asks for a PPT, a slide deck, a report deck or a roadshow deck.
- Use this skill when the user wants a deck they can keep editing and export as a real editable PPTX file.
- Use this skill when the user wants a workplace deck such as an industry report, a project review, a competitor analysis, a trend report or internal training.
- Do not use this skill for a talk or keynote that only needs a beautiful web deck with a presenter mode, since that is the guizang_ppt skill instead.

## Clarify before starting

- Ask which visual theme the user wants before building anything.
- Ask whether the user needs images or video in the deck.
- Ask for the title, the audience, the page count and the one conclusion the deck must land.
- Do not pick a theme for the user unless the user says to decide everything.
- When the user only says the content is free to invent, invent only the content and still ask about theme, page count and media.
- Default to about 10 pages when the user gives no page count, and never fewer than 8.
- Record the confirmed choices and the assumptions in the delivery note.

## Choose a theme

- Offer the 12 themes with a short fit line for each, so the user can pick.
- theme01 light neumorphism fits product introductions and company reports for startup teams and product managers.
- theme02 glowing violet green fits tech launches and AI, self driving and robotics topics for founders and tech leads.
- theme03 dark and light code fits technical proposals and developer conferences for engineers and tech managers.
- theme04 glass candy fits young brands and consumer products for brand teams and designers.
- theme05 spectrum chart fits data reports and market analysis for data analysts and consultants.
- theme06 dark atlas fits dense data and strategy analysis for strategy teams and investors.
- theme07 cold white research fits research reports and white papers for research institutes and consulting teams.
- theme08 black gold lab fits premium launches and brand proposals for premium brands and creative directors.
- theme09 deep blue magazine fits brand stories and people interviews for PR teams and media editors.
- theme10 gold index fits finance data and investment reports for investment firms and financial analysts.
- theme11 high energy growth fits growth reviews and business plans for founders and growth teams.
- theme12 sonic neon fits music, entertainment and trend events for entertainment brands and event planners.
- Do not pick theme10 on your own, and use it only when the user names it or when the content is strongly finance related.
- Keep one theme for the whole deck and never switch themes halfway.

## Plan the content

- Write a content plan first with a title, a goal, an audience, a page count and one core message per page.
- Give every page one main message and one page role such as cover, contents, metric, trend, comparison, process, risk or closing.
- Put the single core conclusion on each page in words, and keep supporting facts tied to that conclusion.
- Rewrite any chart insight text to match the new data, and never leave a default conclusion behind.
- Write all copy in the language the user speaks, and overwrite every default Chinese line when the deck is in another language.
- Check that no template default copy remains in the deck, such as unrelated brand names, roadmap filler or end of report lines.
- Build a narrative arc of hook, context, core, shift and takeaway when the user has no outline.

## Build the deck

- Build each logical page with 3 template variants plus 1 bespoke variant.
- Keep the 3 template variants structurally different from each other, and do not reuse the same structure with only a page number changed.
- Design the bespoke variant from the page goal, the audience, the narrative role and the current theme, and keep it inside the theme color, font, spacing and chart language.
- Fill only the copy fields the layout exposes, and leave decorative slots empty instead of filling them with invented text.
- Use short words, short lines or numbers for display and metric fields.
- Use only line breaks and bold or italic emphasis inside HTML copy fields, and never add free HTML.
- Deliver the deck as an HTML deck artifact the user can open, read and ask to change.
- Let the user edit by telling Muse what to change, and apply each change with artifact edit calls.
- Keep one deck per request in its own folder, and never reuse an old deck or an old plan file.

## Deliver the format the user asked for

- Default to the HTML deck when the user says make a PPT or make slides.
- Deliver a PPTX file only when the user explicitly asks for PPTX, PowerPoint, editable PPTX or export to PPTX.
- Produce the PPTX with the artifact export or the documents skill, and hand over the file path or the download result.
- Produce a PDF only when the user asks for PDF.
- Tell the user the theme, the page count, the assumptions made and the file locations in the delivery note.

## Check the result

- Check the deck against the user goal, the confirmed choices and the stated assumptions.
- Check that every page serves the whole deck, and that titles, body copy, data and chart insights agree with each other.
- Check that no page is blank, repeated, off topic or filled with unrelated template copy.
- Check that every image the deck references exists and is used at most once per deck.
- Fix any failing page by changing its copy, data or media, or by rebuilding that page, then check again.
- Do not call the deck done until the checks pass.

## Pick between this skill and guizang_ppt

- Pick this skill when the user needs a real editable PPTX file, a workplace report deck, or 12 themes to choose from.
- Pick guizang_ppt when the user needs a single file HTML web deck for a talk or keynote, with a magazine or Swiss style and a presenter mode.
- Pick guizang_ppt when the user says magazine style, Swiss style or horizontal swipe deck.
- Do not mix the two skills in one deck, since each one owns its own templates and visual language.

## Optional local route

- The original project also ships a local generator that the user can run on their own machine.
- That route needs Node.js 20 or later, npm, and Chrome or Edge for PPTX and PDF export.
- The install command is `npx dashi-ppt-skill@latest`.
- Treat that route as user run and optional, and only mention it when the user asks for the original console or one click PPTX export.
- Never run the generator or install its dependencies on the user behalf without the user asking for that step.

## Verified and not verified

- Verified by reading the source README.md and skills/dashi-ppt/SKILL.md at version 0.4.14, under the AGPL-3.0 license.
- Verified the 12 theme names with their fit and audience lines, the clarify first workflow, the 3 template plus 1 bespoke rule, and the HTML default with PPTX only on explicit request rule.
- Not verified by running the generator, since the local Node pipeline was not installed or executed here.
- Not verified the README counts of 1020 layouts and 8576 controls beyond the README claim.
- Not verified the local preview server or the export service, since Muse delivers through artifact tools instead.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading the source repository and checking for updates.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Dashi PPT Skill](https://github.com/chuspeeism/dashi-ppt-skill) for the source method, the theme list and the optional local generator. Carry the user task into the skill and verify the theme and export rules there before building.

## Alternatives for better results

- Use the guizang_ppt skill when the deck is a talk or keynote and the user wants a magazine or Swiss web deck with a presenter mode.
- Use the documents skill when the user only needs a plain editable PPTX with no theme system.
- Ask the user for their source document up front when one exists, since a real document beats an invented outline.
