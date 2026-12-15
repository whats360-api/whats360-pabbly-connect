# Sanitization check of the app definition export

File checked: [`whats360-order-alerts.pabbly-app.json`](whats360-order-alerts.pabbly-app.json)
Checked on: 15 December 2026, before it was committed.
Result: **clean**. No token, password, API key, phone number, device id, message id, chat id,
account email or Pabbly app id is in the file.

## What the export is

A machine-readable copy of the definition of the live Whats360 Order Alerts app on Pabbly Connect.
Every value that belongs to one instance of the app (the app id, the share link, the webhook URL,
the token, sample numbers and sample ids) is replaced by a placeholder in angle brackets, listed in
the file's own `export.placeholders` array. Nothing in the file was taken from a live connection.

## How it was checked

1. **Read line by line.** All 165 lines were read in full before the commit: the export header, the
   placeholder list, the app block, authentication, trigger with its setup instructions and payload
   fields, the action with its three parameters, the links block, and the secrets block. Every
   value that could identify the instance is a `<PLACEHOLDER>`; the remaining strings are the app's
   name, its category, the public endpoint, the public documentation links, and file paths in this
   repository.
2. **Pattern scan over the whole file.** Each pattern was counted; every count had to be zero:

| Check | Matches |
| --- | --- |
| Digit runs of 8 or more characters | 0 |
| Phone-like numbers (`20` followed by ten digits) | 0 |
| WhatsApp JIDs containing digits | 0 |
| Email addresses | 0 |
| Pabbly app id fragments (`IjU3NjUwNTZi...`) | 0 |
| Share-link fragments (`WxNQYlEG...`, `D0cENgVS...`) | 0 |
| JWT-like tokens (`eyJ...`) | 0 |
| Hex strings of 32 or more characters | 0 |
| Key/value pairs where `token`, `password`, `api_key` or `secret` holds a real value | 0 |

3. **JSON validity.** The file parses as JSON: 165 lines, 6,985 bytes.
4. **Placeholder coverage.** Thirteen placeholder names appear in the file and each one is listed in
   the `export.placeholders` array. The token parameter carries `<WHATS360_API_TOKEN>`, not a value.

## What deliberately stays

- The public endpoint `https://whats360.live/api/v1/send-text` and the public documentation links.
  They are public facts about the integration, not instance data.
- The app name, category, sub category and description, which are the app's public identity.
- The names of the Vault entries where the real secrets live. The names carry no secret; they tell a
  maintainer where to look.

## Where the real values live

| Secret | Where |
| --- | --- |
| Whats360 API token | Pabbly connection settings on the workflow; Vault entry `Whats360 API token (whats360user)` |
| Pabbly account password (main account) | Vault entry `Pabbly Connect - Whats360` |
| Pabbly review account password | Vault entry `Whats360 - حساب مراجعة Pabbly` |
| Pabbly private share link of the app | Deployment log (private File), never this repository |

## Re-running the check

Any later export replaces this file only after the same four steps pass. A count above zero on any
row of the pattern table means the export is not ready to commit.
