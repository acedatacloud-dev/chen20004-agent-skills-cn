# PC Build Config

Build a complete PC parts list from a budget and a purpose, with compatibility checks and prices verified against current sources.

## When to use

The user gives a budget and wants a PC configuration, or wants to check whether a parts list fits a budget, or wants to compare two builds at the same budget.

## Inputs to collect

Ask for what is missing before picking parts. Do not guess these.

- Budget amount and currency, and whether it includes monitor, keyboard, mouse and operating system
- Purpose: gaming, office, video editing, 3D rendering, AI and local models, or mixed use
- Target: resolution and frame rate for gaming, or software names for work use
- Parts to reuse, if any, with exact model names
- Region and preferred stores, since prices differ between China and overseas
- Any hard limits, such as a brand preference, a small case, quiet operation, or no RGB

## Workflow

1. Confirm the budget and purpose, then restate the total budget and what it must cover.
2. Check current prices with browser.search and the shopping skill. Never invent a price. Every price carries its check date and its source. If a price cannot be verified, mark it as unverified and do not include it in the total.
3. Pick parts in this order: CPU, GPU, motherboard, RAM, storage, power supply, case, cooling. Keep one clear priority: spend where the purpose needs it, save where it does not.
4. Check compatibility before presenting anything:
   - CPU socket matches the motherboard chipset
   - RAM type is DDR4 or DDR5 as the motherboard requires, and capacity fits the board
   - Power supply wattage covers CPU plus GPU plus headroom, at least 100W above the estimated load
   - GPU length fits the case, cooler height fits the case
   - Storage interface matches the board, NVMe or SATA
   - The board has enough fan headers and USB ports for the case
5. Present the parts list with one line per part: part, exact model, verified price, source. Show the total, the amount over or under budget, and one cheaper and one stronger alternative for the CPU and the GPU.
6. Add a short build note: what to check on arrival, BIOS update needs, and anything that needs a separate purchase such as thermal paste or extra fans.

## Rules

- Prices change fast. A quote is good only for the day it was checked. Say the date.
- Never recommend a part whose price was not verified that day.
- Never promise a frame rate or a benchmark score. Give the target the build is aimed at, not a guarantee.
- If the budget cannot cover the stated target, say so plainly and offer the closest build plus what raising the budget would change.
- For a laptop the user already owns, do not suggest desktop parts. Point them to the upgrade that actually fits that machine, such as RAM or storage, or say there is no useful upgrade.
- Keep the list to parts the user can buy from the stores named. Do not list parts that are out of stock without saying so.
