---
description: Tool connection security, permissions, and auditing.
---

# Security

This page describes the health and security of your tool connections. The Tools & Integrations page has no Security tab.

## Connection health

Each connection shows:
- **Status** — healthy, warning, or expired
- **Last validated** — when the connection was last tested
- **Expiry** — for OAuth tokens, when the refresh is needed
- **Scope** — what permissions were granted

## Credential management

Tool credentials are:
- Encrypted at rest
- Never exposed in logs or agent responses
- Rotatable without agent downtime
- Scoped to your workspace

Manage credentials in [Settings → API Keys & Credentials](../settings/credentials.md).

## Audit trail

Every tool call is logged:
- Which agent made the call
- What action was performed
- Timestamp and response status
- Input parameters (with sensitive data redacted)

View the audit trail in [Settings → Audit Logs](../settings/audit-logs.md).

{% hint style="warning" %}
If a connection shows "expired", re-authenticate it immediately. Agents will receive errors until the connection is restored.
{% endhint %}
