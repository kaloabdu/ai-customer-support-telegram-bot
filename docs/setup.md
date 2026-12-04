# Setup guide

This guide is for importing the sanitized workflow into your own n8n instance.

## Prerequisites

- An n8n instance.
- A Telegram bot created through Telegram's BotFather.
- A Telegram API credential configured in n8n.
- A Google Gemini API credential configured in n8n.
- Access to a test Telegram account.

The exact model identifier in an exported workflow may not be available in every account or at every time. Select a Gemini model supported by your current n8n Gemini node and API access if the imported model setting is unavailable.

## Import

1. Open your n8n instance.
2. Use **Import from File** in the workflow menu.
3. Select `workflow/customer-support-workflow-sanitized.json`.
4. Open the Telegram Trigger node and select your own Telegram credential.
5. Open the Google Gemini node and select your own Gemini credential.
6. Check the Telegram Send Message node and confirm it uses the intended Telegram credential.
7. Review the model selection and node parameters. Resolve any import warnings before testing.

The exported credentials were deliberately removed. Reconnecting your own credentials is required.

## Test safely

1. Keep the workflow inactive while configuring it.
2. Use a test bot or a controlled test chat.
3. Start a manual/test execution using the trigger's test-listening flow as supported by your n8n version.
4. Send a simple text message such as: `Hello, what products does Kalo Tech Store sell?`
5. Inspect each node's input and output.
6. Confirm the final Telegram message is sent to the correct test chat.
7. Test unknown-information questions, for example: `What is the exact price and stock availability of a specific item?`
8. Confirm the assistant does not present unverified price or stock information as fact.
9. Review failures and execution logs before considering activation.

Do not use real customer data during initial tests.

## Before activation

- Confirm the bot identity and customer-facing wording.
- Confirm the selected Gemini model is available and working.
- Test invalid, empty, very long, and non-text Telegram messages.
- Review rate limits, retry behavior, error handling, and monitoring.
- Decide how a customer reaches a human when the bot cannot answer.
- Ensure your privacy notice and data-handling practices are appropriate for your business.

## Credentials and privacy

Never commit Telegram bot tokens, Gemini API keys, n8n credential exports, private webhook URLs, customer chat IDs, or production execution data to GitHub.
