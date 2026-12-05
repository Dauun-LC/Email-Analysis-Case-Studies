# SOC-EML-002-2026-031601

**Type:** Vishing / Content Injection via Legitimate Infrastructure
**Date:** 2026-03-16
**Status:** In Progress
**Verdict:** Pending

An Azure Monitor alert was weaponized to deliver a vishing payload. SPF, DKIM, and DMARC all passed, so the attack is content-based, not infrastructure-based.

**Indicator:** The callback number in the email body, +1 (805) 316-9645, is the attacker's number and the primary attack vector. Verified: the same number appears in public reports of this Azure Monitor alert scam dated 2026-03-17 to 2026-03-18 ([Microsoft Learn Q&A](https://learn.microsoft.com/en-us/answers/questions/5827324/is-this-a-azure-monitor-email-or-spam), [800Notes](https://800notes.com/Phone.aspx/1-805-316-9645), [Scammer.Info](https://scammer.info/t/microsoft-azure-scam/216375?tl=en)). The same number was also reported in an earlier fake-charge scam in December 2025 ([Reddit r/ScamNumbers](https://www.reddit.com/r/ScamNumbers/comments/1pqsfmw/rotten_apple/)).


## Files

- `headers-sanitized.txt`: email headers with recipient and tracking identifiers redacted
