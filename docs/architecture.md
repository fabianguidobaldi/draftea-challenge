# Architecture

> Figures marked *(est.)* are ours.



## Context

```mermaid
flowchart LR
  player["Player app"]
  odds["Odds provider"]
  results["Results provider"]
  payments["Payment integration"]
  system["Wallet and bet settlement"]
  teams["Notifications, bonuses, risk, analytics, regulatory reporting"]

  player -->|"bets, withdrawals, balance reads"| system
  odds -->|"prices and suspensions"| system
  results -->|"results and corrections"| system
  payments <-->|"deposit confirmations, payouts"| system
  system -->|"events"| teams
```

## Containers

```mermaid
flowchart TB
  player["Player app"]
  odds["Odds provider"]
  results["Results provider"]
  payments["Payment integration"]
  teams["Other teams"]

  subgraph system["Wallet and bet settlement"]
    api["API + in-memory cache"]
    receiver["Results receiver"]
    queue[["Settlement queue (SQS)"]]
    worker["Settlement workers"]
    payout["Payout worker"]
    db[("DynamoDB<br/>wallet, ledger, bet, deposit,<br/>withdrawal, adjustment,<br/>market, result")]
    publisher["Event publisher"]
    kafka[["Kafka"]]
    jobs["Scheduled jobs"]
    archive[("S3, write-once<br/>5 years")]
  end

  player --> api
  odds --> api
  payments -->|"deposit and payout confirmations"| api
  results --> receiver
  api --> db
  receiver -->|"saves result first"| db
  receiver -->|"then sends 256 messages"| queue
  queue --> worker
  worker --> db
  payout --> db
  payout -->|"payouts"| payments
  db -->|"stream of changes"| publisher
  publisher --> kafka
  kafka --> teams
  jobs --> db
  jobs --> archive
```

| Container | Runs as | Responsibility | If it stops |
|---|---|---|---|
| **API** | `api` | Placement, deposits, withdrawals, balance reads | Other instances take over |
| **Results receiver** | `background` | Saves each result, queues the settlement work, then acknowledges it | The provider sends the result again |
| **Settlement workers** | `settlement` | Settle the bets of one part at a time | Another worker continues with the bets left |
| **Payout worker** | `background` | Sends withdrawals to the payment provider | Another copy continues; unfinished withdrawals are retried with the same ID |
| **Event publisher** | `background` | Reads the stream of changes and sends events to Kafka ([decision 007](decisions/007-kafka.md)) | Events wait in the stream for up to 24 hours |
| **Scheduled jobs** | Scheduled task | Copy and check the ledger and bets, and find late settlements. See [the list](#scheduled-jobs) | Checks are delayed; betting and settlement continue |

`api`, `settlement` and `background` are three roles of one application ([decision 006](decisions/006-one-go-application.md)). Each role runs at least two copies and scales separately. `api` and `settlement` reach full size before big matches, using the match calendar, because a burst is over before new instances can start.

Kafka only carries outgoing events. If it fails, betting and settlement continue.

## Placement

```mermaid
%%{init: {'sequence': {'mirrorActors': false}}}%%
sequenceDiagram
  participant P as Player app
  participant A as API
  participant D as DynamoDB
  P->>A: Place bet (bet ID, selection, odds, stake)
  A->>D: Look up the bet ID
  alt Bet ID exists
    A-->>P: Saved answer, or error if the details differ
  else New bet ID
    A->>A: Check price in memory, calculate payout, check limits
    A->>D: Read wallet, then check market is open
    alt Any check fails
      A->>D: Save rejection, only if the bet ID does not exist
      A-->>P: Rejected, with the reason and current price if any
    else All checks pass
      A->>D: Transaction: update wallet, save bet and ledger entry
      alt Saved
        A-->>P: Bet accepted, payout if it wins, new balance
      else Wallet changed meanwhile
        Note over A,D: Start again, a few times at most
      end
    end
  end
```

The app generates the bet ID and repeats it on every retry. **Each bet ID gets one final answer**, accepted or rejected, because both are saved only if the ID does not exist yet.

| Case | What happens |
|---|---|
| **Two bets at once** | Both read the same wallet version and only one is saved. The other reads the new balance, and is rejected if the money is not there |
| **Retry after the first request finished** | Returns the original answer, even if the price has moved since |
| **Retry while the first is still running** | Whichever saves first decides the answer, and the other returns it. The user never sees "rejected" for a bet that was accepted |
| **Same bet ID with different details** | Rejected with an error |
| **All attempts fail, or the database does not answer** | Error. It is safe to retry with the same bet ID |

Without saving rejections, a retry could be rejected because the price moved while the first request was about to be accepted. The user might then bet again.

## Settlement

```mermaid
%%{init: {'sequence': {'mirrorActors': false}}}%%
sequenceDiagram
  participant R as Results provider
  participant V as Results receiver
  participant D as DynamoDB
  participant Q as Queue
  participant W as Settlement workers
  R->>V: Result (market, version, outcome)
  V->>D: If version is newer, save the result and close the market
  V->>Q: 256 messages, one per part of the market
  V-->>R: Acknowledge
  W->>Q: Take a message
  W->>D: Find this part's bets below the current version
  loop Each bet, many in parallel
    W->>D: Transaction: update bet and wallet, save ledger entry
  end
  W->>Q: Check this part again after 10 s and 1 min
  W->>Q: Delete the message
```

One rule covers every case: **settle any bet whose `settled_version` is lower than the market's result version, unless it is cancelled.**

| Case | What happens |
|---|---|
| Same result twice | The version is not newer, so nothing changes. The messages are sent again, and workers find nothing to settle |
| Results out of order | The older version is ignored |
| Same version, different outcome | Ignored. It is an error in the provider's message, and we cannot know which outcome is right |
| Correction after payment | The version is newer, so each bet's old movement is reversed and the new outcome applied, in one entry. The balance may go negative, which blocks bets and holds unsent withdrawals |
| Correction more than 90 days after the bet was settled | Ignored, because the bet has expired. We expect corrections within a week |
| Bet's accepted time is later than the market's first result | Cancelled and refunded. This is final |
| Bet is saved just after the workers finish its part | Found by the later checks and handled by the same rules |
| A user wins several bets at once | Their wallet changes one bet at a time, and the others retry |

**Time.** 95% of a market settles in ~23 s, or ~42 s with four markets during a goal burst. The target is 60 s. See [the math](operations.md#settlement-time).

**Placement has priority.** If DynamoDB runs out of capacity, it refuses writes from anyone, so our code decides who waits. Workers pause when they get that error, while the API retries immediately. A bet must be answered in 400 ms, but settlement has minutes.

**Bets saved just after the market closes.** The market check and the transaction are separate steps, a few milliseconds apart. We estimate up to ~900 bets per week fall in that gap *(est., 20 ms)*, out of 236M. The later checks settle them, usually within 10 seconds, and no money is at risk. Checking the market inside the transaction would avoid it, but every bet would pay more and compete for the same market items.

**Voided or cancelled.** A correction can change a voided bet, but never a cancelled one, because it should not have been accepted.

**Withdrawals during a correction.** A withdrawal not yet sent is held while the balance is negative; once sent, we assume it cannot be stopped.

## Deposit

The payment provider may send the same confirmation more than once. We save the deposit and credit the wallet in one transaction, and only then acknowledge it.

| Case | What happens |
|---|---|
| New payment ID | Deposit saved and wallet credited |
| Same payment ID, same details | Acknowledged, and nothing changes |
| Same payment ID, different amount or user | Alert on-call; no money moves |

## Scheduled jobs

- **Every night,** we copy the day's records to S3, then rebuild each balance from the ledger, which is the source of truth: the last snapshot plus the entries since. Any difference with `wallet` alerts on-call.
- **During the day,** other jobs requeue late settlements, compare our payments with the provider's report, and start full capacity before big matches. Jobs never move money.

## Failure case: a worker dies halfway

```mermaid
%%{init: {'sequence': {'mirrorActors': false}}}%%
sequenceDiagram
  participant Q as Queue
  participant W1 as Worker 1
  participant D as DynamoDB
  participant W2 as Worker 2
  W1->>Q: Take the message for part 7
  W1->>D: Settle 1,200 of its ~1,950 bets
  Note over W1: Crashes
  Q->>W2: Part 7 again, within 15 s
  W2->>D: Find part 7's bets below the current version
  W2->>D: Settle the ~750 left
  Note over W2,D: A settled bet is never paid again: its version no longer matches
```

Progress is stored on each bet, in the same transaction that pays it. The queue only distributes work, so a lost, late or repeated message cannot change the money. A running worker keeps renewing its messages, so only the ones of a dead worker return. One server handles many parts, so a crash delays all of them by up to 15 seconds. That still fits in the 60-second target (see [settlement time](operations.md#settlement-time)).

## Code organization

One application written in Go ([decision 006](decisions/006-one-go-application.md)), split into modules.

| Module | Owns | Rule |
|---|---|---|
| `money` | Nothing | The only module that rounds amounts, with one rule per country and currency |
| `wallet` | `wallet`, `ledger`, `adjustment` | The only module that moves money |
| `betting` | `bet` | Places, settles and corrects a bet |
| `payments` | `deposit`, `withdrawal` | Credits, reserves, pays or releases money |
| `settlement` | `market`, `result` | Finds the bets to settle and calls `betting` for each one |
| `platform` | Nothing | Contains no business rules |
| `adapters` | Nothing | Translates external formats, so a provider can be replaced |

**How modules share one transaction.** To place a bet:

1. `betting` asks `wallet` to take the stake.
2. `wallet` checks the balance and returns the wallet and ledger writes, which must sum to zero. It does not save them.
3. `betting` adds the bet, and `platform` saves everything as one transaction.
4. If the wallet changed meanwhile, `betting` starts again with the new balance.

A check in the build fails if another module writes to `wallet` or `ledger`, or if modules import each other in the wrong direction.

**Patterns we use**

- **Modular monolith and double-entry ledger:** each money movement is one transaction, and shows where the money came from and went.
- **Optimistic locking:** two changes to one wallet cannot both be saved.
- **Idempotency keys:** retries and repeated messages change nothing.
- **Change data capture:** events come only from saved changes.
- **Adapters:** only for external providers.

**Patterns we left out**

- **Microservices with sagas:** placing a bet would become several steps, each with its own failure to fix.
- **Event sourcing:** the ledger already gives us history and rebuilds.
- **Distributed locks:** the wallet version already protects the money.
- **One repository per table:** our transactions span several tables.
