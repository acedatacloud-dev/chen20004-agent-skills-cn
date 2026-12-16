# Short-Form Trend Research

## Find what is trending now

- Search for trends on TikTok, YouTube Shorts and Instagram Reels with `social.search` and `browser.search`, using the niche and region the user named.

- Record each trend with its format, sound, hashtag, first seen date and one example video link.

- Treat a trend as emerging only when at least two independent sources show it growing.

- Skip trends that appear in only one roundup with no example video behind them.

## Explain why a video went viral

- Open the video page with `browser.browse` and read its title, counts, comments and posting date.

- Score the hook in the first 3 seconds, the format, the sound, the timing and the creator size.

- Quote no more than one short line from the video in the report.

- Say plainly when a count or transcript could not be read instead of guessing it.

## Turn trends into hooks and ideas

- Build a hook library from real videos, with each hook written as a pattern plus one example.

- Write each video idea with a hook, a format, a sound and a reason it may work.

- Keep every idea tied to a trend seen in the last 30 days.

- Deliver a weekly plan with at most 10 ideas, ordered by evidence strength.

## Limits

- The Virlo API behind the original project is paid and needs an account, so Muse does not call it.

- Muse reads only public pages and search results, so login only and private data are out of reach.

- A trend that does not fit the user's account audience is not worth copying, even when it is large.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for reading public Reels, profiles and posts when researching Instagram trends.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Virlo](https://virlo.ai/) for a searchable library of analyzed short videos, trends, sounds and hooks. It is a paid service and needs an account, so treat it as an optional source, not a requirement.

- [Douyin Creator Center](https://creator.douyin.com/) for the user's own account data and the platform's own selected content. Carry the account id into the browser task and verify the login state there.

## Alternatives for better results

- Check the user's own best performing videos first, since a format that already worked for that account beats a global trend.

- Compare a trend across two platforms before copying it, because a format that works on TikTok may flop on Douyin.
