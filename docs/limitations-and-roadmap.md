# Limitations and roadmap

## Current capabilities

Based on the supplied workflow export, the current implementation:
- receives Telegram message updates;
- extracts a customer's first name, username, chat ID, and text message;
- sends the text to Google Gemini with Kalo Tech Store-specific instructions;
- sends Gemini's generated text back to the Telegram chat.

## Current limitations

The supplied workflow does **not** show:
- a searchable product catalogue;
- live product prices or stock availability;
- delivery fee or delivery-time lookup;
- order creation, tracking, or confirmation;
- persistent lead storage or CRM integration;
- human-agent handoff;
- analytics or a customer conversation history store;
- explicit branching for non-text messages.

The workflow name includes “Lead Management,” but the exported implementation does not currently persist or manage leads. Describe it publicly as an **AI customer support bot/workflow** until lead-management features are actually implemented.

## Suggested next milestones

These are proposed improvements, not current features.

### Milestone 1 — Input and failure handling
- Add a clear path for empty messages and unsupported message types.
- Add a controlled fallback when Gemini fails or returns an empty response.
- Review Telegram/Gemini rate limits and retry behavior.
- Add basic execution monitoring.

### Milestone 2 — Verified product information
- Connect a maintained product catalogue.
- Retrieve product details before asking the model to answer product-specific questions.
- Return an explicit “not found / needs staff confirmation” result when data is missing.
- Test stale prices, unavailable items, ambiguous product names, and conflicting records.

### Milestone 3 — Lead capture
- Define what qualifies as a lead.
- Collect only necessary contact and inquiry information with appropriate notice.
- Store leads in a controlled database or CRM.
- Prevent duplicate records and validate required fields.

### Milestone 4 — Human handoff
- Add a route for complaints, uncertain answers, purchase intent, and requests for a person.
- Notify the shop team through an agreed channel.
- Track handoff status so customers are not told that a person has been notified unless notification succeeds.

### Milestone 5 — Evaluation
- Create a test set of realistic customer questions.
- Measure factual accuracy, unsupported claims, response latency, failure rate, and successful handoffs.
- Review a sample of real interactions with private information removed.
