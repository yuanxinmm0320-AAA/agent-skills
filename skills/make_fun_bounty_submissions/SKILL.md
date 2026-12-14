# Make.fun bounty submissions

## Pick bounties and check the entry terms first

- Read the bounty listing itself before you call a bounty free, since some low prize bounties still charge an entry fee.

- Exclude paid entry bounties from a free batch unless the user explicitly approves paying the entry fee.

- Check size and length gates for the bounty type before you start, including the 1 to 160 character and 25 word gate for one sentence entries and the byte limits for code game entries.

- Keep the entry output where the bounty expects it, such as /output/entry.txt for one sentence entries, and verify the file exists before you submit.

## Prepare the repository before you submit

- Create the repository for the bounty and push the entry files with a clear commit before you open the submission form.

- Add a README.md file to the repository root before the first submission attempt, since a missing README causes a rejection that does not count as a submission.

- Put the make.fun badge in the README using the exact snippet and link format from the bounty page, since a badge with a wrong link format fails the repository check even when the badge renders.

- Set the repository About text to include the bounty link and add the makefun topic, since the checker rejects repositories missing either one.

- Verify the badge link, the About bounty link and the makefun topic on the live repository page before the first submission attempt.

## Build a transcript the checker accepts

- Write and edit the repository files inside the same working session that you will package as the transcript, since a packaged session with no file writing rounds is rejected.

- Spread the file work over at least two separate message rounds, since an entry file such as main.py written in only one round fails the revision check.

- Keep the packaged session to at least five dialogue turns and read back at least one repository file in it, since short sessions fail the turn and usage checks.

- Package the transcript with the platform bundle tool from the real session, passing --muse-usage so token usage lines are attached and --mcp none, since hand written logs and separately uploaded records are rejected.

- Bundle the transcript and the run record together in one package, since uploading them as separate files fails the format check.

- Upload transcripts only as .md or .json files, since the upload box rejects other extensions such as .txt.

- Check the makefun-run.json format against the checker items before you submit, since a wrong transcript format can fail one item while every other item passes.

## Preflight the whole batch before any signature

- Run every repository, README, About, topic and transcript check you can verify locally for every entry in the batch before the first submission, since the same missing item otherwise rejects each repository in turn.

- Fix a failed check in every repository in the batch at once, not only in the one that was just rejected.

- Ask for the wallet signature only after preflight passes, so the user signs once per entry instead of once per rejection round.

## Submit in the right browser and capture the claim code

- Leave the title field empty when it shows a random placeholder such as Mindful Sonar, since the placeholder is not the entry title.

- Choose the original Markdown file when the form offers a download choice, not the PDF version.

- Fill the submission form in the Mac browser when a wallet signature is required, since a form filled in the cloud browser cannot be signed or opened by the user.

- Ask the user to complete the wallet signature in their own browser and do not enter credentials or sign on their behalf.

- Copy the claim code shown after submission and store it in the temporary clipboard space before you report the entry complete.

- Record the repository, commit, claim code and result date for the entry so a later check can find it without reopening the form.

- Report a withdrawn or failed checker item plainly and do not schedule a payout check that the checker already failed after the deadline.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [make.fun](https://make.fun/) for bounty listings and submission forms. Carry the repository link, commit, transcript files and entry text into the browser task and verify the entry fee, the checker items and the claim code there.

## Alternatives for better results

- Prepare the README, About text, topics and transcript files in the same commit as the entry so a resubmission does not need a second push.

- Draft the entry file, then revise it in a later round with a real improvement, so the two revision rounds the checker wants also make the entry better.
