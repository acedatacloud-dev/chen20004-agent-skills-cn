# Price and Holdings Monitoring

## Keep one watchlist

- Keep the watchlist in one file in the workspace, with one row per holding carrying its code, name, group, note and the date it was added.

- Use 6 digit codes for A-shares and the fund code for funds, and confirm each code matches its name.

- Record the buy price and the holding size only when the user gives them, and never guess them.

- Review the watchlist once a month, and remove holdings the user no longer owns.

## Set alert rules in advance

- Write each alert rule before the market moves, with the code, the rule type, the threshold and a note on what it means.

- Use four rule types: above a price, below a price, breaking above a level, and breaking below a level.

- Apply a 30 minute cooldown after a rule fires, so one move does not spam the user.

- Check prices with `browser.open` on public quote pages, and say plainly when a quote could not be read.

## Send a short digest

- Send a morning digest after the market opens and an evening digest after the market closes, on trading days only.

- Keep each digest to one page, with the holdings that moved, the rules that fired and the fund NAV when it is published.

- Write a weekly digest on Friday after close, with the week change for each holding and the rules fired that week.

- Keep every digest factual, and never turn an alert into advice to buy or sell.

## Limits

- The original project is a local daemon, so no daemon runs here and Muse checks quotes on demand or on a schedule.

- Muse reads public pages only, so quotes may be delayed by seconds to minutes.

- The method covers A-shares and funds with public NAV pages, and does not cover Hong Kong or US markets.

- Alerts are informational only, and are not investment advice.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Eastmoney](https://www.eastmoney.com/) for quotes, fund flow and NAV data on A-share companies and funds.

- [Sina Finance](https://finance.sina.com.cn/) as a fallback source for quotes when the first source fails.

## Alternatives for better results

- Set alerts on levels that matter to the plan, such as the rebalancing and stop lines, instead of every small move.

- Check the fund NAV once a day after close, since intraday fund prices are only estimates.
