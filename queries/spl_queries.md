# SPL Queries

## Review Microsoft 365 sign-ins for affected user

```spl
index=m365 sourcetype=o365:signin user="anna.kowalska@contoso-example.com"
| table _time user source_ip country city app status mfa_result device risk_note
| sort _time
```

## Successful logins from unusual countries

```spl
index=m365 sourcetype=o365:signin status="Success"
| where country!="United Kingdom"
| stats count by user source_ip country city app mfa_result device
| sort -count
```

## Suspicious mailbox forwarding or inbox rules

```spl
index=m365 sourcetype=o365:mailbox user="anna.kowalska@contoso-example.com"
(activity="NewInboxRule" OR activity="ExternalForwardingEnabled")
| table _time user activity details source_ip risk_note
```

## Users who received the same phishing email

```spl
index=email sourcetype=email:metadata subject="Payroll document review required"
| stats values(recipient) as recipients count by sender subject url classification
```

## Timeline view

```spl
(index=m365 user="anna.kowalska@contoso-example.com") OR (index=email recipient="anna.kowalska@contoso-example.com")
| table _time user recipient sender activity app status source_ip country details risk_note
| sort _time
```
