---
components: []
---
# D11: Microsoft Teams, one-way warnings first, chatbot later

**Superseded on 2026-12-15 by [D17](d17-email-warnings-web-chat.md)** (email warnings, web chat page).
Kept as a record; nothing below applies any more.

- **Decision:** Users get warnings, and will later talk to the chatbot, in Microsoft Teams. Warnings come first,
  through a one-way Teams Workflows webhook; the two-way Teams bot for the chatbot comes in phase 4.
- **Source:** user decision.
- **Why:** A one-way webhook needs only outbound HTTPS from 10.168.50.40. A Teams bot needs Microsoft
  to reach a public HTTPS address, which needs work from the network team (reverse proxy or tunnel) and an
  Azure bot registration.
- **What follows:**
  - Phases 1-3 only need outbound HTTPS to the Workflows webhook. Outbound HTTPS from the testbed works; the
    webhook address itself is checked once we have a webhook URL.
  - A recovery posts a new card; a one-way webhook cannot edit the earlier message.
  - Phase 4 waits for a route in from the internet, the Azure bot and Entra app registration, and approval
    from a Teams admin. Only the bot's route is opened, and the Microsoft token on every request is checked.
  - Warnings and explanations are stored in the company's Microsoft 365 account.
