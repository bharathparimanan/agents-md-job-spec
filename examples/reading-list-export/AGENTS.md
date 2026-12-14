# AGENTS.md (reading-list demo)

<!-- A filled-in example for an illustrative reading-list app. -->

## Goal

A small web app where users keep a personal reading list. Changes should keep each user's data private to them and the app simple to run.

## Scope

In scope:
- Features described in `docs/features/`.

Out of scope:
- Social features (sharing, following, comments).
- Changes to sign-in or account management.

## Boundaries

Always:
- Read the feature spec before writing code.
- Write the tests first.
- Check that the signed-in user owns any list they read or change.

Ask first:
- Adding a dependency.
- Changing the database schema.

Never:
- Return internal IDs or other users' data in a response.
- Touch the authentication configuration.
- Skip or delete a failing test.

## Verify

Run:
```
make test && make lint
```

Done means the acceptance criteria in the feature spec pass and lint is clean.
