# Verify a platform login rule live before stating it

## Check the live screen first

- Ask the user which login method they tried and what they see on screen before you state how login or phone verification works for that platform.

- Treat a help center page, a docs page and a tutorial as possibly stale or region dependent until the user live screen shows the same rule.

- When the user reports a login block, ask for the exact error text or a screenshot and quote what it says before you advise a next step.

## Confirm the source of a pasted error

- When the user pastes an error message without naming the product, ask which product and which screen it came from before you interpret it.

- Do not attribute an error to the product discussed most recently when the message does not name it.

- When the live screen contradicts the help page, follow the live screen and say the help page is out of date for this user.

## Do not guess the cause

- Do not state a cause such as a busy server or a proxy mismatch as fact unless the screen, the product status or a fresh live check shows it.

- Say plainly what is verified, what is still untested and what you need from the user when the rule cannot be checked live.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask for a screenshot of the login screen when words alone leave the rule unclear, and read the exact wording on it before you advise.

- Offer only the verified route, such as waiting for regional rollout or asking support, when no login method works on the live screen.
