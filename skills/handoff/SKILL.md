---
name: handoff
description: Move work between the cloud coordinator and the local agent with a self-contained brief and a short result.
---

# handoff

Move work between the cloud coordinator and the local agent.

## Steps

1. Write a self-contained brief: inputs, outputs, acceptance check, max steps.
2. The local agent returns a short result with proof.
3. On failure, return goal, tried, and error only.

Do not put secrets in the brief.
