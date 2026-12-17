---
components: []
---
# Build your own Sentinel Agent: a beginner's tutorial

**Servers break at 3 a.m. This tutorial builds the program that notices, sends one clear email, and later
answers "what happened?" in plain words, with an AI that runs on your own machine.**

You need no programming background to follow along. Every new word is explained when it first appears, every
command is written out, and every chapter ends with something you can see working.

## What you will have at the end
```mermaid
flowchart LR
  Z["Zabbix<br/>watches servers<br/>(ch. 9)"] --> R["Receiver<br/>front door<br/>(ch. 5)"]
  R --> Q[("Queue and incidents<br/>MariaDB<br/>(ch. 3-4)")]
  S["Scheduler<br/>checks data on time<br/>(ch. 10)"] --> Q
  Q --> W["Workers<br/>do the work<br/>(ch. 6)"]
  W --> M["Email<br/>(ch. 7-8)"]
  W --> V[("Memory<br/>Qdrant<br/>(ch. 11)")]
  U["You, in a browser<br/>(ch. 14)"] --> C["Chatbot<br/>(ch. 13)"]
  C --> V
  C --> L["Language model<br/>llama.cpp<br/>(ch. 12)"]
```

Think of a restaurant. The **receiver** is the waiter who writes down orders, the **queue** is the rail the
order slips hang on, and the **workers** are the cooks. The waiter never cooks, so new guests are never kept
waiting. Everything in this tutorial grows from that one idea.

## Chapters
Do them in order: each one uses what the earlier ones built.

| # | Chapter | The problem it solves |
|---|---|---|
| 1 | [The big picture and your tools](01-big-picture-and-tools.md) | "It works on my machine" |
| 2 | [The project skeleton](02-project-skeleton.md) | Code, settings and passwords with no order to them |
| 3 | [Docker and the database](03-docker-and-database.md) | A program forgets everything when it stops |
| 4 | [The job queue](04-job-queue.md) | Work gets lost, or done twice |
| 5 | [The receiver](05-receiver.md) | Other programs need a safe way to tell us something |
| 6 | [The worker and incidents](06-worker-and-incidents.md) | Raw events are not yet useful information |
| 7 | [Email](07-email.md) | Nobody has been told yet |
| 8 | [The storm guard](08-storm-guard.md) | 200 emails at once help nobody |
| 9 | [Zabbix](09-zabbix.md) | Who notices that a server is in trouble? |
| 10 | [ClickHouse checks](10-clickhouse-checks.md) | The servers are fine, but the numbers are not |
| 11 | [Embeddings and Qdrant](11-embeddings-and-qdrant.md) | Finding past incidents by meaning |
| 12 | [The language model](12-language-model.md) | Answering in sentences, without sending data away |
| 13 | [The chatbot](13-chatbot.md) | Stopping the AI from making things up |
| 14 | [The chat page](14-chat-page.md) | People need a place to ask, and strangers must not get in |
| 15 | [Test, ship and operate](15-test-ship-operate.md) | Changing it without breaking it |

Chapters 1-8 are a complete, useful product. If you stop there, you still have working alerts. Chapters 9-10
add sources, and 11-14 add the AI.

Every chapter has the same parts: **the problem**, **the options**, **why this one**, **build it**, **check it
works**, **lessons from the real build**, and **where this is in the real project**.

## Two projects: read this once
| | Mini Sentinel | Sentinel Agent |
|---|---|---|
| What | The small version **you** build here | The real product this KB describes |
| Where | A new folder on your computer | `sentinel_agent_codebase/` on the testbed ([CLAUDE.md](../../CLAUDE.md), sections 2, 5 and 6) |
| Size | The same files, trimmed | Every file in full, plus more tests and the test-only setup scripts |

- **The code follows the real code.** Every code block is the real file from the testbed repository, or a
  trimmed version of it. Paths, names, settings and function signatures are the same, and the text names every
  part it leaves out. Where a real file needs something from a later chapter, the chapter shows a smaller
  version first and says which chapter replaces it. The source is the code repository as it was on 2026-12-17:
  commit `0965c69` (tag `v0.4.0` plus the trend rule) and the uncommitted changes on top of it, which touch the
  chatbot, the language model client, the chat page and the compose files (chapters 12-14).
- **The tutorial as a whole has not been run** (*unverified*). The real files it is cut from were built and
  tested on the testbed; the trimmed versions and the chapter-by-chapter order were not. If a step fails, trust
  the error message over this page, compare with the real file, and see the troubleshooting table in
  [chapter 15](15-test-ship-operate.md).
- **Build it on your own computer**, not on the testbed (shared, and running the real system) and not inside
  this KB, which holds documents only.
- **Reasons.** "The project recorded" means the reason is in a [decision file](../decisions/README.md).
  "In general" is this tutorial's own explanation. The original [proposal](../reference/proposal.md) named many
  tools without saying why, and the tutorial says so instead of inventing a reason.

## How to read the code blocks
- A block that starts with `# file: some/path` is a **whole file**. Create it at that path.
- A block that starts with `# add to: some/path` goes **into a file you already have**. The text says where.
- In JavaScript, HTML and CSS files the same markers are written as that language's comment: `// file:`,
  `<!-- file: -->`, `/* file: */`.
- A `bash` block is typed into a terminal, inside the `mini-sentinel` folder.

More words explained: [glossary](../reference/glossary.md). Ready? Start with
[chapter 1](01-big-picture-and-tools.md).
