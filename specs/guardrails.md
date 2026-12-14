# Guardrails

Rules for every task. If a task seems to need breaking one, stop and ask.

## Money

1. Amounts are 64-bit integers in the currency's smallest unit. Never use floating-point numbers, not even in tests.
2. Only `money` multiplies or rounds amounts. Only `wallet` creates changes to `wallet`, `ledger` and `adjustment`.
3. The lines of every ledger entry sum to zero. `wallet` refuses to create one that does not.
4. Money and the reason it moved are saved in the same transaction. Never in two steps.
5. Ledger entries and results are never updated or deleted. Every write to them requires that the item does not exist.
6. Placing a bet or requesting a withdrawal can never make the balance negative. Only a correction or an adjustment can.

## Repeats and failures

7. Every operation is safe to repeat with the same ID. The second time changes nothing and returns the first answer.
8. Every change to a wallet requires that its version has not changed. If it has, read everything again and start over.
9. A timeout from DynamoDB means "unknown", not "failed". Repeat with the same ID.
10. When DynamoDB refuses a write for lack of capacity, the API retries immediately and settlement workers pause.
11. Never decide that a bet is unsettled from the index alone. The condition on the bet itself decides.
12. Acknowledge a provider or delete a queue message only after the work is saved.

## Code

13. Modules only import each other in this direction: `settlement` → `betting` → `wallet` → `money`, and `payments` → `wallet`. Any module may use `platform`. `adapters` contains no business rules.
14. No new service, database, queue, cache or library without approval.
15. Every item stays under 1 KB.
16. Configuration holds every limit and delay. The starting values are in the tasks.

## Tests

17. Concurrency tests run against real DynamoDB tables in the test account. The local version does not return transaction conflicts.
18. Every test that moves money ends by checking that all entries sum to zero, and that each wallet equals the sum of its ledger lines.
19. Failure tests stop the process at each step, not only at the end.

## Data and access

20. Logs and events contain the opaque user ID only, with no personal data.
21. The agent has no access to production, real user data or real credentials. It never deploys.
