# Translation Workflow

Adapted from mylc2010/sci-translation-skill and 3060226349kk-cmd/en-zh-max on GitHub, with subtitle handling from pufan717/srt-proofread-translate. The first project is a Chinese to English academic translation and review workflow built around an author approved glossary, the second is an English to Chinese workflow built on fifteen methods from Ye Zinan, and the third is an agent skill for proofreading and translating SRT subtitles with only the Python standard library. Muse runs the method with its own reading and writing tools, not with the original scripts.

## Choose the direction and the tier

- Detect the source language and the target language before translating, and confirm both with the user when the text mixes languages.

- Pick a tier by size: a few sentences stays in chat, one document gets the full revise and check pass, and a whole book gets chapter by chapter handling with a running glossary.

- Record the domain, the target reader, and the spelling preference in one context line, and mark unknowns as unknown.

## Lock terminology before translating academic Chinese to English

- Scan the whole manuscript first and extract project names, methods, datasets, metrics, and every abbreviation with its full form.

- Hand the user a review table of Chinese form, context, approved English, abbreviation, and disputed items, and wait for explicit approval.

- Translate nothing formal until the table is approved, and never treat an external lookup as approval.

- Use one approved English term per concept across the abstract, body, figure captions, tables, and appendix.

- Keep negation, conditions, quantities, comparisons, and causal claims exactly as strong as the source, and never upgrade possible to proven.

- Keep numbers, units, symbols, citation keys, and formulas unchanged, and list suspected source errors separately instead of fixing them silently.

## Translate English to Chinese against the translationese checklist

- Understand the sentence fully before drafting, and decide its type and freedom level first.

- Break long English attributive clauses into short Chinese clauses, and put modifiers before the noun they modify.

- Replace nominalized abstract subjects with concrete Chinese subjects where the source allows it.

- Run a final pass for translationese signals: chains of 的, passive voice, all purpose verbs, preposition heavy phrasing, dense pronouns, and overlong clauses.

- Deliver the translation with the English alongside it for documents, so the user can check any line.

## Translate subtitles with timing intact

- Proofread the source subtitle text first, and fix transcription errors before translating.

- Keep every subtitle line inside its original time span, and split long lines at natural pauses.

- Keep names, places, and repeated terms identical across the whole file by checking them against one list.

- Produce the translated file in the same SRT format with the same numbering and timestamps.

- Check the finished file by reading it back line by line against the source.

## Verify before delivering

- Compare the translation with the source sentence by sentence, and fix only problems with evidence.

- Check every number, date, name, and unit against the source, because these drift most often.

- Read the translation once as a stranger and ask whether each sentence reads as natural target language.

- List what was checked and what was not checked in the delivery message.

## What this version cannot do

- The source skill scripts were read, not run, so glossary gate checks and machine checks are done by reading text, not by running the original scripts.

- Muse runs as one agent here, so review is serial self review, and the delivery must say so instead of claiming independent multi agent review.

- The academic method was built for computing, medicine, and engineering papers, so legal or literary texts need their own terminology pass.

- Translation promises no AI detection outcome, and no claim about detection scores belongs in a delivery.

## Available connectors

- [Google Docs](/opt/hatch/connectors/google_docs/CONNECTOR.md) for reading a source document or writing a finished translation when the user works in Docs.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Translate a short sample first and confirm tone and terminology with the user, then run the full document.

- Ask the user for an existing glossary or a past translation they liked, and match its terms before drafting.
