# Health Data Review

Adapted from freakyflow/garminskill on GitHub. The original syncs Garmin Connect data into daily markdown files. Muse cannot run its sync script or log into Garmin, so this version keeps the daily snapshot structure and reads data through the health connectors Muse already has.

## Take a daily snapshot

- Read sleep, steps, resting heart rate, heart rate variability, stress, body battery and training readiness from the connected health source.

- Write the snapshot as one dated markdown file in the workspace, with one section per area and only the sections that have data.

- Record sleep in stages where available: deep, light, REM and awake, plus the sleep score.

- Record activities with name, duration, distance, calories, average and max heart rate, pace and training effect where available.

## Read the snapshot against a baseline

- Compare the last 7 days against the 30 day average for sleep duration, resting heart rate, heart rate variability and steps.

- Flag a change only when it moves clearly off baseline for two or more days, not on a single odd night.

- Pair a flagged change with its likely context from the same period, such as late nights, heavy training or illness, and mark the link as a guess when the data cannot prove it.

- Keep the read short: what changed, how much, and what to watch next.

## Plan the next week from the data

- Set one sleep target and one activity target for the week, both inside what the recent baseline shows is realistic.

- When readiness is low two days in a row, cut the activity target instead of pushing through it.

- When sleep is short three nights in a row, fix the bedtime before adding training.

## What this version cannot do

- The original syncs Garmin data with a Python script and a Garmin account. Muse does not run that script, and this version reads only from Apple Health or Health Connect through the connectors below.

- This skill organizes and explains health data. It gives no diagnosis, no treatment advice and no medical recommendation. A symptom or a worrying number goes to a clinician, not to this skill.

- A single day of data proves nothing. Trends need at least two weeks of steady recording.

## Available connectors

- [Apple Health](/opt/hatch/connectors/apple_healthkit/CONNECTOR.md) for iPhone synced health metrics, sleep and workouts.

- [Health Connect](/opt/hatch/connectors/google_health_connect/CONNECTOR.md) for Android synced health metrics, sleep and workouts.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Sync the snapshot on the same schedule as the monthly money review, so health and money trends are read together once a month.

- Keep the snapshot files in one folder, since a month of daily files is what makes the baseline honest.
