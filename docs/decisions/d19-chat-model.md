---
components: [llm]
---
# D19: Qwen3-8B at Q4_K_M as the chat model (was 4B), 4 CPUs, thinking off

- **Change 2026-12-16 (user's choice):** the 4B answers were too simple for the user, so the chat model is now
  `Qwen3-8B-Q4_K_M.gguf` (official `Qwen/Qwen3-8B-GGUF`), the compose default for `SENTINEL_LLM_MODEL`; the
  rest of this decision (4 CPUs, context 4096, thinking off) is unchanged. Comparison below.
- **Qwen3-14B Q4_K_M measured and not adopted (2026-12-17, user's request).** Tried because the 8B answers
  "Is there any error or anomaly in clickhouse" with "no anomaly" although the prompt holds that day's 16
  data_em anomalies ([ai-chatbot.md](../concepts/ai-chatbot.md)). Same settings as the 8B (4 CPUs, context
  4096, thinking off), production `llm` stopped during the run, embeddings running; real chatbot graph,
  MariaDB and Qdrant, temperature 0.3, the ClickHouse question 3 times plus the six questions below:

  | Question | 8B | 14B |
  |---|---|---|
  | Error or anomaly in clickhouse (x3) | 11-14 s; 3 of 3 wrong: "no anomaly", #21 is not ClickHouse | 41-152 s; 3 of 3 wrong: describes #21 as the ClickHouse problem, never the data_em anomalies |
  | What happened with the api TPS today? | 65 s, right | 159 s, right, more values |
  | How long did it last? | 34 s, right | 73 s, right |
  | Which Zabbix problems flapped the most? | 37 s, right counts | 62 s, right counts, leaves out #2 |
  | Open incidents ranked by urgency | 4 s, "no open incidents" | 77 s, **invents** incidents 1001-1003 |
  | TPS drop related to the trigger file? | 52 s, right | 71 s, right |
  | Why did the payroll service crash? | 16 s, **invents** a cause and date | 16 s, right: no record |

  Memory after the run: 14B 8.1 GiB, embeddings 2.5 GiB, host 4.0 GiB available (fits, without dropping the
  embedding model). Not adopted: it does not fix the ClickHouse question, invents records on another, and is
  2-4 times slower (one answer 159 s, against a 180 s timeout). The file was deleted after the run (user's
  request to remove unused models; sha256 `500a8806...b6b81f0` to re-download). Both models invent answers on
  some questions; that is not fixed by size alone. The 8B's invented payroll answer is not new prompt wording:
  with main's system prompt it invents it 5 of 5 times at temperature 0.3 (D19's 2026-12-16 run, before the
  phase 5 prompt lines, said "no stored incident").
- **Original decision (2026-12-15):** The chat model is `Qwen3-4B-Q4_K_M.gguf` (official `Qwen/Qwen3-4B-GGUF`) in the llama.cpp
  server, compose service `llm` (profile `chat`, `0.0.0.0:8091` since 2026-12-16, `cpus: 4`, `--threads 4`, context 4096,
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
- **4B and 8B compared on the testbed (2026-12-16)**, same six questions through `/api/chat`, 4 threads, the
  embedding model loaded alongside (seconds per answer, the first includes a cold prompt cache):

  | Question | 4B | 8B | Notes |
  |---|---|---|---|
  | What happened with the api TPS today? | 16 s | 63 s | Both name #18, #20, #21 correctly; 8B adds the recovery value and #21's start time |
  | How long did it last? (follow-up) | 27 s | 45 s | Both right: 1, 7 and 1 minutes |
  | Which Zabbix problems flapped the most? | 13 s | 47 s | 4B gives the right counts (#3 and #5 twice, #2 once); 8B gives no counts and wrongly lists #19 (0 flaps); 8B's advice is more specific |
  | Open incidents ranked by urgency | 22 s | 25 s | Both list only 5 of the 12 open storm incidents: retrieval returns at most 5, so neither model can see the rest |
  | TPS drop related to the trigger file? | 31 s | 52 s | Both say no link; 8B considers all three TPS incidents and argues from timing, 4B only #21 |
  | Why did the payroll service crash? | 5 s | 8 s | Both: no stored incident matches |

  8B reasons more completely (Q1, Q5) but is not more accurate (Q3), and takes 25-63 s instead of 5-31 s.
  Memory with both models loaded: llama.cpp RSS 12.1 GiB together, host 7.0 GiB available. The largest
  remaining limits are retrieval (top 5, 800 characters each, no counts across all incidents), not the model.
- **What follows:**
  - Thinking is turned off in the server, so a user typing `/think` cannot make the CPU reason for minutes.
  - Answers are capped at 384 tokens; the client waits up to 180 s; one answer at a time ([D22](d22-chat-access.md)).
