---
components: []
---
# D17: Warnings by email, chatbot on a small web page

- **Decision:** Warnings go out by email through an SMTP relay. In phase 4, users talk to the chatbot on one
  small web page that Sentinel Agent serves on the testbed. Replaces [D11](d11-teams-phased-delivery.md)
  (Microsoft Teams).
- **Source:** user decision, 2026-12-15, "to keep things simple".
- **Why:**
  - A Teams bot needed a public HTTPS route in to the testbed, an Azure bot and Entra app registration, and a
    Teams admin's approval. The web page needs none of these, so phase 4 is no longer blocked on other teams.
  - Email needs only an SMTP relay, with no Microsoft 365 setup.
- **What follows:**
  - Warnings: the worker sends a plain-text email (no HTML copy) per problem and per recovery. The
    recovery email is a reply to the problem email (`In-Reply-To`), so mail clients show them together
    *(builder's call)*. The storm guard and digest still apply, so an inbox is never flooded.
  - Delivery stays at-least-once: a crash after sending but before recording can repeat one email.
  - Chat page: a separate `sentinel web` process (not the receiver, which never does the work) serves one
    HTML page and a chat endpoint. No front-end framework and no build step *(builder's call)*. The answer is
    shown as text, never as HTML.
  - The SMTP relay host, port, login, sender address and recipient list are unknown (*unverified*).
    Outbound SMTP from 10.168.50.40 is not checked yet.
  - Phase 2 is tested against a Mailpit container that catches mail on the testbed *(builder's call)*, so
    building does not wait for the relay. Sending through the real relay is a separate check once its details
    are known.
  - Who may open the chat page, and how a user is identified, is open (open question 8). Built for now as
    [D22](d22-chat-access.md) says: testbed only, shared token, declared user names.
  - Warnings and chats stay on our own servers and in the company's mailboxes.
