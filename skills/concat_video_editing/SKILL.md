# Concat Video Editing

Adapted from jub0t/Concat on GitHub. Concat is a free open source video editor for macOS, Windows, Linux and Android, with auto captions, voice isolation, text to speech, background removal, keyframes and export up to 4K 60 frames per second. It ships a built in MCP server that other agents start with `concat --mcp`. Muse has no MCP install path, so this version keeps the editing method and splits the work: Muse writes the edit spec and the short clip, and the user runs Concat on their own machine for the full edit.

## Plan the edit first

- Ask the user for the goal of the video, the length and the platform before cutting anything, and write the answers into a short brief.

- Write the edit spec as a timeline: hook in the first three seconds, one idea per segment, a caption line per segment and a closing call to action.

- Keep captions to one short line each, no more than 12 Chinese characters per line, with key words bold or highlighted.

- Pick the export target before editing: vertical 9 to 16, 1080 by 1920, H.264, up to 4K 60 frames per second.

## Make the short clip in Muse

- Use `media.generate_video` for a generated short clip when the video is made from a script and images, and keep it to the length the user asked for.

- Use the artifact tools to build a review page when the user needs to check the script, the captions and the cover before export.

- Attach the finished clip and the cover image to the reply, and name the files so the user can find them again.

- Never claim a clip is edited in Concat when Muse generated it. Say which tool made it.

## Hand over a Concat edit spec

- Write the spec as a file in the workspace with one section per timeline segment: start time, end time, media, caption text and transition.

- Include a caption file with the full subtitle text in order, so the user can import it or paste it into Concat auto captions.

- Include a checklist for the Concat run: import media, cut to the spec, run auto captions in the spoken language, style captions large with a dark outline, add one transition per segment change, export vertical 9 to 16.

- Tell the user where to get Concat, from the website or from GitHub Releases, and that it needs no account and adds no watermark.

## What this version cannot do

- Muse cannot drive Concat directly. The `concat --mcp` server is for Claude Code and other MCP clients, and Muse has no way to install or connect it here.

- Muse cannot open a Concat project file or edit a timeline inside the app. The handover is a written spec plus media files, not a live edit.

- Concat is in beta. Tell the user to save often and to report bugs to the project when something breaks.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Concat](https://concatapp.com/) for downloads and system requirements. Tell the user to pick the build for their machine from the website or from GitHub Releases.

- [Concat on GitHub](https://github.com/jub0t/Concat) for releases, the MCP setup doc and issue reports. The MCP doc is written for Claude Code and other MCP clients, not for Muse.

## Alternatives for better results

- Use a generated clip for fast drafts and Concat for the final cut, so the user reviews the idea before spending edit time.

- Keep one spec file per video in the goal workspace, so a later run can reuse the hook, caption style and closing line that worked.
