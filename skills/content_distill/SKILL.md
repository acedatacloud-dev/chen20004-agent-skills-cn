# Content Distill

## Confirm the inputs first

- Ask for the actual text before starting: a PDF, EPUB, TXT, subtitle file or transcript path, or an accessible plain text copy.

- Never distill from memory. Stop and ask the user for the text when there is none.

- Confirm the title, the author and the publication year for a book, or the title, the speaker and the publication date for a video, podcast or course.

- Confirm the purpose before choosing the output mode: learning and reference leans to one router skill, daily workflow use and combining across sources leans to a pack, and when unsure start with one skill.

- Suggest distilling one item first as a pilot when the user has never done this before, and batch only after the pilot works.

## Understand the whole first

- Read the whole content once and write an overview holding the main argument, the skeleton, the shared terms and a critique of what is weak or missing.

- Map chapters to timestamps for a video, to episode numbers for a podcast and to lectures for a course, so every extracted unit stays traceable to its source.

## Extract in parallel

- Pull candidate methodology units from the content, covering decision frameworks, operating procedures, calculation rules, troubleshooting steps, checklists and principles.

- Keep concepts as supporting reference only, and leave out book excerpts, reading notes and author role play, since role play belongs to a thinking distillation, not to this skill.

## Verify three ways

- Check each candidate unit against the source text, against consistency with the other units and against real world use, and keep only the units that pass all three.

- Show the user the units that passed with the reason each one passed, and ask for a light confirmation before building on them.

- Move the units that failed into a rejected file with the reason each one failed, so the audit trail stays complete.

## Decide the promotion

- Promote a unit to a standalone skill when it is complete on its own and the user will call it directly.

- Keep a unit behind the router when it only makes sense inside the larger set.

## Build capability cards

- Write one capability card per verified unit, holding what it does, its inputs, its steps, its edge cases and one worked example.

- Link the cards together and build a shared glossary, so terms mean the same thing across the whole set.

## Pressure test

- Write test cases for each card from real situations the user may face, run them, and drop or repair the cards that fail.

- Count missing runs and check numbers and units in the test results, since a card that looks right but computes wrong is worse than a missing card.

## Compile and deliver

- Compile the cards into one router skill or a pack with a router plus promoted standalone skills, and write a digest long read for the reader.

- Save the pipeline state, the overview, the verified units, the coverage audit, the glossary and the digest in one workspace folder named after the source.

## Limits

- This skill extracts methodology, not summaries and not role play.

- The original toolchain scripts are not run here, so the pipeline runs with Muse tools and workspace files instead.

- A distilled skill is a snapshot of the source as of the distillation date, and it does not update when the source changes.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [cangjie-skill](https://github.com/kangarooking/cangjie-skill) for the source of this method, including the RIA-TV++ pipeline stages, the capability card format and the single versus pack delivery modes. Read it when a stage needs its original wording.

## Alternatives for better results

- Distill the book the user is reading right now before distilling the shelf, since a fresh source tests the pipeline better than a remembered one.

- Combine cards from two sources only after each source has its own verified set, since mixing before verifying hides which source a claim came from.
