# Workflow export

The sanitized importable n8n workflow JSON is not included yet.

It will be added after final end-to-end verification. Before publishing an export, remove or replace:

- Credential names and credential IDs where sensitive
- API tokens and OAuth secrets
- Telegram chat IDs and user identifiers
- Private webhook or tunnel URLs
- Spreadsheet IDs and private data
- Any personal or environment-specific values

Use placeholders and document the required credentials and configuration. Never publish a live credential or private operational identifier.
