# Incident Flow Diagram

```mermaid
flowchart TD
    A[Partner reports phishing email] --> B[Collect email details]
    B --> C[Confirm user interaction]
    C --> D[Review Microsoft 365 sign-in logs]
    D --> E{Unrecognised successful login?}
    E -- No --> F[Document and monitor]
    E -- Yes --> G[Recommend containment]
    G --> H[Reset password]
    G --> I[Revoke sessions]
    G --> J[Review MFA]
    G --> K[Check inbox and forwarding rules]
    K --> L{Suspicious mailbox activity?}
    L -- No --> M[Continue monitoring]
    L -- Yes --> N[Escalate to SOC]
    N --> O[Document timeline and next steps]
```
