---
status: in-progress           # in-progress | waiting | observing | paused | ready-to-close (only when just the user's decision remains)
waiting_on: agent             # you | agent | third-party | nobody
next_step_size: medium        # small | medium | large
priority:                     # high | medium | low — set only by the user; leave empty if not stated
observe_until:                # YYYY-MM-DD — required when observing: date to decide on closing
deliveries:                   # links to main PRs or commits, one per line with "- "
updated_at: YYYY-MM-DD
updated_by: agent-or-person-name
---

# Readable initiative name

<!--
Resume note. Write for someone who remembers nothing about this initiative.
- Explain every internal code in the text itself: "Wave B (re-query of old orders)", never just "Wave B".
- At most ~40 lines. Technical details stay in the other files, linked.
- Separate what was verified from what is planned.
Delete this comment when filling in.
-->

## In one sentence

What this initiative is and why it exists.

## Where we are

Two to four sentences on the current state, in plain language.

## Latest progress

What changed recently and its practical effect.

## Next step

One concrete action: what to do, who does it and what it unblocks.

## Waiting on you

Decisions or approvals pending from the user, with what needs deciding and the options. Write "nothing" if none.

## Blockers

What prevents progress, or "none".

## Remaining items

<!--
Fill in when the main delivery is in production (observing or ready-to-close).
Each item gets a proposed destination; the user confirms before closing.
Destinations: finish before closing | turn into an idea (ideas/<slug>) | cancel (with reason).
-->

| Item | Proposed destination | Reason |
|---|---|---|
| Short description | turn into an idea `ideas/new-slug` | Why this destination |

## Glossary

<!-- Only if there are internal codes (waves, milestones, numbered tasks). One line per term. -->

- **Term:** meaning.

## Short history

<!-- One line per relevant change, most recent first. -->

- YYYY-MM-DD — what changed.
