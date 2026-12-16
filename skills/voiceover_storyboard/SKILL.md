# Voiceover Video Storyboard

## Start from the script as truth

- Take the narration script as the ground truth for words and timing, and treat the finished voiceover audio as the track the visuals lock to.

- Trim filler words, repeated takes and long pauses only where the script has no matching words, and never cut a word the transcript misheard.

- Split the script into semantic beats, one idea per beat, and time each beat from the script at a natural reading pace before assigning any visual.

## Build the shotbook

- Write one shot per beat in a shotbook file, with the spoken line, the time range, what is on screen, the motion direction and the subtitle text.

- Give every sentence at least one visible change, since a text only shot with nothing moving is a slide.

- Use dynamic word cards for key lines, evidence screenshots for claims, slow camera push or pull for still images and line drawing schematics of icons plus boxes plus arrows for text only shots.

- Frame a single video inside one themed border, such as a browser window, a film strip or a blueprint, and keep one border style per video instead of faking a player.

- Change the chapter colour and motif when the chapter changes, so the viewer can feel the structure.

- Lay out each shot on a 12 column grid with a minimum type size, and check that no two bounding boxes overlap before handing the shotbook over.

## Do the first shot first

- Build one sample shot with its full motion and subtitles and show it to the user for confirmation before building the rest.

- Ask only whether to do the whole video or shot by shot after that confirmation, and then finish the remaining shots in the confirmed style.

## Run the triple acceptance

- Check the script match first: every spoken word appears in the subtitles and nothing extra was added.

- Check the motion second: every shot has a named movement and no shot sits still.

- Check the subtitles third: large white text with a black outline, at most 12 characters per line, keywords highlighted, timed to the voice.

- Fix any failed check before delivering, and list the checks that passed in the handover.

## Limits

- Muse does not render video, so the shotbook is a build spec. Render it in Concat or CapCut on the user's machine.

- Muse does not transcribe audio itself, so subtitle timing comes from the script the user wrote, not from listening to the track.

- The original project renders with Remotion and 108 motion cards on the user's machine, and that pipeline is not available in Muse.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [video-talkcraft](https://github.com/Vincentwei1021/video-talkcraft) for the source of this method, including the motion card gallery, the layout rules and the acceptance checks. Read it when a shot needs a motion recipe.

## Alternatives for better results

- Record the voiceover before storyboarding, since real pacing beats estimated pacing for subtitle timing.

- Cut any shot that only decorates the words, since a shot that adds no meaning is a slide with motion.
