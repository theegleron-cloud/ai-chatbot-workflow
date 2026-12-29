# AI Chatbot Workflow

By Muhammad Saad (theegleron-cloud).

A showcase of the AI chatbot pattern I build for small businesses: a chat front end (website widget or messaging channel) connected through n8n to an AI model, grounded in the business's own information, with lead/order capture and human handoff.

## How it works

1. **Message in** - the visitor's message arrives via a website chat widget or messaging webhook into n8n.
2. **AI answer** - an AI model node replies using a system prompt containing the business's services, prices, hours and FAQs, so answers stay on-topic.
3. **Intent routing** - if the visitor wants to order, book, or talk to a person, the workflow branches: capture name/phone/details, store them (sheet/database), and notify the owner.
4. **Human handoff** - anything the bot is unsure about is flagged for a human instead of guessing.
5. **Follow-up** - unanswered leads can trigger a reminder workflow (see n8n-automation-workflows).

## Design principles

- Answer only from provided business info; say so when unsure.
- Keep replies short and helpful; always offer a human option.
- No customer data is stored beyond what the owner configures.

## Honest notes

This is a personal showcase/demo repository describing my chatbot approach. It contains no client data, API keys, or claimed client results. Sanitised workflow examples can be added here.
