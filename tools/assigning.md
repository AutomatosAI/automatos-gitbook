---
description: Give agents access to connected tools.
---

# Assigning Tools to Agents

Once a tool is connected to your workspace, you assign it to specific agents. Only agents with an assigned tool can use it.

## From the Tools page

1. Click a connected app
2. View the **Assigned Agents** section
3. Click **+ Assign** to add agents
4. Select the agents that should have access
5. Confirm

<!-- IMAGE: Tool assignment dialog showing agent selection checkboxes -->

## From the agent's page

1. Open an agent from the [Agent Roster](../agents/roster.md)
2. Go to the **Tools** tab
3. Tick the connected apps the agent may use
4. Click **Save**

You can also search for an app that is not connected yet and click **Connect** without leaving the agent's page. Only a workspace owner or admin can connect an app. See [The Agent Page](../agents/configuration.md#tools).

## Permission levels

When assigning a tool, you can set the permission scope:

| Level | Description |
| --- | --- |
| **Full access** | Agent can read and write (e.g., create GitHub issues, post Slack messages) |
| **Read only** | Agent can fetch data but not modify anything |
| **Custom** | Select specific actions the agent can perform |

{% hint style="info" %}
Start with read-only for new agents. Expand permissions once you've verified the agent behaves correctly.
{% endhint %}

## Tool validation

Before an agent uses a tool, the platform validates:
- The tool connection is still active
- The agent has the required permission scope
- Rate limits haven't been exceeded

Validation failures appear in the [Activity Feed](../activity/feed.md) with clear error messages.
