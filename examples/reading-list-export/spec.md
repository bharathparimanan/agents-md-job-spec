# Feature spec: F01 Export reading list as CSV

## Story

As a user, I want to export my reading list as a CSV file, so that I can keep a copy or use it in another tool.

## Goal

A signed-in user downloads their own reading list as a CSV, safely and without slowing the app.

## Open decisions

The one-line story leaves these open. Without a spec, the agent decides each one for you.

| Decision | Answer | Source |
| --- | --- | --- |
| Who can export? | Only the owner of the list | AGENTS.md boundary |
| Which fields? | Title, author, date added. No internal IDs | Product decision |
| How big can it get? | Stream rows; cap at 10,000 rows per export | Performance decision |
| New library? | Ask first; the standard library's CSV writer is enough | AGENTS.md boundary |
| When is it done? | When the acceptance criteria below pass | AGENTS.md verify |

## Requirements

- REQ-01: WHEN a signed-in user requests an export of a list they own THE SYSTEM SHALL return a CSV with the columns title, author and date added.
- REQ-02: IF the user does not own the requested list THEN THE SYSTEM SHALL refuse the request and return no data.
- REQ-03: WHEN a list has more than 10,000 items THE SYSTEM SHALL export the first 10,000 and tell the user the export was capped.

## Acceptance criteria

- AC-01 (REQ-01): GIVEN a user with 3 books on their list WHEN they export it THEN they receive a CSV with a header row and 3 data rows, with exactly the columns title, author and date added.
- AC-02 (REQ-02): GIVEN a user who does not own list X WHEN they request an export of list X THEN the request is refused and no rows are returned.
- AC-03 (REQ-03): GIVEN a list of 12,000 items WHEN the owner exports it THEN the CSV holds 10,000 data rows and the response says the export was capped.

## Out of scope

- Other formats (JSON, Excel).
- Importing a CSV.
- Scheduled or emailed exports.

## Boundaries for this feature

- Always: stream the response rather than building the whole file in memory.
- Ask first: any new dependency.
- Never: include internal IDs or another user's data.

## Verify

- Tests: one test per acceptance criterion.
- Done means: AC-01 to AC-03 pass and lint is clean.

## Decisions log

| Date | Decision | Why |
| --- | --- | --- |
| (example) | Cap at 10,000 rows | Keeps response time predictable for very large lists |
