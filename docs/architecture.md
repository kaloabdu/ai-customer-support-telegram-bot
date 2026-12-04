# Architecture

## System boundary

The current workflow begins when a customer sends a text message to the configured Telegram bot and ends when a generated reply is sent to that Telegram chat.

### Components and responsibilities

| Component | Responsibility | Input | Output |
|---|---|---|---|
| Telegram Trigger | Receives Telegram message updates | Telegram update | Message event |
| Edit Fields | Extracts customer context | Telegram message event | Customer name, username, chat ID, message |
| Google Gemini | Generates a response under the Kalo Tech Store system prompt | Customer message + system instructions | Generated text |
| Telegram Send Message | Delivers the generated response | Chat ID + generated text | Telegram reply |

## Data flow

```mermaid
sequenceDiagram
    participant Customer
    participant Telegram
    participant n8n
    participant Gemini

    Customer->>Telegram: Send text message
    Telegram->>n8n: Message update
    n8n->>n8n: Extract name, username, chat ID, message
    n8n->>Gemini: Send customer message + store instructions
    Gemini-->>n8n: Generated response text
    n8n->>Telegram: Send response to chat ID
    Telegram-->>Customer: Display response
```

## Current boundary and integrations

Connected in the supplied workflow:
- Telegram Trigger
- n8n Edit Fields
- Google Gemini
- Telegram Send Message

Not connected in the supplied workflow:
- product catalogue or product database
- live stock/inventory
- pricing or delivery-rate source
- order management
- CRM or persistent lead storage
- human-agent handoff

The workflow therefore generates replies from the incoming message and the configured prompt; it does not look up live business records.
