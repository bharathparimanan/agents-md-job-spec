# AGENTS.md

<!-- The job spec for coding agents in this repo. Keep it to a page or two.
     Feature-level detail lives in docs/features/<id>/spec.md. -->

## Goal

<!-- What this repo is for, in two sentences. Agents use this to rank trade-offs. -->
This repo is for ...

## Scope

<!-- What is in scope for agents, and what is deliberately not. Silence gets filled with guesses. -->
In scope:
- ...

Out of scope:
- ...

## Boundaries

<!-- Three levels. Turn your judgment into rules the agent can follow without you in the room. -->
Always:
- Read the feature spec in `docs/features/<id>/spec.md` before writing code.
- Write or update the tests first.
- ...

Ask first:
- Adding a new dependency.
- Changing a schema or public interface.
- Anything touching authentication or permissions.
- ...

Never:
- Commit secrets or credentials.
- Edit generated files by hand.
- Skip or delete a failing test to make a build pass.
- ...

## Verify

<!-- How the agent proves the work is done. Done is not "it compiles". -->
Run:
```
make test && make lint
```

Done means:
- The acceptance criteria in the feature spec pass.
- Lint and type checks are clean.
- The spec's decisions log is updated if anything changed.

## Project commands

<!-- The practical bits agents need: build, run, test. -->
- Install: `...`
- Run locally: `...`
- Test: `...`
