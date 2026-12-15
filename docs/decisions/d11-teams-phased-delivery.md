---
components: []
---
# D11: Microsoft Teams, one-way warnings first, chatbot later

- **Decision:** Users receive warnings and will talk to the chatbot in Microsoft Teams. Warnings go first
  through a one-way Teams Workflows webhook; the interactive Teams bot for the chatbot follows in phase 4.
- **Source:** user decision.
- **Rationale:** A one-way webhook needs only outbound HTTPS from 10.168.50.40. A Teams bot needs Microsoft
  to reach a public HTTPS endpoint, which needs network-team work (reverse proxy or tunnel) and an Azure bot
  registration.
- **Consequences:**
  - Phases 1-3 depend only on outbound HTTPS to the Workflows webhook (general outbound HTTPS from the
    testbed works; the webhook host itself is checked once a webhook URL exists).
  - A recovery posts a new card; one-way delivery cannot edit the earlier message.
  - Phase 4 is blocked on an inbound route, the Azure bot and Entra app registration, and Teams admin
    approval. Only the bot route is exposed, and every request's Microsoft token is verified.
  - Warnings and explanations are stored in the company's Microsoft 365 tenant.
