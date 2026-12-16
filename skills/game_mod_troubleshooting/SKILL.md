# Game Mod Troubleshooting

Diagnose a modded PC game that crashes, stutters or ignores inputs, by reading
logs and config files before changing anything, then fixing one variable at a
time with a backup to roll back to.

## When to use

The user reports a crash, a black screen, shader-compilation stalls, broken
key bindings, or a mod that stopped working after an update, in a game such as
an open-world title with graphics mods, trainers or custom launchers.

## Inputs to collect

- Game and mod/launcher name and exact version, from the screen or log, not memory
- GPU, driver version, RAM, resolution and the graphics settings in use
- The exact error text or crash code, and what the player was doing when it hit
- Whether it ever worked, and what changed last (update, new mod, new settings)
- The config and log file paths, if known

## Workflow

1. **Read before touching.** Open the newest crash log and the active config
   files. Note the first real error, not the last line: device-removed and
   access-violation codes, missing-file entries and shader errors point to
   different fixes.
2. **Back up first.** Copy every file you will edit to a dated `.bak` sibling.
   Never edit the only copy of a save, binding file or launcher config.
3. **Scan bindings for duplicates.** List every key bound in the config and
   check for the same key meaning two things (for example one key both
   sprinting on foot and crouching, or firing and reloading). Duplicate keys
   are a common cause of "the controls are broken" after an update. Deliver a
   binding file only after this scan passes, and state the scan result.
4. **Check the usual resource limits.** Shader cache size, pagefile, VRAM
   headroom at the chosen resolution, frame generation combined with reflex
   settings, and ray-tracing features the GPU cannot sustain. Change one
   setting per test run.
5. **Verify files, do not reinstall blindly.** Prefer the launcher's
   verify/recheck function over install/repair flows. When downloading a pack
   manually, verify its hash before extracting, and bundle every file the fix
   needs so a missing dependency does not cascade into a second failure.
6. **Test in the failing scene.** Reproduce the original crash location or
   action. A fix is only confirmed when the same scene runs clean and the
   changed control or setting behaves as intended in game.
7. **Report plainly.** State the root cause found in the log, each change made,
   the backup location, and what is still unconfirmed. Never claim a fix works
   before the user has run it.

## Checks

- No duplicate keys across on-foot and in-vehicle (or equivalent) contexts
- Backups exist for every edited file, with exact paths named
- One variable changed per test, so a regression has an obvious cause
- Version numbers come from the user's screenshot or log, not a web claim

## Deliverable

A short report: root cause with log evidence, the exact files changed and
their backup paths, the steps to apply and test, and the remaining risks.
