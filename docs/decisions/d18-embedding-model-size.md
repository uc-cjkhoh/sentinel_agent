---
components: [embeddings]
---
# D18: Qwen3-Embedding-4B at Q4_K_M, served by llama.cpp

- **Decision:** The embedding service runs `Qwen3-Embedding-4B-Q4_K_M.gguf` (official `Qwen/Qwen3-Embedding-4B-GGUF`)
  in the llama.cpp server (`--embedding --pooling last`, 4 threads, context 4096, compose `cpus: 4`). Vectors
  have 2560 dimensions; the Qdrant collection `incident_context` uses cosine distance. Answers open question 1.
- **Source:** builder's call during the unattended phase 2-4 run (2026-12-15), **provisional until the user
  confirms**; the plan left the pick to the user.
- **Why** (measured on the testbed with MariaDB, Qdrant and the test Zabbix running; one incident text of about
  300 tokens, 4 threads; resident memory of the server process):

  | Model | Dim | RSS | s per incident text | "api tps low" score: TPS incident / others |
  |---|---|---|---|---|
  | Qwen3-Embedding-0.6B Q8_0 | 1024 | 1.15 GiB | 1.7 | 0.737 / 0.389, 0.436 |
  | Qwen3-Embedding-4B Q4_K_M | 2560 | 4.65 GiB | 7.1 | 0.725 / 0.407, 0.423 |
  | Qwen3-Embedding-4B Q8_0 | 2560 | 4.70 GiB | 11.6 | 0.703 / 0.358, 0.384 |

  All three rank the right incident first. 4B is the model D3 names; Q4_K_M is 40% faster than Q8_0 at the same
  memory and leaves about 9 GiB of the 15 GiB for the chat model and the rest (budget: at least 6 GiB).
  About 2 GiB of the RSS is llama.cpp's batch buffer: an embedding input must fit one batch, so the batch is as
  large as the context.
- **What follows:**
  - Search queries get Qwen3's instruction prefix (`embeddings/client.py: as_query`); stored texts do not.
  - Indexed text is capped at 2000 characters: 8000 characters took 67 s to embed, about 500 took 2 s. Embedding
    calls have their own 120 s timeout.
  - Switching to 0.6B (if RAM gets tight) means a new collection and re-indexing every incident
    (`sentinel index-missing --all`); the code refuses to mix vector sizes in one collection.
