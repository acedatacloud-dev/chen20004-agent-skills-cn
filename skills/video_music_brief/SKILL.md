# Video Background Music Brief

Adapted from owoevan-dev/music-skill on GitHub. The original has the agent compose original instrumental music note by note and render it with sampled instruments. Muse does not render scores, so this version keeps the composition thinking and turns it into a music brief that fits a short video and the media tools Muse has.

## Start from a scene, not a genre

- Ask the user for the video topic and the feeling the music must carry, then write one scene in one or two sentences that the music has to match.

- Draw twelve unrelated words at random and link them with the request into that scene, so two briefs for the same topic come out less alike.

- Let the scene decide tempo, instruments and energy instead of copying a genre label.

## Fix the form before the notes

- Pick a form that fits the video length: a loop for a 30 to 60 second short video, a build and release for a story arc, or a steady groove for an explainer.

- Plan the sections in order: a two second intro that sets the mood, a main section under the voiceover, and a two second outro that closes cleanly.

- Mark where the music must dip under the voiceover and where it can rise in a pause.

## Write the brief with numbers

- State tempo in beats per minute, the key, the lead instrument, the bass role and the drum pattern in plain words.

- State the target loudness as quieter than the voiceover by a clear margin, and name the moments where the music must be silent.

- Keep the brief short enough to hand to a composer or a generation tool in one message.

## Check the result against the scene

- Listen to the result once with the video muted and ask whether the scene still matches.

- Check that the loop point has no click, the voiceover stays clear, and the ending does not cut off mid phrase.

- Revise the brief once with the single biggest mismatch named, instead of rewriting everything.

## What this version cannot do

- Muse does not write MIDI, does not run FluidSynth and does not master audio to a loudness target, so the original full pipeline stays on the user machine.

- The original needs sampled instrument libraries installed locally. This version only writes the brief and judges the result.

- A generated track may still carry the flat feel of stock music. When the video is the channel flagship, commission a human composer instead.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Reuse one music identity across a series so returning viewers recognize the channel in two seconds.

- Keep the music simple under narration and save the busiest arrangement for the opening three seconds.
