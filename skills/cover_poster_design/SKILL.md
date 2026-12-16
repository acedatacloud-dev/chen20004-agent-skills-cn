# Cover and Poster Design

## Start with one sentence

- Take one sentence from the user as the brief: the topic, the audience and the feeling the post should leave.

- Expand the sentence into an outline before generating any image, with one page per idea and a line of text per page.

- Keep the outline to at most 15 pages, and cut the weakest pages before generating, since a short set that holds together beats a long set that drifts.

## Design the cover first

- Generate the cover with Muse media tools, matching the user's personal style in palette, type treatment and layout.

- Put the key words on the cover in large type and verify the text in the generated image by reading it, since wrong text on a cover is the most common failure.

- Regenerate the cover when the text is wrong or the style drifts, and say what changed in the new version.

## Batch the content pages

- Generate the content pages after the cover is confirmed, keeping the same palette, the same font treatment and the same layout grid across the whole set.

- Write a custom description per page before generating it, since a page with its own description comes out sharper than a page generated from the outline alone.

- Regenerate individual pages the user is not happy with instead of redoing the whole set.

## Check the set as a whole

- Lay the cover and the content pages side by side and check that the style holds, the text is accurate on every page and the order reads as a story.

- Fix ordering by moving pages, not by regenerating them, and keep the page that carries the payoff in the position the cover promised.

## Limits

- Muse generates images with its own media tools, so no external image model, no Docker setup and no invite code is needed.

- Text rendering in generated images is not always accurate, so every page needs a read through before publishing.

- This skill designs the post, and the user publishes it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [RedInk](https://github.com/HisMax/RedInk) for the source of this method, including the one sentence to outline to cover to batch pages workflow. Read it when a step needs its original wording.

## Alternatives for better results

- Build a style reference from the user's own best performing covers before generating a new set, since a style that already worked for that account beats a new look.

- Write the cover text by hand when the generated text keeps coming out wrong, since a short accurate cover beats a pretty wrong one.
