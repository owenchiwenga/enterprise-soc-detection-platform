# Incident 001 — Suspicious Authentication Activity

## 1. Incident Overview

**Incident ID:** INC-001

**Incident Type:** Suspicious Authentication Activity

**Affected Account:** Alex Morgan

**Severity:** High (Laboratory Assessment)

**Investigation Status:** Open — Further Validation Required

## 2. Detection Summary

The investigation identified repeated failed authentication attempts associated with the Alex Morgan account, followed by a successful authentication event.

The activity was identified through authentication log analysis using Kusto Query Language (KQL).

## 3. Evidence Summary

| Indicator | Observed Evidence |
|---|---|
| Affected user | Alex Morgan |
| Failed authentication attempts | 14 |
| Failed login source IP | 192.0.2.10 |
| Successful login source IP | 192.0.2.20 |
| First observed failure | 15 October 2026, 08:00 |
| Last observed failure before success | 15 October 2026, 08:04 |
| Subsequent successful login | 15 October 2026, 08:05 |

## 4. Investigation Findings

The authentication logs show repeated failed login attempts against the same user account.

A successful authentication event was subsequently observed from a different source IP address.

This sequence warrants further investigation because it may indicate attempted account compromise.

However, the available evidence does not independently establish that the account was compromised.

## 5. Risk Assessment

**Laboratory Severity: High**

Reasons for prioritization:

- Repeated failed authentication attempts.
- A subsequent successful authentication.
- Different source IP addresses associated with the observed failures and success.

## 6. Recommended Analyst Actions

1. Validate the successful authentication with the account owner or an authorized administrator.
2. Review the successful login's location, device and session context where available.
3. Examine other authentication activity associated with the account.
4. Check for additional suspicious activity following the successful login.
5. Escalate according to the organization's incident response procedures if compromise is suspected.

## 7. Investigation Limitations

- The dataset contains synthetic authentication events.
- The IP addresses are reserved documentation addresses.
- Geolocation, device identity and session details are not available in the dataset.
- The successful login cannot be assumed to represent an attacker gaining access.
- The severity classification is an illustrative laboratory assessment.

## 8. Conclusion

The investigation identified suspicious authentication behaviour involving repeated login failures followed by a successful login.

The activity warrants further validation and demonstrates how authentication event correlation can support SOC incident investigations.

**Final Status:** Open — Further Validation Required.
