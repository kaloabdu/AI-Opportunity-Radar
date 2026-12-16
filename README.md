# AI Opportunity Radar

An n8n workflow project for discovering and organizing remote job opportunities against a personal technical profile.

**Status:** Portfolio project in development. A sanitized importable workflow export is included; end-to-end verification and scheduled execution are still pending.

## The problem

Finding relevant remote opportunities can involve repeatedly checking job boards, reading listings, comparing requirements with personal skills, and tracking applications manually.

AI Opportunity Radar is designed to reduce that repetitive work by collecting listings, applying an initial rules-based match and score, checking for duplicates, and sending notifications.

## Current workflow design

```text
Remote OK API
     |
     v
Normalize, Match & Score (JavaScript)
     |
     v
Score threshold (>= 60)
     |
     v
Google Sheets duplicate lookup
     |
     +---- Existing listing ----> Stop
     |
     v
Append new opportunity to Google Sheets
     |
     v
Send Telegram notification
```

## Current data source

- **Remote OK API** — currently the only configured job-listing source.
- Listings should retain their original Remote OK URL and source attribution.
- Remote OK is credited as the source. This project does not use the Remote OK logo.

This project does not claim to search every job board.

## Technology

- [n8n](https://n8n.io/) — workflow orchestration
- JavaScript — normalization, filtering, and scoring logic in an n8n Code node
- Remote OK API — job listing source
- Google Sheets — opportunity storage and duplicate lookup
- Telegram Bot API — notifications

## Matching and scoring

The current design uses a **heuristic, rules-based score**, not a trained AI model or a validated prediction of hiring success.

The provisional score considers:
- Skill overlap
- Experience requirements
- Location eligibility signals
- Compensation information
- Work schedule/type

A score of 60/100 is the current filtering threshold. A high score does not guarantee that a role is suitable or that an applicant is eligible. Location, experience, sponsorship, and employer requirements must be checked manually.

## Repository contents

- `docs/architecture.md` — workflow architecture and design notes
- `workflow/README.md` — export and safe-import guidance
- `workflow/AI-Opportunity-Radar.json` — sanitized n8n workflow export
- `screenshots/README.md` — planned demonstration screenshots

The published n8n workflow export has had credential bindings, private spreadsheet/chat identifiers, webhook identifiers, and instance metadata removed. You must configure your own credentials and IDs after import.

## Setup

Import the JSON file in `workflow/AI-Opportunity-Radar.json`. After import, configure the following:

1. An n8n instance.
2. A Google Sheets document with the expected opportunity columns.
3. A Google Sheets OAuth credential configured in n8n.
4. A Telegram bot and Telegram credential.
5. A configured personal profile and matching preferences in the workflow.
6. Review of the score threshold and location/experience rules before use.

Do not commit credentials, API tokens, chat IDs, OAuth secrets, private spreadsheet data, or personal information.

## Reliability and limitations

- The current source coverage is limited to Remote OK.
- Matching and scoring are heuristic and may produce false positives or miss relevant listings.
- Location eligibility is an initial signal, not legal or employer confirmation.
- Listings can be incomplete, expired, duplicated, or changed by their publisher.
- Notifications and scheduled execution must be tested in the target n8n environment.
- A local n8n workflow only runs on schedule while its host and required services are available.

## Attribution

Job listing data is sourced from the [Remote OK API](https://remoteok.com/). Listings should link to their original Remote OK job pages, and Remote OK should be credited as the source. No Remote OK logo is used.

## Project status

This repository currently documents the design. The importable workflow and verified execution evidence will be published in a subsequent update.

---
Built as a practical learning project by **KALO TECH**.
