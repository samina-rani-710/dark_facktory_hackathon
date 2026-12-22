[Uploading README.md…]()
# Dark Factory Hackathon entry

**Team:** Samina Rukhsar (solo)
**Track:** Exposure (BAND Dark Factory)

## Status
A three-seat factory (Lead, Author, Reviewer) on Claude Code in BAND Desktop, running on a free open-weight model through OpenRouter. In the submission run the Lead read the Stage 1 spec, produced 24 numbered Done-when requirements and briefed the Author. The run was then stopped by the free-tier daily request cap (HTTP 429), so **no Stage 1 service was built**. Nothing in `stage-1/` was written by hand.

## How to read this repo
- `FACTORY.md`: seats, design choices, the run log, costs and what went wrong
- `mandates/`: one generic mandate file per seat
- `room.json`: the session downloaded from BAND (unchanged)
- `usage.json`: token usage from `python -m harness usage`
- `stage-1/`: placeholder only, no service was built

## What I would do with more time
Add a small credit balance, run the toy track end to end, then dispatch Stage 1 hands-off and record the first bad result the Reviewer catches.
