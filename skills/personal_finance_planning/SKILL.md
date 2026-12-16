# Personal Finance Planning

Adapted from grinco/shokunin on GitHub. The original is a finance skill with a five pillar framework covering cash flow, net worth, debt, emergency fund and investing, plus tax and insurance review. The original is written for the United States, so this version keeps the framework and rewrites the account and product details for a Chinese context. This skill teaches and organizes only. It never recommends a specific product to buy and never promises a return.

## Work the five pillars in order

- Start with cash flow, then net worth, then debt, then the emergency fund, then investing, and skip any pillar already covered.

- Calculate real monthly income after tax, social insurance and housing fund, then track expenses for 30 days.

- Classify spending into needs, wants and savings, and name the surplus or deficit before moving on.

## Budget with a rule of thumb

- Use the 50 30 20 split as a starting point: about 50 percent for needs, 30 percent for wants and 20 percent for savings, and adjust the split to the user real numbers.

- Pick one budgeting method that fits the user: 50 30 20 for beginners, zero based for detail lovers, envelope for overspenders or pay yourself first for savers.

- Measure the direction of net worth month to month, because the direction matters more than the number.

## Clear expensive debt first

- List every debt with balance, rate and minimum payment.

- Choose avalanche for the highest rate first or snowball for the smallest balance first, and attack with the surplus from cash flow.

- Treat debt as an emergency when the total is more than six months of income or any rate is above 10 percent.

## Build the emergency fund in phases

- Phase one is one month of essential expenses while paying off debt.

- Phase two is three to six months of essential expenses after the debt is clear.

- Phase three is six to twelve months for irregular income or self employment.

- Keep the emergency fund in a bank demand or short term deposit, never invested.

## Invest with a framework, not a pick

- Use the account order that fits China: social insurance and housing fund first, then a money market fund for spare cash, then a broad market fund for long term money, and only then consider other assets.

- Explain dollar cost averaging against lump sum in plain words: lump sum wins about two thirds of the time in history, while averaging smooths the entry and suits a salary.

- Explain bonds, insurance and tax basics at the concept level: term life and medical cover for income protection, critical illness cover for treatment costs, and the special additional deductions for individual income tax.

- Route every specific buy or sell decision to a licensed adviser, and never name a fund, a stock or a policy to buy.

## What this version cannot do

- The original names United States accounts and limits such as 401k, IRA and HSA. Those do not apply here and are replaced above.

- This skill cannot see the user bank accounts unless a finance connector is linked, and it never moves money, cancels a product or contacts a provider.

- The star count of the source repo was not verified in this run, and the framework is a teaching aid, not professional advice.

## Available connectors

- [Finances (Plaid)](/opt/hatch/connectors/plaid/CONNECTOR.md) for linked bank, card and investment balances when the user connects them.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Review the five pillars once a month with the monthly money review skill, so drift is caught early.

- Write the plan down with dates and amounts, and review it on the date written, instead of keeping it in memory.
