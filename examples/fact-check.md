# Example: fact-checking a viral claim

**Skill:** `fact_check_bs`
**Request:** a forwarded post claiming a product "cures" a condition.

The skill splits the post into individual claims, checks each against primary
sources, and gives every claim its own verdict (supported / unsupported /
misleading / unverifiable) with citations, then scores the piece as a whole.
Claims that cannot be checked are labelled as such rather than filled in from
memory.
