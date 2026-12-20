# bstack

**bstack: engineer the stack, then use it, then spend fewer tokens.**

A personal agent stack. One coordinator routes work. Skills carry the repeated instructions. A coding task is done when a check that can fail has passed and the evidence is attached.

Priority order:

1. Great engineering of the stack and the local agent.
2. Great intended usage on that base.
3. Lower token cost as the result of fewer retries and unverified drafts.

Start with `/bstack-mode` for any task that needs rigor. For coding work, run `/prove-it` before calling the task done.

Free and MIT-licensed, built by [Praveen Bandi](https://github.com/bubblycoded) ([@bubblycoded](https://x.com/bubblycoded)), for daily use.

## Install

Copy this repository into your agent's skills directory, or open the folder as a Cursor plugin. Then invoke `/bstack-mode`.

## Skills

| Skill | Use it when |
|---|---|
| `/bstack-mode` | Default entry. Route the task, pick the skill, keep the brief short. |
| `/prove-it` | A coding change needs a failing check, the smallest fix, the repo tests, and evidence. |
| `/review` | A diff needs findings tied to a file, a failure, or a missing test. |
| `/inbox` | Mail needs a capped search and a draft. Sending waits for the owner. |
| `/research` | A question needs a dated brief that can be reused. |
| `/handoff` | Work must move between the cloud coordinator and the local agent. |

## Intended usage

| Usage | Done looks like |
|---|---|
| Local-agent coding | A change with tests and a green suite |
| Repo coding | A scoped change with the thin proof loop |
| PR review | Evidence-backed findings. Posting waits for review |
| Daily coordinator | Routed work, recorded decisions, local handoff |
| Inbox | Capped search and reply drafts |
| Research | A dated brief reused while it is still current |

## Safety

Ask before sending messages, spending money, deleting data, deploying, or handling login/2FA.

## Docs

- [Why bstack](docs/why.md)
- [Ethos](ETHOS.md)
- [Skills](docs/skills.md)
- [Proof loop](docs/proof.md)
- [Handoff](docs/handoff.md)

## License

MIT
