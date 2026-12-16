# Digital Human Talking Head Video

Adapted from andyhuo520/digital-human-koubo on GitHub. The original turns one photo and one sentence into a lip synced talking head video through Renoise MCP and Remotion packaging. Muse does not drive Renoise or Remotion, so this version keeps the production pipeline and the quality gates and hands the user a ready to render spec plus the video Muse can make with its own tools.

## Fix the presenter first

- Ask the user for one clear front facing photo, the presenter name and outfit, and a short voice description, and store these as the fixed persona for every video in the series.

- Keep the same face, outfit and voice across videos so the audience recognizes the presenter.

## Write the script in short segments

- Split the script into segments of 15 seconds or less, about 35 to 40 Chinese characters each, and number them in order.

- Write one sentence per segment so a failed segment can be remade without redoing the whole video.

- Mark every price, date and number in the script for a fact check before rendering.

## Set the cost gate before rendering

- State the segment count, the seconds per segment, the price per segment and the total cost, and wait for the user to confirm before rendering anything.

- Render segment one first and show it to the user, then batch the rest only after approval.

## Check every segment

- Transcribe each rendered segment and compare the words with the script, and remake any segment that drifts.

- Inspect four frames per segment for burned in subtitles, warped hands or a frozen mouth, and remake any segment that fails.

- Unify the voice across segments so volume and tone do not jump between cuts.

## Package the video

- Pick one of the five packaging styles from the original: explainer with charts, livestream sales ad with a price animation, product recommendation with picture in picture, tutorial with chapter cards or text behind the presenter.

- Add captions in the same large white text with black outline style the user already uses, at most 12 characters per line.

- Label the video as performed by an AI digital human, in the caption and on screen, before it is published.

## What this version cannot do

- Muse cannot call Renoise MCP or render Remotion compositions, so the lip synced digital human itself needs the user to run the original project or a similar tool with their own credits.

- Muse can write the script, the segment plan, the packaging spec and a short video with its own media tools, but that video is not a lip synced digital human.

- Costs in the original are paid in Renoise credits and change over time, so always confirm the current price with the user before quoting a total.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a real presenter recording when the video needs genuine emotion, and save the digital human for explainers and ads where consistency matters more.

- Keep segments short and cut on a sentence boundary so a remake never breaks the flow.
