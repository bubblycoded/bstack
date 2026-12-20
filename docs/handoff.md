# Handoff

The cloud coordinator cannot assume it can reach the local machine.

1. Write a self-contained task brief: inputs, outputs, acceptance check, max steps.
2. Put the brief where the local agent can read it.
3. The local agent returns a short result: diff or facts, proof, pass/fail.
4. On failure, return goal, tried, and error. Do not return the full history.

Do not put secrets in task files.
