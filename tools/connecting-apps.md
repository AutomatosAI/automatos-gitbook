---
description: Authenticate and connect external applications.
---

# Connecting Apps

To give your agents access to an external service, you need to connect it first.

## Step-by-step

1. Go to **Tools & Integrations** from the menu
2. Search for the app you want, or find it in **All apps**. Use the category filter to narrow the list
3. Click **Connect** on the app's card. A sign-in window opens at once
4. Sign in to the app in that window
5. When the sign-in finishes, the app moves to **Your apps**

Only a workspace owner or admin can connect an app. Anyone else sees "Ask an owner or admin to connect". If you close the sign-in window before it finishes, you are told, and you can press **Connect** again.

To connect an app an agent already has, find it under **Needs connecting** and click **Connect** there. If its sign-in has expired, the button reads **Reconnect**.

<!-- IMAGE: OAuth authentication flow for connecting GitHub -->

## Authentication methods

{% tabs %}
{% tab title="OAuth" %}
Most popular apps (GitHub, Slack, Google, Jira) use OAuth:
1. Click Connect
2. You're redirected to the app's login page
3. Authorise Automatos AI
4. You're redirected back — connection is live

No API keys to manage. Tokens refresh automatically.
{% endtab %}

{% tab title="API Key" %}
Some services require a manual API key:
1. Generate an API key in the external service
2. Paste it into the connection dialog
3. Click Save

Store keys securely in [Settings → Credentials](../settings/credentials.md).
{% endtab %}
{% endtabs %}

## Available categories

| Category | Example apps |
| --- | --- |
| **Developer Tools** | GitHub, GitLab, Bitbucket, Linear |
| **Productivity** | Slack, Microsoft Teams, Notion, Asana |
| **CRM** | Salesforce, HubSpot, Pipedrive |
| **Email** | Gmail, Outlook, SendGrid |
| **Analytics** | Datadog, PagerDuty, Sentry |
| **E-commerce** | Stripe, Shopify |
| **Storage** | Dropbox, Google Drive, S3 |
| **Databases** | PostgreSQL, MySQL, MongoDB |

<!-- IMAGE: App category tabs showing filtered results -->

## Disconnecting

To remove a connection:
1. Click the connected app's card, or its **View** or **Manage** button, to open its details
2. Click **Disconnect**
3. Confirm. The question lists the agents that use the app

{% hint style="warning" %}
Agents that use a disconnected app keep it assigned, but they cannot use it until it is connected again. The app then shows under **Needs connecting**.
{% endhint %}
