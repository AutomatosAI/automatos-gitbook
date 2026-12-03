---
description: The agent's page: its seven tabs, Save, status, and what each setting does.
---

# The Agent Page

Each agent has one page. Click an agent on the [Roster](roster.md) to open it. Everything about the agent is on this page: its details, persona, capabilities, model, tools, heartbeat and activity.

<!-- IMAGE: An agent's page showing the head and the tab row -->

## The head

The head at the top of the page shows the agent's icon, name, job title, category and model. It holds these controls:

- **Status.** Choose **Active** or **Paused**. A paused agent does not run. If the agent has tasks in progress, you are asked to confirm first.
- **Chat.** Opens Chat with this agent.
- **Pin to Chat** or **Unpin from Chat.** You can pin up to six agents to Chat. A pinned agent shows a pin mark on the Roster.
- **Save.** Saves your changes. See [Saving](#saving).

### When an agent cannot run

An agent that cannot run shows **Error** instead of its status, on the page, on the Roster and in the agent list. A band under the head, on every tab, says why. Where there is a fix, the band says what it is. Examples are a missing or refused key, a retired model, or a model outside your limit.

### Read-only access

A viewer can open every tab and read every setting. A viewer cannot change anything: Save, status, Pin, Share to Marketplace and Delete are not shown.

## Saving

You can change several tabs and save once. **Save** saves every tab you changed. If part of a save fails, the page names that part and tells you whether the rest was saved.

- A tab with unsaved changes carries a mark.
- A bar at the foot of the page says **Unsaved changes** and offers **Discard** and **Save**.
- If you leave the agent with unsaved changes, the page asks whether to **Save**, **Discard** or **Stay**.

The switches on the **Capabilities** tab are the exception. They save at once.

## General

The agent's identity.

| Setting | Description |
| --- | --- |
| **Agent name** | Required. The display name |
| **Job title** | A short role label shown under the agent's name on the Roster card |
| **Description** | What the agent does. The router uses it to match messages to agents |
| **Category** | The kind of work the agent does |
| **Tags** | Keywords that describe the agent's strengths |

The tab also shows facts about the agent: its type, when it was created, when it was last updated, and its agent ID, which you can copy. Where team rooms are switched on, it lists the rooms the agent is in.

**Share to Marketplace** shares a copy of the agent so other workspaces can install it. The agent stays in your workspace and you are credited as its creator. Trusted creators (5+ approved items) are published at once. New contributors go through a quick review.

**Delete agent** removes the agent, its settings, Heartbeat and history. You are asked to confirm. This cannot be undone.

## Persona

How the agent speaks and what it puts first. Choose one of three options:

- **No persona**: default behaviour.
- **Predefined**: choose a ready persona. Filter the list by category, and use **Show system prompt** to read what a persona says before you choose it.
- **Custom**: write your own persona prompt. It is added before every task. Choose Predefined first, then Custom, to start from a ready persona.

## Capabilities

Two lists of switches:

- **Capabilities** are what your workspace took from the [Marketplace](../marketplace/capabilities.md). Turn on the ones this agent may use.
- **Skills** are the workspace's written know-how that the agent can follow. Manage the skills themselves on the **Skills** page under Agent Management.

If a list is empty, enable items in the Marketplace first.

## Model

Where the agent runs and the model it answers with.

**Runtime** (local edition only):

- **API model** runs on your workspace's keys or OpenRouter, in the cloud.
- **Session on your machine** runs in your own CLI login, such as Claude Code, on your computer. It needs a paired host to be online. Choose the CLI, an optional model, the workspace folder, whether each ticket runs in its own git worktree, and the permission mode.

For an API model, click the model field to open the model picker. Models are grouped by provider. A provider with no working key says what a key would add.

| Setting | Description |
| --- | --- |
| **Temperature** | Controls creativity (0 = deterministic, higher = more creative) |
| **Max output tokens** | Maximum response length |
| **Top P**, **Frequency penalty**, **Presence penalty** | Advanced sampling settings, under **Advanced** |

{% hint style="warning" %}
Changing an agent's model may affect its behaviour and cost. Test after switching.
{% endhint %}

If the agent cannot run, the model field says why, for example that the key was refused, the model is retired, or it is outside your limit. Settings → Models lists every agent that cannot run.

## Tools

The apps this agent may use. Tick the connected apps you want to give it.

- An app the agent has but your workspace has not connected is marked **Not connected**. Connect it or untick it.
- An app whose sign-in has expired is marked **Sign-in expired**. Click **Reconnect**.
- To find an app that is not connected yet, search from this tab and click **Connect**. When the sign-in finishes, the app is ticked for this agent and is connected for the whole workspace.

Only a workspace owner or admin can connect apps. Anyone else is asked to request it from one. See [Assigning Tools to Agents](../tools/assigning.md).

## Heartbeat

Heartbeat makes the agent wake up on a schedule and check in on its own, with minimal context (no conversation history) to keep costs low.

| Setting | Description |
| --- | --- |
| **Enable Heartbeat** | Turns the agent's heartbeat on |
| **Interval** | How often it runs. Choose every 15 minutes, every 30 minutes, every hour, every 2 hours, every 4 hours, every 8 hours, or daily |
| **Active Hours** | The hours it may run. Inherit the workspace's hours, or set a start and end |
| **Heartbeat Prompt** | What the agent checks on each run |
| **Auto-Act on Findings** | Lets the agent act on what it finds |
| **Report To** | Where results go. See below |

**Report To** has three choices:

| Choice | What happens |
| --- | --- |
| **Workspace notifications** | Results go to your workspace's notification channels, set in Settings → Notification preferences |
| **Auto (assign task)** | A board Task is created and assigned to Auto. Auto picks it up on its next check |
| **Webhook URL** | Results are sent as JSON to the URL you enter |

**Run Now** runs the heartbeat once, using the settings you have saved. It does not use changes you have not saved. **Last Heartbeat Result** shows how the latest run went.

## Activity

A read-only view of what the agent has done. Everyone who can open the page can read it.

| Section | What it shows |
| --- | --- |
| **Summary** | Success rate, tasks done, average response time |
| **Tasks** | How many Tasks were completed and how many failed |
| **Usage** | Total tokens used, total cost, average tokens per task, total requests |
| **Recent activity** | The last 30 days. Each row is marked Routine, Playbook, Task, Mission or Chat, with its result. Click **Show more** for more rows |
| **Reports** | The agent's reports from the last 30 days, with how many are OK or need attention, the average grade and how many are ungraded |
| **Asks** | Where team rooms are switched on: what the agent asked other agents and what they asked it, in the rooms you are in |
| **Replies in rooms** | Where team rooms are switched on: the agent's replies in rooms you are a member of, newest first. Each links to its room |

Recent activity lists a chat only if the chat took place after the update that added this. Earlier chats are not listed.

Reports are created when the agent runs a heartbeat or delivers one. See [Activity → Reports](../activity/reports.md). For costs across the whole workspace, see [Analytics → LLM & Costs](../analytics/llm-costs.md).
