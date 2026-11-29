# SOC-EML-002-2026-031601

**Type:** Vishing / Content Injection via Legitimate Infrastructure
**Date:** 2026-03-16
**Status:** In Progress
**Verdict:** Pending

An Azure Monitor alert was weaponized to deliver a vishing payload. SPF, DKIM, and DMARC all passed, so the attack is content-based, not infrastructure-based.

**Indicator:** The callback number in the email body, +1 (805) 316-9645, is the attacker's number and the primary attack vector.

## Files

- `headers-sanitized.txt`: email headers with recipient and tracking identifiers redacted
