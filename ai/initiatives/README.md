# Initiatives

Organize AI-assisted initiatives by their current state:

- [`active/`](active/): work currently in progress;
- [`ideas/`](ideas/): useful ideas not yet scheduled;
- [`archive/`](archive/): completed, paused, or cancelled work.

Create an initiative directory only when there is useful context to preserve.
Move it between these directories when its state changes instead of duplicating
the record.

Every initiative in `active/` has a `status.md` resume note created from
[`status-template.md`](status-template.md) (recommended in `ideas/` and
`archive/`). It says what the initiative is, where it stands, the next step and
what it needs from the user, in language that requires no memory. People and
the initiatives dashboard read it.

## Lifecycle

- Once deployed, an initiative stays in `active/` as `observing` with a deadline
  in `observe_until`, instead of being forgotten without a date.
- At closing, each remaining item is finished, turned into an idea in `ideas/`,
  or cancelled with a reason; if what was delivered differs from the original
  plan, rename the initiative to reflect it (rules in `AGENTS.md`).
