# n8n — MS Teams HR Bot (Ask & Reply)

A conversational **HR assistant** foundation built in [n8n](https://n8n.io/). It pairs a chat trigger
with an AI Agent so employees can ask HR-related questions and get instant, natural-language answers —
ready to be connected to Microsoft Teams and your own HR knowledge base.

## What it does

- Listens for incoming chat messages.
- Routes each message to an **AI Agent** powered by OpenAI (GPT-4o-mini).
- Returns a conversational reply.

This provides a clean, minimal base that you can extend with a system prompt, an HR policy knowledge
base, memory, and a Microsoft Teams channel.

## Nodes & flow

```
When chat message received  →  AI Agent  ←  OpenAI Chat Model
```

## Requirements

- An n8n instance (cloud or self-hosted)
- An **OpenAI** credential

## Setup & extension ideas

1. Import the workflow JSON into n8n.
2. Connect your OpenAI credential.
3. Tailor the agent to your organization:
   - Add a **system prompt** describing the HR bot's tone and scope.
   - Attach a **vector store / knowledge base** of HR policies for grounded answers.
   - Add **memory** for multi-turn conversations.
   - Swap the chat trigger for a **Microsoft Teams** trigger to deploy it where your team works.

## Security note

No credentials or secrets are stored in this repository — connect your own through n8n's credential
manager.
