# A-Share Research

## Research one company at a time

- Start with the company name and its 6 digit stock code, and confirm the code matches the name before doing anything else.

- Read the latest financials with `browser.search` and `browser.open`, covering revenue, net profit, non recurring profit, operating cash flow, ROE, gross margin and debt ratio, with year on year changes and the trend over recent periods.

- Read the valuation with PE TTM, PB, PCF and market cap, and compare each one with its own history over the last five years.

- Read recent news with title, time, source, summary and link, and mark whether the tone is positive, negative or neutral.

## Screen with rules, not hunches

- Write the screening rules before running the screen, such as a PE ceiling, a PB ceiling, a market cap floor and a turnover range.

- Record every company that passes, with the values that passed it, and keep the full list visible.

- Exclude ST stocks by default, and say so when the screen keeps them.

- Say plainly when a data source failed or a value could not be read instead of guessing it.

## Report for study only

- Present the findings as facts with sources, and keep opinion in a separate short paragraph.

- State the data date and the source for every number in the report.

- Never recommend buying or selling a specific stock, and never promise a return.

- Use the research to understand what a fund holds, not to pick stocks for the user.

## Limits

- The original project's Python scripts run on the user's own computer, so Muse does not run them here.

- Muse reads public pages only, so real time quotes may be delayed and some pages may block access.

- The method covers A-shares only, and does not cover Hong Kong or US stocks.

- All output is for research and study only, and is not investment advice.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Eastmoney](https://www.eastmoney.com/) for financial summaries, news and fund flow data on A-share companies.

- [Sina Finance](https://finance.sina.com.cn/) as a fallback source for quotes and snapshots when the first source fails.

## Alternatives for better results

- Compare a company with two peers in the same industry before judging its valuation.

- Check the fund's own holdings first when the question is about a fund, since the fund's mix matters more than one stock.
