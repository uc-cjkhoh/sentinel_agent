---
components: []
---
# D6: llama.cpp on CPU-only hosts, vLLM on GPU hosts

- **Decision:** The self-hosted LLM runs on llama.cpp if the system has only a CPU, and on vLLM if it has a GPU.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Rationale:** Stated implicitly: the runtime follows the hardware.
- **Outcome:** the testbed has no GPU ([testbed host](../operations/testbed-host.md)), so the runtime is
  **llama.cpp** (server mode, OpenAI-compatible API).
- **Consequences:** Code talks to the runtime through one OpenAI-compatible interface, so vLLM can replace it
  if a GPU host appears. Model size must fit 15 GiB RAM shared with the other services.
