# Agent guide

## Project

This repository contains Pedro Henrique Valladao's portfolio: a Next.js Pages
Router site backed by a Sanity Studio in `studio/`. Start with `README.md`, then
read `docs/architecture.md` before changing data fetching, routes, schemas, or
dynamic sections.

## Main commands

Use Node.js 24 (`nvm use`). The root and Studio are separate npm projects.

```bash
# Website, from the repository root
npm ci
npm run lint
npm run build

# Studio
cd studio
npm ci
npm run lint
npm run build
```

There is no automated test suite. Report which checks were run and what remains
unverified. The website build fetches Sanity content; do not run it when
production-data access is outside the task's authorization.

## Working conventions

- Prefer small, direct changes that match the existing Pages Router,
  component hierarchy, CSS Modules, and Sanity schema patterns.
- Reuse existing components and scripts before adding abstractions or
  dependencies.
- When changing a dynamic section, keep its Sanity schema, GROQ projection,
  TypeScript declarations, renderer, component, and CSS Module aligned.
- Preserve ISR behavior and understand the current content flow before changing
  fetching or routing.
- Keep semantic HTML, image alt text, responsive behavior, and basic
  accessibility intact.
- Do not access or mutate production content, deploy, or change external
  services unless the task explicitly authorizes it.
- Never read, commit, log, or document credentials. Environment variable names
  may be documented; their values may not.
- Do not remove apparently old files without confirming their use.
- Update documentation when commands, architecture, content schemas, or the
  development workflow change.

Commits use a short summary plus a description of what changed and why. Pull
requests follow the repository's existing concise style and record context,
changes, validation, and relevant limitations.

Use `ai/initiatives/` only for useful AI-assisted work records; do not create a
new initiative or extra process for routine edits.

## Initiatives

### Resume note (`status.md`)

Every initiative in `ai/initiatives/active/` has a `status.md` based on
`ai/initiatives/status-template.md`. The user runs many initiatives in parallel
and returns to them weeks later: the note is what they read to remember what it
is about and where to continue.

Update `status.md` **when the change happens**, without waiting for the end of
the session, whenever:

- a relevant stage, wave, milestone or task is finished or started;
- the next step changes;
- a decision that depends on the user comes up or is resolved;
- a blocker comes up or is resolved;
- something is published, deployed, approved or reverted;
- the initiative moves folder (`ideas`, `active` or `archive`).

Trivial changes (formatting, typos, refactors with no effect on the plan) do not
require an update.

When updating:

- write for someone who remembers nothing: explain every internal code in the
  text ("Wave B (re-query of old orders)") or in the glossary;
- review "In one sentence" and "Where we are" so they stay true;
- add a dated line to the history;
- update `updated_at` and `updated_by`;
- use only the allowed values in the header fields;
- do not change `priority` without an explicit request from the user;
- keep the note to about 40 lines and leave details to the other files;
- include `status.md` in the same commit as the work it describes, without
  splitting it into its own commit; a commit with only the note is fine when it
  was the only change.

When resuming an initiative that has no `status.md` yet, create the note from
the existing documents before continuing the work.

### Observation and closing

Finished or nearly finished initiatives must not be left forgotten in `active/`.

**When the main delivery goes to production** (or the main PR is merged):

1. set `status` to `observing` and fill in `observe_until`: the date the user
   gives or, without one, two weeks after the deployment;
2. record the PRs or commits in `deliveries`;
3. list under "Remaining items" everything not yet done, each with a proposed
   destination: finish before closing, turn into an idea, or cancel.

Small fixes during observation are made normally and recorded in the history,
without leaving `observing`.

**When `observe_until` passes**, or when the work that matters is done and only
low-importance items remain, run the closing with the user:

1. review the destination of each remaining item. If any is "finish before
   closing", the initiative **is not ready to close yet**: keep `in-progress`,
   with `waiting_on` set to whoever does the item (usually `agent`), and finish
   it first;
2. when only the user's decision remains, set `status` to `ready-to-close` and
   `waiting_on` to `you`;
3. if what was delivered differs from the original goal, propose a new title and
   a new "In one sentence" that reflect what was actually delivered; rename the
   folder only with the user's confirmation;
4. present the proposal to the user and **wait for confirmation** before moving
   folders, cancelling items or creating ideas.

**When carrying out a confirmed closing:**

1. create a folder in `ideas/` for each item that became an idea, with enough
   context to be resumed without this initiative (problem, what already exists,
   link to the archived initiative);
2. record in the note the cancelled items and why;
3. update the note to its final state ("Where we are" says what was delivered
   and where it runs);
4. move the whole folder to `archive/`.

When you notice, during any work, an initiative in `active/` whose delivery is
already in production without `observing`, or with `observe_until` past, tell the
user and offer to close it.
