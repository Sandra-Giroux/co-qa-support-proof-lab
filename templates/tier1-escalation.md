# Tier 1 Escalation: <Short Issue Title>
- **Ticket / Ref ID:** <e.g., SUP-1042>
- **Environment:** <Prod / Staging / OS / browser / client version>
- **Scope & Impact:** <Single user / Team / All users — workaround available?>
- **Priority / SLA:** <P1-P4>
- **Sanitized Status:** <Synthetic / Redacted>

## Issue Summary
<One or two sentences stating what is failing, when it started, and what the user is trying to do.>

## Checks Completed (Ruled Out)
- [ ] Reproduced the issue in <environment / test account>
- [ ] Confirmed credentials, permissions, and account status (`<REDACTED>`)
- [ ] Tested cache/session reset or incognito browser
- [ ] Verified no active service incident or known regression
- **Notes:** <Brief summary of what passed vs. failed during triage>

## Sanitized Evidence
- **Exact error / status:** `<e.g., HTTP 403 / timeout / error code>`
- **Timestamp (UTC):** `<YYYY-MM-DD HH:MM UTC>`
- **User / Resource ID:** `<user@example.test / ORD-1002>`
- **Trimmed log / trace:** `<REDACTED or relevant non-sensitive lines>`

## Escalation Ask
<Exact question or action requested from Tier 2 / Engineering—e.g., "Please check server-side role sync for user@example.test between 14:00–14:15 UTC.">
