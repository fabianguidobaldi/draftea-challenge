# Draftea: wallet and bet settlement

The design of a system that holds user money, accepts bets and settles them. It is sized for 12,000 bets/s after a goal, while 4 markets of 500,000 bets settle at once.

## Approach

**Every money movement is one DynamoDB transaction.** It changes the wallet, the ledger, and the bet, deposit or withdrawal. Everything is saved, or nothing is.

- **No double spending:** each wallet has a version, and a change is saved only if that version is still the same.
- **No double payment:** each bet stores the result version it was settled with, so repeated work finds nothing left to pay.
- **Proof:** the ledger is the source of truth. Every night we copy it to write-once storage and check every balance.

It runs as one Go application with three roles, and costs **~$19,000 a month** *(est.)* at ~1B bets.

## The 5 decisions that matter most

| Decision | Why | What we give up |
|---|---|---|
| [A ledger and a running total](docs/decisions/001-ledger-and-running-total.md) | Balances are fast to read, and can be explained and rebuilt | ~$1,800 a month in extra writes |
| [DynamoDB, not sharded PostgreSQL](docs/decisions/002-dynamodb.md) | Six engineers do not have to run 24 database servers | SQL, constraints and portability |
| [Settle by result version](docs/decisions/003-settle-by-version.md) | One rule covers crashes, duplicates, wrong order and corrections | Cheaper batches: each bet is its own transaction |
| [Placement before settlement](docs/decisions/004-placement-first.md) | A bet has 400 ms, and settlement has a minute | Winners wait longer during a burst |
| [Prices in memory](docs/decisions/005-prices-in-memory.md) | No extra dependency can stop all betting | Instances may briefly disagree on a price |

## The 3 biggest risks

1. **Capacity is calculated, not proven.** We need AWS to raise our quota, and real traffic will be the first proof. That is why we add users in steps.
2. **We depend on two provider guarantees.** Results must carry a version, and a repeated withdrawal ID must be paid only once.
3. **A wrong mass correction applies without review.** Money already withdrawn may not come back.

## What we would do next

1. Confirm the quota with AWS, and both guarantees with the providers.
2. Build the riskiest part first: the [wallet update under concurrency](specs/tasks.md#3-wallet-and-ledger).
3. Ask Draftea for real monthly volumes, because cost follows the number of bets.

**More detail:** [Assumptions](docs/assumptions.md) · [Architecture](docs/architecture.md) · [Data and events](docs/data-and-events.md) · [Operations](docs/operations.md) · [What we left out](docs/decisions/008-what-we-left-out.md) · [Specs](specs/README.md) · [AI notes](ai/notes.md)
