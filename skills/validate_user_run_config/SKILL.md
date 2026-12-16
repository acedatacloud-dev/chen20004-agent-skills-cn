# Validate User Run Config

## Ground the mapping before you write

- Use this method whenever you deliver a config file, a key binding file or a script that the user will place or run on a machine you cannot operate directly.

- Read the current file, the in app controls page or the source documentation before you assert what a key, setting or hash means.

- Ask for a screenshot or the exact error text when the mapping is not visible in a source you can check, and mark the mapping unconfirmed until you see it.

- Check the current version of the app or launcher before you build a workaround, because a newer version may already contain the fix. The version in the user's own screenshot outranks a web claim about the latest release. Never assert a version is the latest from search results alone, and name the source and date when a latest version claim matters.

- Inventory the keys that never appear in the file before you edit or diagnose. List the host app hardcoded keys, the game or app native actions for tap, hold and double press, and every installed mod or add on hotkey, from the current version documentation for each one. A key can be conflict free inside the file and still collide with a native or mod action outside it.

## Scan the finished file for conflicts

- Run the scan with `muse.exec` on the exact final file you are about to attach, after every edit, including a one key swap the user asks for mid conversation. A scan of an earlier version and a scan done from memory do not count, and do not attach the file until the tool output is in front of you.

- Invert the whole file mechanically, so the output lists each physical key or button once with every action it triggers, and lists each setting once with every value the file assigns it. Scan the inherited lines you did not change as well as the lines you edited, because a conflict usually hides in an untouched line that already carried the key you just reused.

- Read the inverted list context by context, such as on foot, in a vehicle, in an aircraft and in menus, using the current version source for what each action means in each context. Two actions on one key are a conflict when both can fire in the same context and the user did not ask for that pairing, even when each action looks harmless in a different context.

- Classify every remaining multi action key before delivery as an intended combo the user asked for, a pairing that cannot fire together, or a conflict to remove. Classification covers the whole file, even though the delivery scan block below reports only the changed keys.

- Add the native and mod keys to the inverted list as extra lines, so each physical key shows file actions and outside actions together. For a toggle key shared by the host and a mod, work out the parity before delivery: what each press flips, which close method leaves the state flipped, and the open and close rule that cancels out. State that rule in the delivery, not after the user hits it.

- When a symptom appears after a mod or add on is installed, check the native and mod inventory before you blame the file for not loading. A shared toggle key explains a control that changed meaning better than a load failure does, and the wrong first diagnosis sends the user checking settings that were never wrong.

- Diff the finished file against the previous version and read every changed line before delivery.

- Verify each file hash and file size against its source before you tell the user a download is correct or corrupt.

- Fix every conflict the scan finds, then run the mechanical scan again on the corrected final file and read its full output before you attach it.

## Deliver with a way back

- Give the exact placement path and the restart step.

- Tell the user to keep a backup of the file being replaced so a bad version can be undone in one step.

- State the scan result in the delivery message itself as one short block, in this shape: scan of the final file, each changed key with every action it triggers per context including native and mod actions, the intended combos among the changed keys, and whether any same context conflict remains. Keep it to the changed keys and their collisions so the block stays short enough to actually send. A delivery with no scan block has not passed this check, even when the scan was run and mentioned in private work the user never sees.

- Give every delivery a distinct identity the user can tell apart from the last one with the same file name, such as a dated version tag in the message plus the file size or the first characters of its hash. Tell the user to delete or rename the earlier download before placing the new one, and to confirm the overwrite prompt or the new modified time at the placement path.

- When the user reports the old behavior after a delivery, do not assert they failed to overwrite the file. Verify placement first, through a screenshot of the folder, the file modified time or size, or a read only check pack that reports the placed file hash, and only then resend. Resending the identical file under the identical name proves nothing about which copy is in use.

- Give one test for each context the changed key touches, not only the context the user asked about, so a key moved for driving is also tested on foot when it does something there.

- State plainly what remains unconfirmed until the user reports back.

- Regenerate any cheat sheet or summary derived from the config from the final scanned file, label it with the config version tag it matches, and say which earlier sheet it replaces. A derived sheet built from an older config or an unverified app version teaches the wrong keys with confidence.

- Own a fault in a delivered file in the same reply that ships the correction, without making the user diagnose it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ship a read only check pack that writes a report file when the user would otherwise have to send several screenshots.

- Bundle every file a fix needs into one offline package when the user machine cannot reach the download source, instead of sending the user to an online repair flow.
