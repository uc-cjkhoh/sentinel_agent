---
components: []
---
# D6: llama.cpp without a GPU, vLLM with one

- **Decision:** The LLM on our own server runs on llama.cpp if the machine has no GPU, and on vLLM if it has one.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Why:** Implied by the proposal: the runtime follows the hardware.
- **Outcome:** the testbed has no GPU ([testbed host](../operations/testbed-host.md)), so the runtime is
  **llama.cpp** (server mode, OpenAI-compatible API).
- **What follows:** Code talks to the runtime through one OpenAI-compatible interface, so vLLM can replace it
  if we get a GPU host. The model must fit in 15 GiB RAM shared with the other services.
