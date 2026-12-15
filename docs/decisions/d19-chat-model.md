---
components: [llm]
---
# D19: Qwen3-4B at Q4_K_M as the chat model, 4 CPUs, thinking off

- **Decision:** The chat model is `Qwen3-4B-Q4_K_M.gguf` (official `Qwen/Qwen3-4B-GGUF`) in the llama.cpp
  server, compose service `llm` (profile `chat`, `127.0.0.1:8091`, `cpus: 4`, `--threads 4`, context 4096,
  `--reasoning off --reasoning-budget 0`). The embedding service drops to 3 CPUs, so the two together leave
  one vCPU for everything else. Answers open question 2.
- **Source:** builder's call during the unattended phase 2-4 run (2026-12-15), **provisional until the user
  confirms**.
- **Why** (testbed, 2026-12-15; prompt of 560 tokens = system prompt plus five retrieved incidents, answer of
  about 80 tokens; RSS of the server process at context 4096):

  | Model | Threads | Prompt tok/s | Answer tok/s | Seconds per answer | RSS |
  |---|---|---|---|---|---|
  | Qwen3-8B Q4_K_M | 6 | 36.8 | 6.1 | 26.6 | 8.45 GiB |
  | Qwen3-4B Q4_K_M | 6 | 65.0 | 10.1 | 16.7 | 4.67 GiB |
  | Qwen3-4B Q4_K_M | 4 | 48.3 | 7.4 | 22.4 | 4.67 GiB |
  | Qwen3-4B Q4_K_M, embedding running alongside | 4 | 44.1 | 7.0 | 24.1 | 4.67 GiB |
  | Qwen3-1.7B Q8_0 | 6 | 101.5 | 14.9 | 11.1 | 2.71 GiB |

  All named incident #18 and its values. 8B plus the embedding model (4.65 GiB) would take about 13 GiB of the
  15.4 GiB on a shared host; 4B leaves about 5 GiB. 1.7B is faster but its answers were vaguer. An earlier 8B
  run at 1 token/s was taken while an embedding job competed for the CPUs and is not counted.
- **What follows:**
  - Thinking is turned off in the server, so a user typing `/think` cannot make the CPU reason for minutes.
  - Answers are capped at 384 tokens; the client waits up to 180 s; one answer at a time ([D22](d22-chat-access.md)).
