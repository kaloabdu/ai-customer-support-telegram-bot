# AI Customer Support Telegram Bot

An AI-assisted customer support workflow for **Kalo Tech Store**, built with **n8n, Telegram, and Google Gemini**.

The workflow receives a customer's Telegram text message, prepares a small set of customer fields, sends the message to Gemini with store-specific instructions, and returns Gemini's response to the same Telegram chat.

> **Project status:** Initial working workflow / portfolio demonstration. The published workflow is inactive and has its account credentials removed. You must configure your own Telegram and Gemini credentials before running it.

## Demo

Add your own screenshots to `screenshots/` and replace the placeholders below:

| Workflow | Telegram conversation |
|---|---|
| `screenshots/workflow-overview.png` | `screenshots/telegram-conversation.png` |

Do not publish customer names, usernames, chat IDs, API keys, tokens, private messages, or other personal information in screenshots.

## What it does

1. **Receives a Telegram message** using a Telegram Trigger.
2. **Prepares customer data** using an Edit Fields node:
   - `customer_name`
   - `username`
   - `chat_id`
   - `customer_message`
3. **Generates a business-oriented reply** using Google Gemini and a system prompt for Kalo Tech Store.
4. **Sends the reply back** to the customer's Telegram chat.

## Architecture

```mermaid
flowchart LR
    A[Customer sends Telegram message] --> B[Telegram Trigger]
    B --> C[Edit Fields<br/>Extract customer details]
    C --> D[Google Gemini<br/>Generate store-specific reply]
    D --> E[Telegram<br/>Send reply]
    E --> F[Customer receives response]
```

## Technology stack

- **n8n** — workflow orchestration and integration.
- **Telegram Bot API** — receives customer messages and sends replies.
- **Google Gemini** — generates responses using the configured business instructions.

## Important behavior and safeguards

The system prompt instructs the assistant to:
- communicate politely and concisely as Kalo Tech Store's support assistant;
- ask relevant questions when it needs more information;
- avoid inventing prices, stock availability, delivery fees, delivery times, or order information;
- say when information needs to be checked with the shop team; and
- never claim an order was placed or confirmed unless a system verifies it.

These are prompt-level instructions, not a guarantee that a language model can never make a mistake. The current workflow has no connected product catalogue, inventory system, order database, CRM, or human-handoff mechanism. Important customer-facing answers should therefore be monitored and verified.

## Repository structure

```text
.
├── README.md
├── workflow/
│   └── customer-support-workflow-sanitized.json
├── docs/
│   ├── architecture.md
│   ├── workflow-explanation.md
│   ├── setup.md
│   └── limitations-and-roadmap.md
└── screenshots/
    └── README.md
```

## Setup

See [`docs/setup.md`](docs/setup.md) for the import and configuration steps.

## Documentation

- [Architecture](docs/architecture.md)
- [Node-by-node workflow explanation](docs/workflow-explanation.md)
- [Setup guide](docs/setup.md)
- [Limitations and future improvements](docs/limitations-and-roadmap.md)

## Security and publishing

The JSON file in this repository is a sanitized export. Credentials, webhook IDs, workflow-level identifiers, instance metadata, and pinned data are removed. Node IDs are retained because n8n uses them to preserve workflow connections.

Before publishing, inspect the export and screenshots again. Never commit `.env` files, API keys, Telegram bot tokens, credential exports, private customer conversations, or raw production execution data.

## Verification status

This repository documents the workflow structure present in the supplied n8n export. The sanitized JSON was checked for valid JSON syntax and retained node connections. This packaging step does **not** prove that the workflow runs in another n8n instance: credentials, model availability, Telegram configuration, and runtime behavior must be tested in the target environment.

## Future improvements

See [`docs/limitations-and-roadmap.md`](docs/limitations-and-roadmap.md).
