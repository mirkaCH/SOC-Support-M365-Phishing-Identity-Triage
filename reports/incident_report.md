# Incident Report: Microsoft 365 Phishing and Identity Compromise Triage

**Analyst:** Miroslawa Chatys  
**Incident type:** Phishing / Identity Compromise  
**Severity:** High  
**Status:** Escalation recommended  
**Environment:** Simulated Microsoft 365 tenant

## Executive Summary

A UK-based user received a suspicious payroll-themed phishing email and clicked a credential-harvesting link. Shortly after the interaction, the same account had a successful Microsoft 365 login from Nigeria. The user did not recognise the login. Additional suspicious mailbox activity was observed, including creation of an inbox rule and external forwarding.

The activity is consistent with possible Microsoft 365 account compromise. Immediate containment and SOC escalation are recommended.

## Timeline

| Time UTC | Event |
|---|---|
| 08:58 | Suspicious payroll-themed email delivered |
| 09:01 | User clicked suspicious link |
| 09:13 | Failed login from Nigeria |
| 09:14 | Successful Microsoft 365 login from Nigeria |
| 09:20 | Exchange Online mailbox accessed |
| 09:21 | New inbox rule created |
| 09:24 | External forwarding enabled |
| 09:27 | Suspicious outbound email sent |
| 10:18 | Password reset completed |
| 10:19 | Active sessions revoked |

## Key Findings

- Unrecognised successful login from unusual location.
- Phishing interaction occurred shortly before suspicious login.
- Suspicious mailbox forwarding activity was observed.
- Outbound email may indicate attempted business email compromise.

## Recommended Containment

1. Reset password.
2. Revoke active sessions.
3. Review MFA methods.
4. Remove unauthorised rules.
5. Review sent/deleted items.
6. Search for similar phishing emails.
7. Check additional users.
8. Escalate to SOC.

## Partner-Friendly Summary

The login should be treated as suspicious because the user does not recognise it and it occurred shortly after interaction with a phishing email. The mailbox rule and forwarding activity increase the likelihood of account compromise.
