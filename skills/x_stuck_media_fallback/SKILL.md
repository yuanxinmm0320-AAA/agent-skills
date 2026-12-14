# X stuck media upload fallback

Correction to Social Publishing for delegated or scheduled X posting when a video or image upload stalls in X media processing. Use it when the exact post was already approved and the account owner agreed to a phone-side fallback for blocked media.

## Recognize a platform-side stall

- Treat the upload as stalled when the file checks out (expected codec, duration and size for video, or expected format and size for images) but X shows only the upload spinner with no preview thumbnail after about 3 minutes.

- Stop after one bounded retry in the same run. More retries do not clear a platform-side stall and burn the run.

- When text actions still work (replies post, timelines read), the session is healthy and the stall is media processing only. Do not re-login or touch credentials.

## Discard cleanly, never publish by accident

- Discard the draft and confirm the composer and the account timeline are clean before you leave the browser.

- Never let a text-only version of a media post go out by accident. If one does, delete it at once and note it in the run record.

- Log each stall with the date, the number of attempts and the file name and size, so the next run sees the streak.

## Hand the media to the phone side

- Send the exact video or image files directly in the chat, together with the exact pre-approved copy and one-line steps for posting from the phone.

- Do not substitute an expiring download link for the files. A link the owner cannot open costs a full round trip and no post.

- Report honestly in the same run what stalled, how many attempts you made, that the draft was discarded cleanly, and that the media is in the chat ready for the phone. Do not force the post.

## Available connectors

- None of the base skill's connectors publish to X. Post to X through `browser.browse` as the base skill's Websites section directs, attaching the media with the files parameter and waiting for processing to finish.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When the stall follows one specific asset across runs, re-export it (shorter duration or lower bitrate for video, or a smaller file for images) and try the new file before handing off.

- Post the pre-approved text on its own only when the owner explicitly approves a text-only version for that day. Do not assume it.
