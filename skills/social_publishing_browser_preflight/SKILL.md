# Social Publishing Browser Preflight

## When this correction applies

- Use this correction when you publish through `browser.browse` to a platform that has no connector doc for publishing, such as Douyin Creator Platform or the browser sites listed in `social_publishing`.

- Follow a connector doc instead when one covers the platform, and use this preflight only for the browser route.

## Check the signed in state first

- Open the platform creator or studio page in the live browser before you upload media or enter copy.

- Confirm the page shows a signed in account and that the account identity matches the account the user approved the post for.

- Stop before publishing when the page shows a login, a verification step or an action only the user can take.

- Preserve the exact approved copy and media files when you stop, and report the blocked state and the user action needed.

- Never report a post as ready, scheduled or published from a draft, an upload acceptance or a login prompt.

## Publish and verify after preflight

- Carry the exact approved text, media files and publication time into the `browser.browse` task and have it publish only that version.

- Read the post back in the live browser after publication and confirm it is live or scheduled as intended.

- Return the live link or the scheduled time with its timezone, and name any destination that failed and why.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Run the preflight check as the first step of a scheduled publish job so a login expiry surfaces before media preparation is wasted.

- Keep the approved draft package ready for an immediate retry after the user completes the login action.
