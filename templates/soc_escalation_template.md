# SOC Escalation Template

## Escalation Type

Possible Microsoft 365 Account Compromise

## Summary

Partner reported a phishing email followed by successful Microsoft 365 login from an unusual country. User does not recognise the login. Suspicious mailbox rule and external forwarding activity were observed after login.

## Affected User

anna.kowalska@contoso-example.com

## Key Evidence

- Suspicious email delivered at 08:58 UTC.
- User clicked suspicious link at 09:01 UTC.
- Failed login from Nigeria at 09:13 UTC.
- Successful login from Nigeria at 09:14 UTC.
- Mailbox access at 09:20 UTC.
- New inbox rule created at 09:21 UTC.
- External forwarding enabled at 09:24 UTC.
- Suspicious outbound email sent at 09:27 UTC.

## Containment Recommended

Password reset, session revocation, MFA review, suspicious rule removal, mailbox review, and search for other affected users.

## Reason for Escalation

Unrecognised successful login, phishing interaction, and suspicious mailbox activity indicate possible identity compromise and data exposure risk.
