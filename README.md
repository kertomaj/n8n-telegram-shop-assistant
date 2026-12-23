# Telegram shop assistant

[n8n portfolio](https://github.com/kertomaj) · Technical case study · 5 nodes

Shoppers often ask a follow-up without repeating the product name. This Ukrainian-language assistant uses chat context to answer questions about a fictional embroidered clothing store.

## Workflow overview

```mermaid
flowchart TD
  N0["Telegram message"]
  N0 --> N1["AI agent"]
  N1 --> N2["Use store guide and chat memory"]
  N2 --> N3["Telegram response"]
  style N2 fill:#373080,color:#fff,stroke:#a5b4fc
```

The store guide lives in the agent prompt. Simple Memory uses the Telegram chat ID. The assistant has no live inventory or checkout integration.

## Test environment

Connect a test Telegram bot and OpenRouter. Replace the sample sizing and delivery policies with verified information. Use two private chats to test memory isolation.

## Example test

> Підбираю жіночу вишиванку. Обхват грудей 96 см. Який розмір розглянути?

Check the suggestion against the sample size chart. Follow up with “А як щодо талії?” and verify that the assistant keeps the product context.

## Before deployment

Avoid collecting payment details in chat. Treat group chats as shared memory and keep private customer conversations in separate chats.

---

This repository documents the design. The example describes expected behavior and uses synthetic data.
