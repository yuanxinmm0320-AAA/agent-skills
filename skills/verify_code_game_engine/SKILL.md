# Verify a code game engine before trusting its score

## Check the claim against local runs first

- Run the engine locally on the official checker before you report any score from another source.

- Compare the local score with the claimed score and treat a large gap as a reason to inspect the engine.

- Record the local score, the claimed score and the checker version in the same note so a later check can reproduce the result.

## Verify legality and replay consistency

- Feed the engine known positions and compare every move it returns with the official legal move list.

- Reject the engine when any returned move is illegal, even when the overall score looks high.

- Run the same game twice from the same start and compare the move sequence byte for byte to catch nondeterministic ordering.

- Keep deterministic tie breaking in move choice so replay produces the same moves on every run.

## Check the total clock budget

- Measure total thinking time across a full match, not only time per move.

- Reject the engine when total thinking time exceeds the bounty clock limit, even when the live score is high.

- Leave a safety margin under the clock limit for slower machines during official grading.

- Treat a pruning or search change that adds per move time as a clock risk until a full match proves it fits.

## Report only verified results

- Report a score as valid only after legality, replay and clock checks all pass.

- Report a failed check plainly with the failing item, such as illegal moves, replay mismatch or clock overrun.

- Keep the user submission threshold separate from the verified score so a valid but low score is not submitted when the user set a higher bar.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [make.fun](https://make.fun/) for bounty listings and checker items. Carry the repository link, commit and transcript files into `browser.browse` and verify the checker items and claim code there.

## Alternatives for better results

- Run a small position set first to catch illegal moves before you spend time on a full match.

- Test a training export by counting changed weight bytes so a run that moved only output constants is caught before a long formal run.
