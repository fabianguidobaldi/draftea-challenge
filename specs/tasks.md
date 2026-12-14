# Tasks

Do them in order. Each one needs the rules in [guardrails.md](guardrails.md) and the prompt in [README.md](README.md). Starting values are ours, and can be tuned.

## 1. Project and modules

**Read:** `docs/architecture.md` (Code organization), decision 006

**Build:** One Go application that starts as `api`, `settlement` or `background`, or runs one scheduled job and exits.

```text
cmd/app/        starts the role or job it is given
internal/
  money/        amounts, currencies and rounding
  wallet/       moves money
  betting/      bets
  payments/     deposits and withdrawals
  settlement/   results and settlement
  platform/     DynamoDB transactions, queue, Kafka
  adapters/     odds, results and payment providers
```

Also the tables and indexes from `docs/data-and-events.md`, as code, for the test account.

**Accept when:**

- [ ] One image starts in each role, and stops cleanly when asked.
- [ ] The build fails if a module imports another in a direction the guardrails do not allow. Prove it with an example that breaks the rule.
- [ ] The build fails if code outside `wallet` names the `wallet`, `ledger` or `adjustment` tables.

## 2. Money and rounding

**Read:** `docs/assumptions.md` (Second country), rules 1 and 2

**Build:** Amounts, currencies and the payout calculation. Odds are stored exactly, as an integer and its number of decimals. The payout is stake × odds, rounded once, with a named rule:

| Rule | Decimals | Direction | Example | Payout |
|---|---|---|---|---|
| `MX-MXN-1` | 2 | Down | 33.33 × 1.85 = 61.6605 | 61.66 |
| `CL-CLP-1` | 0 | Down | 3,333 × 1.85 = 6,166.05 | 6,166 |

Chile is an example of a second country. A rule never changes: a new regulation adds a new one.

**Accept when:**

- [ ] Both examples give the exact payout.
- [ ] Adding or comparing two currencies is an error.
- [ ] A result too large for 64 bits is an error, not a wrong number.
- [ ] For random stakes and odds, the payout is never above the exact result, and is less than one unit below it.

## 3. Wallet and ledger

**Read:** `docs/data-and-events.md` (Tables, Ledger entries, Access patterns), decision 001

**Build:** The riskiest part, so build it before anything that uses it.

- `wallet` receives a movement, checks the balance, and returns the writes for the wallet and the ledger. It does not save them.
- `platform` saves the writes of several modules as one transaction. It tells apart three failures: a condition was not met (and which one), a conflict with another transaction, and a lack of capacity.
- After a conflict, the caller reads again and retries. Start with 3 retries and a short random wait.

**Accept when:**

- [ ] 100 stakes of 10 taken at the same instant from a balance of 500: at most 50 are saved, and the balance is never negative. Repeating the ones that failed with a conflict ends with exactly 50 saved.
- [ ] Entries of one wallet have consecutive versions, with no gap and no repeat.
- [ ] Stopping the process before, during and after the transaction never leaves a wallet change without its entry, or an entry without its change.
- [ ] Writing an entry with an existing key fails and leaves the first one unchanged.

## 4. Prices in memory

**Read:** Decision 005

**Build:** The `api` role keeps current prices from the odds feed in memory. A market is suspended when the provider says so, or when the feed is silent for 2 seconds.

**Accept when:**

- [ ] A new instance does not accept bets until it has all prices.
- [ ] 2 seconds after the feed stops, every bet is rejected as suspended. Betting returns when the feed does.
- [ ] An update older than the saved price is ignored.
- [ ] 4,000 updates/s do not slow down price checks.

## 5. Place a bet

**Read:** `docs/architecture.md` (Placement), `docs/operations.md` (Placement latency)

**Build:** Follow the sequence diagram. The price must be equal to or better than the one the user saw. The market check is the last read before saving.

Rejections are saved under the same bet ID and expire after 24 hours.

**Accept when:**

- [ ] Each row of the Placement table in `docs/architecture.md` has a test.
- [ ] Two requests with the same bet ID at the same instant return the same answer, 1,000 times out of 1,000.
- [ ] A retry after the price moved returns the first answer.
- [ ] A bet on a market that has a result is rejected.
- [ ] If all retries fail, the answer is an error and nothing is saved.

## 6. Receive results

**Read:** `docs/architecture.md` (Settlement), decision 003

**Build:** Save the result and the 64 copies of `market` in one transaction, only if the version is newer. Then send 256 messages, one per part, and only then acknowledge the provider. `first_result_at` is set once and never changes.

**Accept when:**

- [ ] The same result twice sends the messages again and changes nothing else.
- [ ] Version 1 after version 2 is ignored and logged.
- [ ] The same version with another outcome is ignored, logged and alerted.
- [ ] If the process stops after saving and before sending, the provider's next attempt sends the messages.

## 7. Settle bets

**Read:** `docs/architecture.md` (Settlement and the failure case), decisions 003 and 004

**Build:** A worker takes a message, reads its part of the index, and settles every bet below the market's current version.

| Setting | Starting value |
|---|---|
| Speed per part | 80 bets/s |
| A message returns if its worker stops | 15 s, renewed while working |
| Checks after finishing a part | 10 s and 1 min |
| Attempts before a message goes to the separate queue | 5 |

- **Cancelled:** if the bet's `accepted_at` is later than `first_result_at`, refund it and mark it as cancelled.
- **Lost:** the wallet does not change, and the entry key is `C#`, the bet ID and the version.
- **Won or voided:** the wallet changes, and the entry key is `W#` and the new wallet version.
- The later checks do not create more checks.

**Accept when:**

- [ ] Stopping workers at random while 10,000 bets settle pays every winner exactly once.
- [ ] The same message processed by two workers at once changes each bet once.
- [ ] A bet saved after the first pass is settled by a later check.
- [ ] 20 winning bets of one user all settle, and the balance is exact.
- [ ] When DynamoDB refuses writes, workers pause and then continue by themselves.
- [ ] The count of bets found by each later check is published as a metric.

## 8. Correct results

**Read:** `docs/data-and-events.md` (Ledger entries), decision 003

**Build:** The same process as task 7, for bets already settled with an older version. The change in the available balance is the new credited amount minus the old one, and the house takes the opposite. It is one entry.

If the outcome is the same, only `settled_version` changes. Cancelled bets never change.

**Accept when:**

- [ ] Every change between won, lost and voided gives the right balance, including back to the first outcome.
- [ ] If the winner already withdrew the money, the balance becomes negative and new bets are rejected.
- [ ] Version 3 arriving while version 2 is being applied ends with every bet at version 3.
- [ ] Applying a correction twice changes nothing.

## 9. Deposits

**Read:** `docs/architecture.md` (Deposit)

**Build:** Save the deposit and credit the wallet in one transaction, keyed by the provider's payment ID, and then acknowledge. Deposit records never expire, so a late repeat is still detected.

**Accept when:**

- [ ] The same confirmation 100 times at once credits once.
- [ ] The same payment ID with another amount or user moves no money and alerts on-call.
- [ ] A confirmation is not acknowledged if it was not saved.

## 10. Withdrawals

**Read:** `docs/assumptions.md` (3), `docs/data-and-events.md` (Ledger entries)

**Build:** 1. The API reserves the money and saves the withdrawal as `requested`.
2. The payout worker saves it as `sending`, only if the balance is not negative, checked in the same transaction.
3. It calls the provider with the withdrawal ID, and repeats with the same ID until there is an answer.
4. `paid` moves the reserved money out. `failed` returns it to the available balance.

**Accept when:**

- [ ] A bet and a withdrawal at the same instant cannot use the same money.
- [ ] Stopping the worker after `sending` leads to a retry with the same ID.
- [ ] While the balance is negative, the withdrawal stays in `requested`.
- [ ] Two confirmations change the wallet once.
- [ ] A result that contradicts the saved one alerts on-call and moves no money.

## 11. Adjustments

**Read:** `docs/data-and-events.md` (Adjustments)

**Build:** One engineer requests an adjustment and a different one approves it. The approval changes the wallet and adds the ledger entry in one transaction.

**Accept when:**

- [ ] The requester cannot approve their own adjustment.
- [ ] Approving twice changes the wallet once.
- [ ] Amount, reason, corrected entry and both names are saved, and cannot change after approval.

## 12. Events

**Read:** `docs/data-and-events.md` (Events), decision 007

**Build:** The publisher reads the streams of `bet`, `deposit`, `withdrawal` and `adjustment`, and sends events to Kafka. It saves its position only after Kafka confirms. It skips rejected bets and expired items.

Each event has a JSON schema in the repository.

**Accept when:**

- [ ] Each event in the catalog has a schema, an example and a test.
- [ ] Stopping the publisher at any point loses no event, and repeated events keep the same `event_id`.
- [ ] Events of one bet are first delivered in order.
- [ ] A lost bet has no `available_after` or `wallet_version`.
- [ ] The build fails if a schema removes, renames or changes a field without a new version.

## 13. Scheduled jobs and alerts

**Read:** `docs/architecture.md` (Scheduled jobs), `docs/operations.md`

**Build:** | Job | When | Does |
|---|---|---|
| Copy to S3 | Nightly | Ledger, bet changes, results and adjustments, with write-once storage for 5 years |
| Snapshots | Nightly | Every wallet with its version |
| Check the money | After the copy | Rebuilds `available` and `reserved` from the last snapshot and the entries since |
| Compare payments | Daily | Our deposits and payouts with the provider's report |
| Late settlements | Every minute | Queues the missing parts again 5 minutes after the result, and alerts |
| Big matches | From the calendar | Starts full capacity before, and reduces it after |

Also the metrics and alerts for each service level.

**Accept when:**

- [ ] The check finds each of these, planted in a test: a changed amount, a deleted entry, a replaced entry, a deposit the provider does not know, a settled bet with no entry, and an unsettled bet on a closed market.
- [ ] With correct data, the check finds nothing.
- [ ] No job writes to `wallet` or `ledger`.
- [ ] A job that fails or does not run alerts on-call.
- [ ] Each service level in `docs/operations.md` has a metric, and each paging rule has been triggered once on purpose.
