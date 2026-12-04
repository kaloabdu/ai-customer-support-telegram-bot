# Workflow explanation

This document describes the four nodes in the supplied n8n workflow export.

## 1. Telegram Trigger

**Purpose:** Starts an execution when the Telegram bot receives a message update.

**Configured update:** `message`

**Design note:** The current workflow is designed around incoming text messages. It does not include separate handling for photos, voice notes, documents, or other Telegram update types.

## 2. Edit Fields

**Purpose:** Creates a predictable set of fields from the Telegram update.

| Output field | Source expression | Purpose |
|---|---|---|
| `customer_name` | `message.from.first_name` | Customer's Telegram first name |
| `username` | `message.from.username`, or `unknown` | Telegram username when present |
| `chat_id` | `message.chat.id` | Destination for the reply |
| `customer_message` | `message.text`, or an empty string | Text passed to Gemini |

**Design note:** `chat_id` is routing data. Treat it as private operational information; do not expose it in public screenshots or logs.

## 3. Message a model (Google Gemini)

**Purpose:** Generates a response using two message contents:
- a system instruction identifying the assistant as Kalo Tech Store's customer support assistant;
- the incoming `customer_message`.

The system instruction asks the model to be concise and professional, ask relevant questions, and avoid inventing prices, availability, delivery, or order information.

**Important limitation:** The workflow does not provide Gemini with a product catalogue, inventory feed, order database, or delivery system. The prompt's instruction not to invent facts is a safeguard, not a substitute for verified data access or human review.

## 4. Send a text message (Telegram)

**Purpose:** Sends the generated text to the chat identified by `chat_id`.

The destination is mapped from the Edit Fields node. The message body is mapped from the Gemini response text.

**Reliability note:** The exported node is configured with retries. Its error behavior should be reviewed and tested in the target n8n instance; a retry setting alone does not guarantee successful delivery.

## End-to-end flow

`Telegram Trigger → Edit Fields → Message a model → Send a text message`
