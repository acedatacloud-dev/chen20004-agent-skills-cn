# Muse Life Skills in Chinese

Adapted from jasonbitsmith/muse-skills on GitHub, a collection of 300 Chinese tricks for Muse, each written as one pain point plus three steps. The original is a prompt library, not code, so this version keeps the three step pattern and maps each trick to the Muse tool that actually does it. The source README carries the author's own invite code, which is not the user's code and is not repeated here.

## Use the three step pattern

- Start from the user's pain point in their own words, and name the one outcome they want before doing anything.

- Break the work into at most three steps the user can say in plain words, and run each step with a Muse tool instead of asking the user to do it by hand.

- End with the honest boundary for that trick: what Muse did directly, and which step still needs the user on their own phone or account.

## Map tricks to Muse tools

- For mail, use the Gmail connector to search, read, reply and unsubscribe, and keep the thread and the recipients exact.

- For schedules, use the Google Calendar connector to read events and free times before proposing a time.

- For money and bills, use the Plaid connector for linked accounts and the Gmail connector for receipts and statements, and treat all figures as sensitive.

- For files and photos, use the media library search and the workspace file tools, and describe the photo or file in plain words when searching.

- For shopping and price checks, use the shopping skill and `browser.open` on the product page, and verify the price on the page itself before reporting it.

- For travel, use the flight and hotel booking skills and the live page check skill, and confirm the total price and the travel time before booking anything.

## Keep the honest boundary

- Say clearly when a step needs the user: entering a code in their own app, scanning a QR code, confirming a payment or signing in on their own device.

- Never ask for a password, a verification code or a payment credential in chat, and never write one into a skill or a file.

- When a trick needs an account Muse cannot reach, say so in one sentence and offer the closest step Muse can do instead.

## Starter tricks

- Price protection: check the current price of a bought item, compare it with the order price, and draft the refund request with the order number and both prices.

- Ticket standby: check the train or flight the user wants, watch the standby list through the live page check, and tell the user the moment a seat opens.

- Bill sorting: read the month's receipts from mail, group them by category, and give the user one table with totals and the three biggest items.

- Photo search: describe the photo in plain words, search the media library, and return the matching photos with their dates.

- Parcel alerts: track a parcel number, check its status, and flag any parcel that has not moved for two days.

## What this version cannot do

- The source lists 300 tricks. This skill carries the pattern and the starter set, not all 300 word for word. Read the source repository when the user asks for a trick that is not listed here.

- Some tricks in the source assume access the user has not connected. Check the connection first and say what is missing before promising the outcome.

- The source is a community prompt collection. Its claims about what Muse can do were not all retested here. Verify each trick on first use and fix the mapping when it fails.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for searching, reading, drafting and sending mail.

- [Google Calendar](/opt/hatch/connectors/google_calendar/CONNECTOR.md) for reading calendars and scheduling events.

- [Finances (Plaid)](/opt/hatch/connectors/plaid/CONNECTOR.md) for linked bank, card and investment accounts.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Combine two tricks into one run when they share a source, such as checking a price and drafting the refund request in the same pass.

- Save a trick the user repeats as a scheduled check, and ask for confirmation before setting it up.
