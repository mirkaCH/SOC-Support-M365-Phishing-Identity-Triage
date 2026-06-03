# KQL Queries

## Review sign-in activity for affected user

```kql
SigninLogs
| where UserPrincipalName == "anna.kowalska@contoso-example.com"
| project TimeGenerated, UserPrincipalName, IPAddress, Location, AppDisplayName, ResultType, ConditionalAccessStatus, DeviceDetail
| order by TimeGenerated asc
```

## Successful logins from unusual locations

```kql
SigninLogs
| where ResultType == 0
| where Location !contains "United Kingdom"
| project TimeGenerated, UserPrincipalName, IPAddress, Location, AppDisplayName, DeviceDetail
| order by TimeGenerated desc
```

## Mailbox rule or forwarding activity

```kql
OfficeActivity
| where UserId == "anna.kowalska@contoso-example.com"
| where Operation in ("New-InboxRule", "Set-Mailbox", "UpdateInboxRules")
| project TimeGenerated, UserId, Operation, ClientIP, Parameters
| order by TimeGenerated asc
```

## Search for suspicious phishing email delivery

```kql
EmailEvents
| where Subject == "Payroll document review required"
| project TimeGenerated, RecipientEmailAddress, SenderFromAddress, Subject, DeliveryAction
| order by TimeGenerated asc
```
