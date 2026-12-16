# Monthly Money Review

## Take the snapshot

- List every account balance once a month, using the Plaid connector when it is connected and figures the user provides when it is not.

- Compute net worth as total assets minus total liabilities, and record the figure with the date in the workspace so the series builds month by month.

- Check the fund net asset value on its public page and record the holding value, the cost and the profit or loss beside the snapshot.

- Say plainly when a figure could not be read instead of guessing it.

## Categorise the spending

- Sort the month's spending into a small set of categories, such as housing, food, transport, subscriptions and everything else.

- Compare each category against last month and against the budget, and name the two categories that moved the most.

- Review recurring subscriptions once a month and flag any the user has not used, since a forgotten subscription is the cheapest saving to find.

## Check the goal progress

- Compare the fund value against the goal timetable in the user's goal file and say whether it is ahead, on track or behind.

- Compare the actual allocation against the target allocation and flag drift, but never move money or place a trade.

- Record the review as a dated entry in the goal workspace so the next review starts from it.

## Keep the boundaries

- Offer education, organisation and decision hygiene only, and route any specific buy or sell decision to a licensed adviser.

- Never recommend a specific fund or stock, never promise a return and never present past performance as a forecast.

- Ask permission before moving money, transferring, cancelling or contacting a provider.

## Limits

- The source project for this method is no longer actively maintained, so the method here is app independent and does not depend on running that app.

- Quotes and fund net asset values may be delayed, so treat them as review figures, not trading signals.

- A monthly review describes the past month. It does not predict the next one.

## Available connectors

- [Finances (Plaid)](/opt/hatch/connectors/plaid/CONNECTOR.md) for reading linked bank, card and investment account balances and transactions when the user has connected them.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Maybe](https://github.com/maybe-finance/maybe) for the source of this method, including the net worth, account and budgeting approach. The repository is no longer actively maintained, so use the method, not the app.

## Alternatives for better results

- Review on the same day each month, since a regular date makes the series comparable.

- Compare the fund against its own plan timetable before comparing it against the market, since the plan is the promise that matters.
