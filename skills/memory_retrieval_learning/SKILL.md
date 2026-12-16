# Memory Retrieval and Learning

Adapted from lyndonkl/claude on GitHub. The original is a skill for evidence based learning plans built on spaced repetition, retrieval practice, interleaving and elaboration. Muse keeps the full workflow and runs it with files and checklists instead of the original template and evaluator files.

## Define the goal and the timeline first

- Ask the user what must be learned, by when, and how much time is available each day, and write the success test in one sentence.

- Break the material into learnable units small enough to test in one session.

- Fix the schedule before the first session, with new material in the morning and reviews in the afternoon or evening.

## Schedule reviews on increasing intervals

- Review each unit after 1 day, then 3 days, then 7 days, then 14 days, then 30 days, and extend the interval only after a successful recall.

- Review a failed unit sooner, and reset its interval when it cannot be recalled at all.

- Expect 20 to 40 percent forgetting between reviews. That range is the sweet spot, not a failure.

## Test instead of rereading

- Build active recall into every session with flashcards, practice problems, mock tests or self quizzing.

- Never count highlighting or rereading as study time.

- Mix topics inside a session instead of blocking all of one topic then all of the next, and connect each new idea to something the user already knows.

## Track progress and adjust

- Keep a checklist of the five steps and log what was difficult after each session for extra review.

- Measure retention with self tests and move the review sooner when performance drops.

- Use the common patterns for the domain: exam prep spends about 60 percent of time on first learning, 30 percent on spaced review and 10 percent on mock exams, while language learning adds ten new words a day plus the words due that day.

## What this version cannot do

- The original ships template, methodology and evaluator files. This version keeps the workflow and the intervals, and tracks progress in a plain workspace file.

- Muse does not send reminders on its own. Set a scheduled check in when the user wants to be reminded of due reviews.

- Spaced repetition improves retention but does not replace practice. A skill that needs doing must still be practiced, not only reviewed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Study the hardest unit first in the morning, when alertness is highest.

- Retire a flashcard only after five successful recalls, and keep mnemonics for the items that keep failing.
