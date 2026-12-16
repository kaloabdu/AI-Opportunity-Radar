# Workflow export

The sanitized n8n workflow is available in [AI-Opportunity-Radar.json](./AI-Opportunity-Radar.json).

## Import and configure

1. In n8n, import the JSON workflow.
2. Select your own Google Sheets credentials on both Google Sheets nodes.
3. Replace `YOUR_GOOGLE_SHEET_ID` with your spreadsheet ID and select the `Opportunities` sheet.
4. Select your own Telegram credentials.
5. Replace `YOUR_TELEGRAM_CHAT_ID` with the destination chat ID.
6. Execute manually and verify the results before enabling any automation.

The exported workflow is inactive and uses a Manual Trigger. It does not run on a schedule until you add and configure a Schedule Trigger, set the workflow timezone to `Africa/Addis_Ababa`, and activate it after testing.

## Sanitization

Credential bindings, private spreadsheet/chat identifiers, webhook identifiers, and instance-specific metadata were removed or replaced with placeholders. Never commit live credentials, access tokens, private URLs, or personal data.

## Review note

The uploaded export used `$('If').first().json` in the duplicate-check Code node. The published copy uses `$('If').item.json` so each lookup uses its paired opportunity rather than always selecting the first qualifying item. This correction should still be tested in n8n with multiple qualifying listings, including both existing and new rows.

## Verification still required

- Confirm a new qualifying listing is appended exactly once.
- Run the same listing again and confirm it is detected as a duplicate.
- Test multiple qualifying listings in one execution.
- Confirm the correct opportunity reaches Telegram.
- Test missing fields and failures from the API, Google Sheets, and Telegram.
- Confirm the timezone and schedule before activation.
