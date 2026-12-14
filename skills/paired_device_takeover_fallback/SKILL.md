# Paired device takeover confirmation fallback

## Check the device is ready before you ask for control

- Check that the app or window you need is open and visible before you request control of the paired computer.

- If you cannot see the window after the user opened it, stop requesting control and give the user the direct steps instead of asking again.

- Tell the user plainly before you start a step that needs a tap, naming where the confirmation appears and that it expires quickly if they do not tap it in time.

- Give the short manual path in the same message when the step takes about 30 seconds by hand, so the user can do it at once if the confirmation never reaches them.

## Try once, then switch to manual steps

- Request the confirmation once and wait for the tap.

- If the confirmation times out, do not request the same confirmation again for the same step.

- Hand the user short numbered manual steps for that step in the same message, and say plainly that you stopped the takeover attempt.

- If a download or install is already progressing on its own, leave it alone and report its progress instead of starting another controlled attempt.

## Pick up where the manual step ends

- Report what finished, what timed out, and what you did not touch, so the user knows the state of the device.

- When the user says the manual step is done, continue from that point instead of restarting the step from the beginning.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to stay at the device for the next minute before you start a step that needs a tap, so the confirmation does not expire while they are away.

- Prefer the manual path first when the step is a one-off install the user can finish faster than a takeover round trip.
