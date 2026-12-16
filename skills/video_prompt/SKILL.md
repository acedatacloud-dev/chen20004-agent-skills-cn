# Video Prompt

Write a tight, model-aware motion prompt for AI video generation. Output is one structured, paste-ready prompt string, not the video itself.

Use when the user wants a 4-15s clip from text (T2V), from a still image (I2V), as an edit of existing footage (V2V), as an extension of an existing clip, or as a multi-shot scene in one generation. Also use for 'video prompt', 'animate this image', 'Kling / Veo / Sora / Runway prompt', a dialogue scene, lip-sync, or character consistency across shots.

## Source and verification

- Adapted from Mikefluff/skills `video-prompt`, MIT licence: https://github.com/Mikefluff/skills/blob/main/skills/video-prompt/SKILL.md
- Verified on 2026-12-06 by reading the source SKILL.md and its references: models/_index.md, beat-structure.md, camera-vocabulary.md, audio-prompting.md, i2v-prompting.md, v2v-editing.md, multi-shot.md, identity-references.md.
- Not verified: per-model prices and max durations change often, so treat the routing table below as a starting pick, not a live price list. The source repo had only 28 stars on 2026-12-06, so it is small and niche, but its prompt method was read in full and is internally consistent.
- The source's optional `--execute` runner (`python3 scripts/run.py`, vendor API keys) was NOT installed and NOT tested. Do not install or run it. See Execution in Muse below.

## Execution in Muse

- Default is prompt-only. Do not call an external video API.
- If the user explicitly asks to actually generate the clip in Muse, use Muse's own video generation with the finished prompt verbatim, respecting its limits: about 10 seconds per clip, at most 6 videos per user message. Say so if the request needs more.
- If the user asks for a specific external model (Veo / Sora / Kling / Runway) to render it, hand them the paste-ready prompt and say that rendering there needs their own account / API key in that service. Do not claim Muse rendered it on that model.
- Never print or ask for an API key in chat. An external key is optional and user-supplied only.

## The law: CHARACTER FIRST, CAMERA SECOND

Never start a motion prompt with a camera move when characters are in action. The model animates what is described first. Leading with camera renders the camera and freezes the character.

Wrong: "Slow dolly push-in on Sarah. She extends her arm angrily."
Right: character action in Beat 1/2/3 first, camera as the last sentence.

## Pipeline

1. Clarify the shot. Ask only for what is missing and would change the prompt: mode (T2V / I2V / V2V / extend / multi-shot), what happens in the 4-15 seconds, emotional beat (hook / tension / climax / breathing / resolution / setup), target model if the user has one, dialogue or sound design, POV or third-person, identity references attached.
2. Apply CHARACTER FIRST, then beat-structure the motion.
3. Pick one camera move from the exact vocabulary below.
4. Apply the mode-specific rules (T2V / I2V / V2V / extend / multi-shot).
5. Add an audio block only if the model supports native audio (Veo 3.1, Sora 2, LTX-2).
6. Add per-model rules and identity references.
7. Apply a pacing mode: narrative / action / comedy / documentary / timelapse / dialogue-scene / music-video.
8. Strip forbidden phrases.
9. Output the prompt as one fenced block, plus a 1-line note: model + mode + key conventions + pacing mode. Give the prompt in English (models parse English cinematic vocabulary best), with a short Chinese gloss of what it says when the user is writing in Chinese. Do not translate the paste-ready prompt itself into Chinese.

## Beat structure (mandatory for action shots)

Beat 1 = first 30%, Beat 2 = middle 40%, Beat 3 = final 30%. For 8s: 0-2.5s / 2.5-5.5s / 5.5-8s.

```
Beat 1 (0-Xs): [initiating action — who moves first, which body parts, how]
Beat 2 (X-Ys): [escalation, or the second character's physical reaction]
Beat 3 (Y-end): [resolution — final pose, sustained tension, or release]
Environment: [one specific environmental motion]
Camera: [one sentence]
```

- Two or more characters: describe EACH character separately within EACH beat. "They look at each other" produces synchronised statues.
- Repeated, not single. A single gesture ("he extends his arm") freezes one pose. Use repeated / continuous language: "He delivers 3-4 sharp jabbing motions, arm cycling between full extension and partial pullback, never returning to rest." Use "never fully returns / settles / stops" to force continuous interpolation.
- Body detail for emotion shots: mouth / jaw / lips, neck / throat, torso / posture, arms / hands, secondary motion (jacket, hair), breathing. Gentle shots still need gradual expression change, natural blinks, 2-3 visible breaths.
- Physical realism: name the exact equipment and its physics (edge angles, body position under load, kite-line tension, spray angle). Props stay: "cup stays in hand", "laptop screen glow continuous", "papers shift slightly with airflow".
- Total: 5-8 sentences, dense, specific, performance-first.

Forbidden phrases — replace on sight: "occasionally glance", "subtle smile", "subtle movement", "adds life", "extends an arm", "makes a gesture", "dynamic atmosphere", "performs the activity", "moves gracefully", "reacts", "looks at". Replace each with timed, body-part-specific, repeated motion.

## Camera vocabulary — use exact terms only

Dolly: `slow dolly push-in`, `slow dolly pull-back`, `fast dolly in`, `vertigo effect` (dolly zoom).
Pan / tilt: `slow pan left`, `slow pan right`, `tilt up`, `tilt down`, `whip pan`.
Tracking: `lateral tracking shot`, `leading shot`, `following shot`, `side tracking alongside subject`.
Crane / pedestal: `crane up`, `crane down`, `pedestal up`, `pedestal down`.
Orbit: `orbit 180`, `slow cinematic arc`, `fast 360 orbit`.
Aerial: `drone fly-over`, `epic drone reveal`, `large-scale drone orbit`, `top-down god's-eye`, `FPV drone dive`.
Handheld: `handheld shoulder-cam drift`, `documentary shaky motion`, `subtle handheld vibration`.
Specialty: `Dutch angle roll`, `worm's-eye tracking`, `bullet time`, `hyperlapse`, `barrel roll`, `snap zoom` / `crash zoom`, `rack focus`, `POV walk`, `speed ramp`, `freeze frame`.
Higgsfield presets (max 3 stacked): `Bullet Time`, `Crash Zoom`, `360 Rotation`, `FPV`, `Vertigo`, `Whip-Snap`, `Robo-arm`, `Speed Ramp`, `Spin Drift`, `Time Freeze`.

Rules: one camera move per shot, two layered at most. No transition language inside one shot ("cut to", "fade to", "reveal" are edit terms). Camera + emotion quick picks: hook = `crash zoom to face` / `fast dolly in` / `whip pan ending on close-up`; tension = `slow dolly push-in` / `handheld shoulder-cam drift`; breathing / resolution = `slow dolly pull-back` / `slow cinematic arc`; setup = `crane down to subject` / `epic drone reveal`; action = `following shot` / `side tracking` / `FPV drone dive`; POV = `POV walk`.

## Model router (quick pick)

- Native audio + dialogue in one pass: Veo 3.1, Sora 2, LTX-2 (open-weights).
- Still image to motion (I2V): Kling 3.0, Hailuo 02 Pro, Runway Gen-4, Pika 2.2.
- Edit existing footage (V2V): Runway Aleph, Luma Ray 3 Modify, Pikaswaps.
- Multi-shot in one prompt: Sora 2, Seedance 2.0 / 2.5.
- Character consistency: Sora Cameos, Kling Elements (4 refs), Runway Act-One, Higgsfield Soul ID, HunyuanCustom.
- Open-weights / self-host: LTX-2, HunyuanVideo 1.5, Wan 2.2 / 2.7.
- Cheap I2V with physics: Kling 3.0. Premium narrative + audio: Veo 3.1. V2V edit: Runway Aleph. Named camera presets: Higgsfield.
- Deprecations: Kling 1.6 -> Kling 3.0, Pika 1.5 -> Pika 2.2, Runway Gen-3 -> Gen-4 / Aleph, Luma Dream 1.x -> Ray 3, Veo 3 -> Veo 3.1, Sora 1 -> Sora 2.
- Defaults when the user names no model: T2V with audio = Veo 3.1, I2V = Kling 3.0, V2V = Runway Aleph, multi-shot = Sora 2.

## Audio (native-audio models only)

Three layers, at most 5 total audio elements per 8s clip: Dialogue + SFX + Ambient.

- Dialogue syntax: `Character: "line"`, prosody adverb BEFORE the quote, never inside it. Example: `Sarah, weary voice: "I told you this would happen."` No ellipsis-acting, no all-caps screaming inside the quote.
- Speech budget: at most 8s of speech per 8s clip, one speaker per beat. Beat 1 sets the speaker up physically; Beat 2 or 3 is the line. Face must be visible for lip-sync.
- SFX syntax: `SFX: glass clink, chair creak`, max 3 per beat. Name the source for diegetic sounds; say `score swells` explicitly for non-diegetic music.
- Ambient syntax: `Ambient: low bar chatter, distant` — one continuous bed per beat.
- No competing SFX during a dialogue beat. Drop ambient low under the line.

## Mode-specific rules

### T2V

Six-part build with full scene description: character action in beats, environment motion, lighting, camera last. Keep the subject, action, camera, lighting and timing in the prompt.

### I2V — motion over still

The model already sees the source frame. Do NOT re-describe appearance, lighting, setting, grading or wardrobe. Describe only subject motion, camera motion, environmental motion, and what happens that is not already in the frame.

Add a physical tether for every prop: "wine glass stays in her right hand throughout", "laptop screen glow continuous". Posture carries over from frame 0 unless stated otherwise. For first-frame / last-frame, describe HOW the transition happens (motion arc, timing, camera path), not what the end state looks like.

Overlay-heavy I2V (carousel slide / infographic / text that must survive): two sentences max, one motion verb only, cap about 80 words, 4s not 8s on Fast models. Template: `<identity in 8-15 words>, <one physical micro-verb>. Keep everything else still. Maintain the style of the image.` Quote locked text verbatim if it must stay. Strip punitive / legal / financial verdict words from the prompt body (the filter scans the prompt, not the image). Describe hand motion only, not contact with a target: "the hand holding the stamp lowers 3 cm in place once", not "taps the stamp onto the paper".

### V2V — one action verb per pass

Start with exactly one verb: Add / Remove / Replace / Relight / Re-angle / Restyle / Extend. One change per pass; chain passes, Remove before Add, Restyle and Relight last.

- Add: `Add [object] at [position]. Make it [property]. Match the existing [lighting / style / perspective].`
- Remove: `Remove [object]. Fill the area naturally.`
- Replace: `Replace [original] with [new]. Match [perspective / scale / lighting].`
- Relight: `Relight to [golden hour / dusk / overcast / neon / candlelight]. Keep [composition / props / action] unchanged.`
- Re-angle: `Re-angle camera to [low / high / over-shoulder / behind]. Keep [subject action] unchanged.`
- Restyle: `Restyle to [anime / oil painting / 1970s film]. Preserve [identity / composition].`
- Extend: `Extend the clip [N seconds] [forward / backward]. <Beat description of what happens next>.`
- Runway Aleph cap: 5s per generation.

### Extend / multi-shot

Shot-block format, style anchor LAST (one shared sentence for lighting, grade, identity):

```
Shot 1 (3s, wide): <action>
new shot:
Shot 2 (5s, close-up): <action>
match cut on [hand / eye / gesture]:
Shot 3 (2s, medium): <resolution>
Style anchor: <one shared sentence>
```

Transitions: `new shot:`, `cut to:`, `match cut on [...]`, `dissolve to:`, `whip pan to:`. Limits: Sora 2 about 3-5 shots, Seedance 2.0 up to 6 shots / 30s, Kling 3.0 Director up to 6 shots in 15s. Do not re-describe a character physically in every shot; use one label and one style anchor.

## Identity references

Name the reference, do not re-describe locked traits. Labels: `[ref:Sarah]`, `[cameo:Sarah]`, `[soulid:Sarah]`. Kling Elements: up to 4 refs, labelled by role (Character / Object / Style / Environment).

You CAN describe per shot: wardrobe, posture, expression, action, mood. You CANNOT re-describe: hair, face / eye shape or colour, body type, height, build, ethnicity, age, freckles / scars / beard. Those are locked by the ref.

Wrong: "[ref:Sarah] with long brown hair raises the wine glass."
Right: "[ref:Sarah] raises the wine glass."

## Output

- The motion prompt as one fenced block (paste-ready), with Dialogue / SFX / Ambient blocks inline if audio mode.
- `endFrameDescription` only if the shot ends in a different composition from the start.
- For multi-shot: each shot block fenced separately or in one block. For V2V: just the single-verb instruction.
- One line after: model + mode + key conventions + pacing mode.
- Offer 3 variants on request (`--variants 3`): same beat, different camera move or pacing.

## What this skill does NOT do

- It does not generate the video itself, and does not generate the still image.
- It does not write a full multi-scene storyboard or a traditional film screenplay; use a storyboarding skill for that.
- It does not call Veo / Sora / Kling / Runway / Luma / Pika / Hailuo / LTX / Hunyuan / Wan / Seedance APIs, and it does not install their CLIs or keys.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Mikefluff/skills video-prompt](https://github.com/Mikefluff/skills/blob/main/skills/video-prompt/SKILL.md) for the source SKILL.md, its reference files (beat-structure, camera-vocabulary, audio-prompting, i2v-prompting, v2v-editing, multi-shot, identity-references, models/_index) and before/after examples. Read a reference when a model or mode needs its exact grammar spelled out.

## Alternatives for better results

- Pair with `video_script_hooks` for the spoken hook and script, and `voiceover_storyboard` for shot-by-shot timing, then use this skill for the motion prompt of each shot.
- When the user only needs a Muse-generated clip, skip the external model choice and write the prompt for Muse's own video generation, keeping it to one primary action per 10-second clip.
