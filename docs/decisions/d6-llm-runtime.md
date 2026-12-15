---
components: []
---
# D6: llama.cpp on CPU-only hosts, vLLM on GPU hosts

- **Decision:** The self-hosted LLM runs on llama.cpp if the system has only a CPU, and on vLLM if it has a GPU.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Rationale:** Stated implicitly: the runtime follows the hardware.
- **Consequences:** The choice waits on the host investigation of 10.168.50.40. Code should talk to the runtime through one interface so either can sit behind it.
