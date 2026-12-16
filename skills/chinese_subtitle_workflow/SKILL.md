# Chinese Subtitle Workflow

## Start from the narration script

- Write the full narration script before making subtitles, since the script is the source of truth for every line.

- Split the script into subtitle lines of at most 12 Chinese characters, with one spoken phrase per line.

- Keep numbers and key words on their own line when they carry the point of the sentence.

- Mark the lines that must stand out, such as the hook, the conclusion and any number.

## Time the lines

- Give each line a start and end time that matches the spoken pace, with at least one second per line.

- Keep two lines from overlapping, and leave a short gap at every scene change.

- Check that no line stays on screen longer than 6 seconds.

- Read the timed lines aloud once, and fix any line that feels rushed or empty.

## Proofread before publishing

- Compare every subtitle line with the narration script word for word, and fix any difference.

- Check names, numbers and dates against the sources used for the video.

- Check that the subtitle style is consistent, with white text, a black outline, bottom center placement and highlighted keywords.

- Deliver the subtitles as a plain list with timestamps, and save an SRT file in the workspace when the user asks for one.

## Limits

- Muse writes subtitles from the known script, and does not transcribe audio by itself.

- The faster-whisper tool behind the original project runs on the user's own computer only, so only suggest it when the user asks for a local tool.

- When the audio differs from the script, the script wins only after the user confirms the audio is correct.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Write the narration script first and read it aloud before recording, since clean speech makes clean subtitles.

- Use the original text alignment idea from the source project, and correct transcription errors against the script instead of trusting the machine output.
