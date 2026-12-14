# Specs

What an engineer needs to build this design with an AI agent.

| File | Use |
|---|---|
| [guardrails.md](guardrails.md) | Rules for every task. Give it to the agent each time |
| [tasks.md](tasks.md) | 13 tasks in order, with what to build and how to accept it |
| [examples.md](examples.md) | A ledger entry and an event, with real fields |

## How to run a task

1. Start a new agent session for each task, on its own branch.
2. Use the prompt below. Replace `N`, and add the documents the task lists under "Read".
3. Review the plan before any code is written. If it contradicts a document, fix the document or the plan first.
4. Check every acceptance criterion yourself. The agent saying it passes is not enough.
5. A second engineer reviews any change to `wallet`, `money` or `settlement`.

```text
Read specs/guardrails.md and task N in specs/tasks.md, plus the documents listed
under "Read" in that task.

First, reply with a short plan: the files you will create or change, the tests you
will write, and anything in the documents that is unclear or contradictory. Wait
for my approval.

Then write the tests for the acceptance criteria and show that they fail. Implement
the task until they pass. Do not change files outside the task, and do not weaken a
test to make it pass.

Finish with the list of acceptance criteria and, for each one, the test that proves
it and its output. Say clearly if one is not met.
```

## Before task 1

A person must confirm these, because the design depends on them:

- [ ] AWS accepts a quota of 115,000 write units/s on `bet` and `ledger`, 150,000 on `bet_by_market`, 65,000 write and 145,000 read units/s on `wallet`, and 60,000 read units/s on `market`.
- [ ] Every result carries a version that increases per market.
- [ ] The payment provider pays a repeated withdrawal ID only once, and repeats the same ID for the same deposit.

If one is not true, stop and go back to the design.
