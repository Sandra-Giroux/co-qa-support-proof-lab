# Artifacts & Hygiene Rules
All examples in this repository use synthetic, sanitized, or public/test-target data.

## Do Not Commit
- Raw logs, `.har` captures, full-browser screenshots, or unedited exports.
- Credentials, API keys, bearer tokens, cookies, internal URLs, or local user paths.
- Real names, emails, IPs, account IDs, or any patient/health data (PHI/PII).

## Redaction Key
- Secrets/headers/tokens: `<REDACTED>`
- Identities/addresses: `user@example.test`, `ORD-1002`
- Paths/hosts: `/app/...`, `https://api.example.test/...`
