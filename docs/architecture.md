# Architecture

## Purpose

AI Opportunity Radar is intended to collect remote job listings and organize them according to a user's technical profile and preferences.

## Processing flow

1. **Collect** — an HTTP Request node retrieves listings from the Remote OK API.
2. **Normalize** — a JavaScript Code node maps source fields into a consistent opportunity structure.
3. **Match and score** — title, tags, description, skill overlap, experience signals, location signals, compensation disclosure, and work schedule contribute to a heuristic score.
4. **Filter** — an IF node allows opportunities with a score of at least 60/100 to continue.
5. **Check duplicates** — Google Sheets is queried using the source listing identifier.
6. **Persist** — a listing not already present is appended to the Opportunities sheet.
7. **Notify** — Telegram sends a summary with the original listing URL and source attribution.

## Important design decisions

### Heuristic score, not an AI verdict

The score is a first-pass ranking aid. It is not a probability of getting hired, a guarantee of suitability, or proof of eligibility. The user must review the original listing.

### Conservative location signals

Location information can be ambiguous. The workflow distinguishes likely location restrictions, source-claimed compatibility, and unconfirmed eligibility. These labels are heuristics and require employer confirmation.

### Duplicate prevention

The intended duplicate key is the source listing identifier. The workflow checks the sheet before appending a new row. This should be verified with both new and previously stored listings.

### Source attribution

Remote OK is currently the only configured listing source. Original listing URLs and source attribution should be preserved.

## Reliability checks required before production use

- Confirm a new qualifying listing is appended exactly once.
- Run the same listing again and confirm it is rejected as a duplicate.
- Confirm Telegram receives the matching record.
- Test missing or malformed fields.
- Test API errors and empty API responses.
- Confirm expired listings are handled appropriately.
- Confirm workflow timezone and scheduling.
- Verify behavior when Google Sheets or Telegram is unavailable.

## Deployment note

A locally hosted n8n workflow depends on the host machine and required services being available. Do not describe it as continuously running unless the deployment and schedule have been verified.
