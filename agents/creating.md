---
description: How to create a new agent.
---

# Creating an Agent

Click **New agent** on the Roster. A short form opens with four fields. When you click **Create agent**, the new agent's page opens on its **General** tab, with every tab available. You choose the persona, model, tools and capabilities there.

{% hint style="info" %}
There are no agent templates in this form. To start from a ready-made agent, install one from the [Marketplace](../marketplace/agents.md) and customise it.
{% endhint %}

## The New agent form

| Field | Required | Description |
| --- | --- | --- |
| **Category** | Yes | The kind of work the agent does: Analytics, Business, Communication, Design, Development, Education, General, HR, Legal, Marketing, Productivity, Research, Sales, Support, Writing or Custom. Choose it first |
| **Agent name** | Yes | A display name for the agent |
| **Description** | No | What the agent does, in a sentence or two. The router uses it for matching, so a clear one helps |
| **Tags** | No | Keywords that describe the agent's strengths, separated by commas |
| **Runtime** | Only if your install offers it | Local edition only. Where the agent runs: an API model, or a session on your own machine. You can change it later on the Model tab |

{% hint style="info" %}
Write a clear, specific description. The Universal Router uses it to decide when to send messages to this agent. "Handles code reviews for JavaScript and TypeScript" is better than "Code stuff".
{% endhint %}

The new agent starts on your workspace's default model, the model Auto runs on. Change it on the **Model** tab.

People with read-only access cannot create agents. **New agent** is switched off for them.

## What to set next

The agent's page opens on General. Each of these tabs sets one part of the agent:

| Tab | What you set |
| --- | --- |
| **Persona** | The agent's personality, voice and working style: no persona, a predefined one, or your own |
| **Capabilities** | The capabilities and skills the agent may use |
| **Model** | Where the agent runs, which model it answers with, and its settings |
| **Tools** | The apps the agent may use |
| **Heartbeat** | Periodic check-ins the agent makes on its own |

Click **Save** after you change a tab. See [The Agent Page](configuration.md) for each tab.

To share the agent with other workspaces, use **Share to Marketplace** on the General tab.

The agent appears on the Roster at once and is ready to receive messages through Chat.

## Testing your agent

After creating an agent, test it before relying on it for production work:

1. **Chat test** — click **Chat** on the agent's page, or open Chat and select your agent from the dropdown. Send a few messages. Check that it responds appropriately and uses its assigned tools.
2. **Review routing** — send messages in Auto mode and check that the router correctly directs relevant queries to your new agent. If not, improve the agent's description.

{% hint style="info" %}
New agents take a few routing cycles to be picked up by the semantic and cache tiers. Give it 5-10 interactions before evaluating routing accuracy.
{% endhint %}

## Prompt engineering tips

Your agent's persona prompt is the single biggest factor in response quality. Follow these guidelines:

### Be specific about the role
Bad: "You are a helpful assistant"
Good: "You are a senior TypeScript developer specialising in React performance optimisation. You review code for render bottlenecks, unnecessary re-renders, and bundle size issues."

### Define output format
Tell the agent how to structure responses: "Always list findings as numbered items with severity (HIGH/MEDIUM/LOW) and a one-line fix suggestion."

### Set boundaries
Specify what the agent should NOT do: "Do not suggest rewriting entire components. Focus on targeted fixes to the specific code provided."

### Include examples
Provide 1-2 example interactions showing the expected input and output. This dramatically improves consistency.

### Reference tools explicitly
If the agent has tools, mention them: "Use the GitHub tool to fetch pull request diffs before reviewing. Always check the latest commit, not just the PR description."
