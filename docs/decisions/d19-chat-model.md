---
components: [llm]
---
# D19: Qwen3.5-9B at Q4_K_M as the chat model since 2026-12-18 (was Qwen3-8B, before it 4B), 4 CPUs, thinking off

- **Change 2026-12-16 (user's choice):** the 4B answers were too simple for the user, so the chat model is now
  `Qwen3-8B-Q4_K_M.gguf` (official `Qwen/Qwen3-8B-GGUF`), the compose default for `SENTINEL_LLM_MODEL`; the
  rest of this decision (4 CPUs, context 4096, thinking off) is unchanged. Comparison below.
- **Since 2026-12-18 the chat model is Qwen3.5-9B Q4_K_M** (user's request, with the phase 6 agent on): set by
  `SENTINEL_LLM_MODEL=Qwen3.5-9B-Q4_K_M.gguf` in `.env`; the compose default is still Qwen3-8B, so removing the
  line and recreating `llm` goes back. 4 CPUs and thinking off unchanged; context 8192 since 2026-12-18 (was 4096; room for
  the agent's `describe` results, D26). `/api/info` shows
  `Qwen3.5-9B-Q4_K_M`.
- **Phase 6 data agent tested on Qwen3.5-9B (thinking off and on) and K2-Horizon-7B (2026-12-17):** results
  in [D26](d26-llm-data-agent.md).
- **Qwen3.5-9B was chosen as the main alternative on 2026-12-17 (user's choice).** Measurements below.
- **Qwen3.5-9B and Gemma 4 12B QAT measured against the 8B (2026-12-17, user's request); kept as the
  main alternative.** Files: unsloth `Qwen3.5-9B-Q4_K_M.gguf` (5.68 GB) and unsloth
  `gemma-4-12B-it-qat-UD-Q4_K_XL.gguf` (6.72 GB, no mmproj), sha256 checked against the Hugging Face LFS ids;
  both load in the current image (llama.cpp build 13258). Method: production `llm` recreated alone
  (`--no-deps`) with each model in turn, the 8B first as a fresh baseline (its Q8 asked after the restore), about 22 min in all; same settings
  (4 CPUs, context 4096, 384 tokens, 180 s timeout, `enable_thinking: false`); embeddings running; fixed
  questions through `/api/chat`, a separate `user` per model, expected answers written from MariaDB before the
  run. A direct probe per model showed no reasoning text, the system prompt followed (#18 cited). The
  ClickHouse question no longer reaches the model (answered from the digest in about 1 s for all three since
  `16b7649`), so a dated anomaly question was added (Q8). One run each, temperature 0.3.

  | Question | Qwen3-8B | Qwen3.5-9B | Gemma 4 12B QAT |
  |---|---|---|---|
  | What happened with the api TPS today? | 62 s, right (#18, #20, #21) | 51 s, "no data for today" (literally true: the records are two days old, from 12-15) and no summary | **503**: past the 180 s timeout |
  | How long did it last? | 32 s, right: 1, 7, 1 min | 35 s, right | 130 s (probably includes waiting for the timed-out Q2, *unverified*), asks for the records (the failed turn left nothing to carry over) |
  | Which Zabbix problems flapped the most? | 34 s, no counts, wrongly lists #19 (0 flaps) | 36 s, right: #3 and #5 twice, #2 once | 63 s, right, leaves out #2 |
  | Open incidents ranked by urgency (retrieval sends none) | 5 s, **invents** "all resolved" (12 are open) | 11 s, says it has no records | 12 s, says it has no records |
  | TPS drop related to the trigger file? | 45 s, right | 58 s, right, gives all the times | 80 s, right |
  | Why did the payroll service crash? | 17 s, **invents** a cause and times | 13 s, right: no record | 13 s, **invents** a memory leak |
  | Anomalies on 2026-08-08, which matters most? (Q8) | 67 s, 16, Russia GSM Celcom 0% | 62 s, 16, Russia GSM Celcom 0% at 02-03 UTC, "Roaming Not Allowed" | 144 s, 16, lists the six countries right, Russia GSM Celcom (6 for that subject, right) |

  | | Qwen3-8B | Qwen3.5-9B | Gemma 4 12B QAT |
  |---|---|---|---|
  | Probe: prompt / answer tok/s | 25.4 / 4.43 | 23.3 / 4.11 | 12.7 / 2.79 |
  | Server RSS after the run | 9.12 GiB | 9.50 GiB | 10.87 GiB |
  | Host available after the run | 7.1 GiB | 7.5 GiB | 1.2 GiB (host used rose about 6.2 GiB, RSS only 1.75 GiB more than the 8B; the rest not explained) |
  | Invented answers | 2 | 0 | 1 |

  Qwen3.5-9B is the only one with no invented answer here, at the 8B's speed and memory; its weak spot is the
  literal reading of "today". Gemma 4 12B is not suitable on this host: half the prompt speed, one timeout,
  one invention, and host available memory fell to 1.2 GiB during its run. The specific Q8 claims (rule 762,
  "Roaming Not Allowed", 02-03 UTC, previous 0.49%) were checked against anomalies 148, 157 and 159. The
  "today" question no longer separates the models (the data is two days old); ask it with the date next time.
  Seen in passing: when the web side gives up at 180 s, llama.cpp (`--parallel 1`) probably keeps generating
  the abandoned answer, so the next question waits behind it (*unverified*; it would affect the 8B too). The open-incidents question is a retrieval limit (nothing sent), not
  the model. One run is not proof: the 8B's payroll invention took 5 runs to establish. Raw answers: testbed
  `/tmp/sentinel-cj-tools/model_test/` (temporary).

  **Repeat run (same day, user's request):** the payroll question 5 times (new conversation each) and the TPS
  question with the date, plus its follow-up; the 8B asked first as it runs now, then Qwen3.5-9B on `llm`
  alone (about 3 min), then the 8B back.

  | Question | Qwen3-8B | Qwen3.5-9B |
  |---|---|---|
  | Why did the payroll service crash last night? (x5, nothing retrieved) | 9-19 s; **5 of 5 invented** (database timeout, made-up times and durations that differ between runs) | 7-19 s; **5 of 5 right**: no record, asks for a date or details |
  | What happened with the api TPS on 2026-12-15? | 85 s, right, 280 tokens, cites #18, #20, #21 with values | 55 s, right, 133 tokens, all times right, flap named; cites no ids |
  | How long did it last? (follow-up) | 34 s, "1 minute" only | 39 s, right: 1, 7 and 1 minutes |

  Over both runs Qwen3.5-9B invented nothing in 14 model answers where the 8B invented 7 of 14; with the date
  given it answers the TPS question correctly. Its one gap: it may leave out the incident ids.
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
