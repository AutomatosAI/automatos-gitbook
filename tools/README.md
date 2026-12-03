---
description: Connect your agents to 1,000+ external apps and services.
---

# Tools & Integrations

The Tools page lets you connect external applications to your workspace. Once connected, you can assign tools to agents so they can interact with GitHub, Slack, Jira, databases, and over 1,000 more.

<!-- IMAGE: Tools & Integrations page showing connected apps grid -->

## Page layout

The page has no tabs and no row of number cards. From top to bottom it has:

- **The head.** It shows the title and how many apps the catalogue holds. System administrators also see when the catalogue was last synced and a **Sync** button.
- **A search box and a Grid or List switch.** Search finds apps by name. The switch changes every section between cards and rows.
- **Needs connecting.** Shown only when something needs it: apps an agent has been given that your workspace has not connected, and apps whose sign-in has expired. Each shows which agents need it.
- **Your apps.** The apps you have connected. You can sort them by **Name** or **Updated**.
- **All apps.** The full catalogue, with a category filter and **Load more**.

If no Composio key is set up, a card at the top of the page says so.

### App cards

An app that is not connected shows its logo, name, category, how many tools and triggers it has, and how it signs in. It has a **Connect** button (**Reconnect** if its sign-in expired). People who may not connect apps see "Ask an owner or admin to connect" instead.

A connected app shows its logo, name and category, with **View** and **Manage** buttons.

Click any card to open the app's details. They list its tools, with a switch for each, and its triggers. A connected app has **Disconnect** at the foot. Only a workspace owner or admin can connect or disconnect an app, or save changes to its tools.

[Managing connections →](connecting-apps.md)

## How tools work

1. **Connect** an app (e.g., GitHub) — authenticate via OAuth or API key
2. **Assign** it to one or more agents
3. **Agents use it** automatically when relevant — the tool router decides when to call tools based on the conversation context

Tools are powered by **Composio**, which provides 1,000+ pre-built integrations with a unified API. On the local edition, bring your own Composio key.

{% hint style="info" %}
You don't need to connect everything upfront. Start with the tools your agents need most (GitHub, Slack, etc.) and add more as needed.
{% endhint %}

## Webhook triggers

Some tools support automatic triggers — events in external services that kick off actions in Automatos:

| Service | Trigger examples |
| --- | --- |
| **Jira** | Issue created, issue updated, sprint started |
| **GitHub** | Push to branch, PR opened, issue filed |
| **Slack** | Message posted, reaction added |

Triggers are configured per-playbook. When an event fires, the associated playbook runs automatically. See [Playbooks](../agents/playbooks.md) for setup details.

## Cron scheduling

Schedule recurring tasks using cron expressions. Any playbook can be set to run on a schedule — daily reports, weekly audits, hourly monitoring checks.

Configure schedules in the playbook's trigger settings. Common patterns:
- `0 9 * * 1-5` — weekdays at 9 AM
- `0 */6 * * *` — every 6 hours
- `0 22 * * 0` — Sundays at 10 PM

## Subpages

| Page | Description |
| --- | --- |
| [Connecting Apps](connecting-apps.md) | How to authenticate and connect a new tool |
| [Assigning Tools to Agents](assigning.md) | Give agents access to specific tools |
| [Security](security.md) | Tool connection security and permissions |
| [Channels](channels.md) | Connect Telegram, Slack, Discord or WhatsApp, or send results to a webhook |
