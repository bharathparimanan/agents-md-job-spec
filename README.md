# AGENTS.md as the job spec

**Your AI is the labour. AGENTS.md is the job spec.**

Everyone now has the same coding agents. The advantage isn't the agent; it's the judgment you hand it before it starts: what to build, what not to build, where the line sits and how you'll know it held.

This repo is a small, forkable template for writing that judgment down in [AGENTS.md](https://agents.md/), the open standard coding agents read before they work.

## What's inside

| Path | What it is |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | The four-part skeleton: goal, scope, boundaries, verify |
| [`templates/feature-spec.md`](templates/feature-spec.md) | A feature spec template: open decisions, requirements, acceptance criteria |
| [`examples/reading-list-export/`](examples/reading-list-export/) | A worked example: one user story, with every open decision closed |

## How to use it

1. Copy `AGENTS.md` to the root of your repo and fill in the four parts. Keep it short: a page or two at most.
2. For each piece of work, copy `templates/feature-spec.md` to `docs/features/<id>/spec.md`.
3. List the open decisions in the story **before** the agent starts. Close each one in the spec.
4. Point the agent at the spec. Done means the acceptance criteria pass, not that the code compiles.
5. When something fails, fix the brief first, then the code. A code-only fix leaves the next task to make the same guess.

## The four parts

| Part | What it gives the labour |
| --- | --- |
| Goal | Why the work exists, so the agent can rank trade-offs |
| Scope fence | What not to build, so silence isn't filled with guesses |
| Boundaries | What it always does, asks about first, or never does |
| Verification | How it proves the work is done |

The three-level boundary idea (always, ask first, never) comes from [Addy Osmani's guide to writing specs for AI agents](https://addyosmani.com/blog/good-spec/).

## Where it stops paying

- Throwaway scripts and spikes don't need a job spec.
- Past a page or two, people and agents stop reading it closely. Link to deeper docs instead.
- A stale spec steers confidently in the wrong direction. Update it in the same pull request that changes the decision.
- AGENTS.md guides; it doesn't enforce. Anything that must hold belongs in tests, CI checks and permissions.

## Licence

MIT. Fork it, change it, make it yours.
