[FACTORY.md](https://github.com/user-attachments/files/36714589/FACTORY.md)
# FACTORY.md

Status snapshot: 22 Dec 2026, about 5 pm PKT. Update the "Run log" section below if the run continues.

## Seats
| Seat | Role | Harness | Model |
|---|---|---|---|
| Express Lead | Reads the spec, writes numbered Done-when lines, creates the branch, briefs the Author, brings in the Reviewer | Claude Code | NVIDIA Nemotron 3 Ultra (free) via OpenRouter |
| Express Author | Builds the work on the branch, tests it, runs the full suite, reports to the Lead | Claude Code | same |
| Express Reviewer | Reads the real diff and attacks it against every Done-when line; fixes nothing | Claude Code | same |

The seats are BAND Library agents, reused unchanged. Their mandates (copied into `mandates/`) describe how a seat works and name no task-specific endpoints, fields or error codes.

## Model setup
Claude Code is pointed at OpenRouter through environment settings on my Windows machine, so the seats run on an open-weight model with no GPU. The key is stored only on my machine and is not in this repository.

## Design choices
- **Spec to checklist.** The Lead turns the spec into numbered Done-when lines (DW1 to DW24), so review has a fixed target beyond the shipped tests.
- **Review of the diff, not the report.** The Reviewer reads what actually changed, and re-runs any proof whose evidence no longer exists, including the case that should fail.
- **Separation of duties.** The Reviewer fixes nothing, so every catch stays visible in the room.
- **Isolated branch and worktree.** The Lead builds on its own branch in a separate working tree.
- **Open-weight model.** A free hosted model keeps cost at $0 and the setup reproducible.

## Run log (the submission run)
- Result repository: `C:\dark-factory-run2` (fresh git repo, one empty "init" commit). The Lead created a separate worktree and the branch `exposure-stage-1` for the build.
- About 4:30 pm: the only human input was the Stage 1 spec attached to one assignment line, in a fresh room.
- 4:38 pm: Express Lead produced 24 Done-when requirements and briefed Express Author by @mention.
- 4:42 pm and 4:43 pm: Express Reviewer and Express Author each returned `API Error 429: free-models-per-day limit exceeded`.
- Outcome so far: no Stage 1 code was produced. `stage-1/` holds a placeholder only.
- An earlier practice room (toy task in `C:\dark-factory-test`) was used to check that the seats start. It is not the submitted run.

## How bad work is caught and recovered
Reviewer reads the diff, finds a failing Done-when line, reports evidence to the Lead and the Author by @handle, the Author fixes it, and the Reviewer re-checks. No catch is recorded yet, because the run stopped before any code was written.

## Cost and time
- Model spend: $0 so far (free-tier model). Time from dispatch to the stop: about 13 minutes.
- Lesson: a free account has a hard daily request cap, and three seats spend it quickly. A small credit balance is needed for a full run.

## What went wrong (honest account)
- Claude Code failed to install on Windows at first (an EBUSY lock, then a missing PATH entry), and a free Claude plan cannot run it, so I routed it through OpenRouter.
- The run was stopped by the free-tier daily cap (HTTP 429), before any code was written.
- No hand-written code is submitted in place of the missing stage.

## Reuse
The mandates are task-agnostic and can be pointed at any specification-driven build. To reuse: install Claude Code, point it at a model provider, create three seats with these mandates, and give the Lead one task file.
