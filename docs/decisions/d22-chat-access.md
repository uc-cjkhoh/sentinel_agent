---
components: [web]
---
# D22: Chat page behind a shared token, on the testbed only, one answer at a time

- **Decision** (answers open question 8 for now):
  - `sentinel web` listens on port 8092, published on the testbed as `127.0.0.1:8092` only. Users reach it
    through an SSH tunnel until the user decides who else may open it. **Overridden 2026-12-16 by the user:**
    published on `0.0.0.0:8092`, so any LAN machine opens `http://10.168.50.40:8092` in plain HTTP, token
    included; the SSH tunnel is optional ([topology](../architecture/topology.md#reaching-it-from-a-remote-machine)).
  - Every `/api/chat`, `/api/chat/stream` and `/api/info` call needs the header `X-Sentinel-Token` equal to `SENTINEL_WEB_TOKEN` (at least 16
    characters, compared in constant time). The page asks for the token once and keeps it in the tab's
    `sessionStorage`.
  - The user id is the name the user types on the page (`^[A-Za-z0-9._-]{1,64}$`). It is **declared, not
    verified**: anyone with the token can use any name. It only scopes memory ([D21](d21-long-term-memory.md)).
  - One answer at a time across all users; a second question while one is being answered gets 429 "busy".
    Each user id may ask 10 questions per 10 minutes (429 after).
  - A question is plain text of 1-2000 characters (422 otherwise). Answers are shown with `textContent`, never
    as HTML.
- **Source:** builder's call (2026-12-15), safest default; **provisional until the user answers open
  question 8**.
- **Why:** nothing outside the testbed can reach the page, so no login system is built before the user says
  who the users are. Since the 2026-12-16 override the page is on the LAN with only the shared token, still
  no per-user login; the rest of this decision stands.
