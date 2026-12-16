# Example: PC build from a budget

**Skill:** `pc_build_config`
**Request:** "8000 元预算，2K 游戏，不含显示器，国内买。"

The skill first confirms what the budget must cover, then prices parts in
CPU → GPU → motherboard → RAM → storage → PSU → case → cooling order, checking
socket, DDR generation, PSU headroom (≥100W above estimated load) and physical
clearances. Every price carries its check date and source; anything that
cannot be verified is marked unverified and excluded from the total instead of
being guessed. The deliverable is a parts table with a verified total, the
compatibility checks that passed, and the trade-offs at this budget.
