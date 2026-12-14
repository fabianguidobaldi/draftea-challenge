# Data and events

> Figures marked *(est.)* are ours.

## Stores

| Store | Holds | Why |
|---|---|---|
| **DynamoDB** | Wallets, ledger, bets, deposits, withdrawals, adjustments, results | Transactions across tables, no servers to run. See [decision 002](decisions/002-dynamodb.md) |
| **Kafka** | Events for other teams, 7 days | Many teams read at their own pace and can replay. See [decision 007](decisions/007-kafka.md) |
| **S3 with Object Lock** (write-once storage) | Ledger, bets, results, adjustments and wallet snapshots, 5 years | Nobody can change or delete it, including administrators |
| **API memory** | Current prices | See [decision 005](decisions/005-prices-in-memory.md) |

## Tables

| Table | Partition key | Sort key | Main fields |
|---|---|---|---|
| `wallet` | `user_id` | | `available`, `reserved`, `currency`, `version` |
| `ledger` | `user_id` | `entry_key` | `type`, `reference`, `lines`, `available_after`, `occurred_at` |
| `bet` | `user_id` | `bet_id` | `selections`, `stake`, `odds`, `payout`, `rounding_rule`, `accepted_at`, `status`, `credited`, `settled_version`, `market_key` |
| `deposit` | `provider_payment_id` | | `user_id`, `amount` |
| `withdrawal` | `user_id` | `withdrawal_id` | `amount`, `status`, `pending_key` |
| `adjustment` | `user_id` | `adjustment_id` | `amount`, `reason`, `corrects`, `status`, `requested_by`, `approved_by` |
| `market` | `market_id#copy` | | `version`, `outcome`, `first_result_at` |
| `result` | `market_id` | `version` | `outcome`, `received_at` |

| Index | Partition key | Sort key | Used to |
|---|---|---|---|
| `bet_by_market` | `market_key` = `market_id#0` to `#255` | `bet_id` | Find the bets to settle |
| `withdrawal_pending` | `pending_key`, removed when paid or failed | `requested_at` | Find withdrawals to send or retry |

- **The request key is the ID.** We write `bet_id` and `withdrawal_id` only if they do not exist, so a retry never creates a second one. Rejected bets are saved too, so each bet ID has one final answer.
- **Deposits are keyed by the provider's payment ID**, so a repeated payment is always detected.
- **256 index keys per market**, because one partition takes only [1,000 write units/s](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html) and several keys can share it. In our simulation, 64 keys went over the limit.
- **64 copies of each market result**, because every bet reads one and a partition takes 3,000 reads/s. No item means the market is open.
- **`result` keeps every result we applied**, saved in the same transaction as `market`. Each settlement entry names its result version, so we can show which result caused each payment.

### Ledger entries

One item per movement, holding both sides. Its lines always sum to zero.

| Movement (example) | Lines |
|---|---|
| Deposit of 100 | payment provider −100, available +100 |
| Bet of 100 | available −100, open stakes +100 |
| Bet won at 2.5 | open stakes −100, house −150, available +250 |
| Bet lost | open stakes −100, house +100 |
| Bet voided or cancelled | open stakes −100, available +100 |
| That won bet corrected to lost | available −250, house +250 |
| Withdrawal of 100 requested | available −100, reserved +100 |
| Withdrawal paid | reserved −100, payment provider +100 |
| Withdrawal failed | reserved −100, available +100 |
| [Adjustment](#adjustments), such as writing off a debt of 100 | house −100, available +100 |

`entry_key` takes one of two forms:

- **`W#` and the wallet version**, when the wallet changes. This gives the order, and two entries can never share a version.
- **`C#`, the bet ID and the result version**, when a bet is lost. The stake left the balance at placement, so the wallet does not change.

## Access patterns

Each write is one transaction: everything is saved, or nothing is.

| Operation | Reads | Writes | Only if |
|---|---|---|---|
| **Place a bet** | Bet, wallet, market | Wallet, bet, ledger | The bet does not exist, and the wallet version has not changed |
| **Settle or correct a bet** | Index, wallet | Bet, ledger, and the wallet if its balance changes | `settled_version` and the wallet version have not changed |
| **Credit a deposit** | Wallet | Wallet, deposit, ledger | The payment ID does not exist, and the wallet version has not changed |
| **Request, pay or release a withdrawal** | Withdrawal, wallet | Wallet, withdrawal, ledger | The status and the wallet version have not changed |
| **Apply an adjustment** | Adjustment, wallet | Wallet, adjustment, ledger | It is still requested, the approver is not the requester, and the wallet version has not changed |
| **Save a result** | | 64 market copies, result | The version is newer |
| **Show a balance** | Wallet | | |

## Consistency

| Data | Guarantee |
|---|---|
| **Money movements** | All or nothing, always decided on the latest wallet |
| **Market check** | Latest value, read just before the transaction. Later checks settle any bet saved as the market closes |
| **Displayed balance and market index** | Can be slightly old, usually by well under 1 s. The index only finds bets; the bet itself decides whether it is settled |
| **Events** | Sent after the change is saved, usually within seconds |

## Adjustments

An adjustment is the only manual way to change a balance. We use it to correct a mistake or to write off a debt after a correction.

1. An engineer requests it, with the amount, the reason and the entry it corrects.
2. A different person approves it. Only then do we change the wallet and add the ledger entry, in one transaction.

Both names are saved and copied to S3. The entry sums to zero like any other, usually against the house.

## Protecting the ledger

The application's role cannot update or delete ledger entries, and one module makes every write conditional on the entry not existing. DynamoDB does not enforce that condition itself, which is **weaker than PostgreSQL**.

So every night we copy the ledger to write-once storage, which not even our administrators can change for 5 years. We then look for missing or changed entries, lines that do not sum to zero, and deposits or payouts the provider does not know about.

**Remaining risk:** an administrator could change an entry before that night's copy. Their access is temporary and logged in a separate account.

## Events

DynamoDB records every saved change in a stream. A publisher reads the streams of `bet`, `deposit`, `withdrawal` and `adjustment`, turns each change into an event and sends it to Kafka. An event is therefore sent only if the change was saved, and we need no separate table for outgoing events.

**The stream keeps changes for 24 hours.** If the publisher is down for longer, we rebuild the missing events from the ledger and the tables. On-call is alerted well before that.

### Catalog

There are four topics: `bets`, `deposits`, `withdrawals` and `adjustments`. Each event goes to the topic its name starts with, partitioned by user ID. Teams read only what they need, and a burst of bets does not delay a withdrawal notification.

| Event | Sent when | Fields, besides the common ones |
|---|---|---|
| `bet.placed` | A bet is accepted | `bet_id`, `selections` (list of market, selection and odds), `stake`, `payout` if it wins |
| `bet.settled` | The first result is applied | `bet_id`, `outcome` (won, lost, voided), `credited`, `result_version` |
| `bet.corrected` | A later result changes the outcome | `bet_id`, `old_outcome`, `new_outcome`, `old_credited`, `new_credited`, `result_version` |
| `bet.cancelled` | The bet was accepted after we received the result | `bet_id`, `refunded`, `reason` |
| `deposit.credited` | A deposit is credited | `provider_payment_id`, `amount` |
| `withdrawal.requested` | The money is reserved | `withdrawal_id`, `amount` |
| `withdrawal.paid` | The provider confirms the payment | `withdrawal_id`, `amount` |
| `withdrawal.failed` | The provider rejects it and the money is returned | `withdrawal_id`, `amount`, `reason` |
| `adjustment.applied` | An approved adjustment changes the balance | `adjustment_id`, `amount` (can be negative), `reason` |

- **Corrections have their own event.** With a second `bet.settled`, a team could count the same bet as two wins.
- **A new result version with the same outcome sends nothing**, because nothing changed for the user.
- **Rejected bets have no event**, because no money moves. The publisher skips them, and teams can read them from logs, without these guarantees.

### Common fields

| Field | Meaning |
|---|---|
| `event_id` | Unique, built from the ID of the bet, payment, withdrawal or adjustment, and what happened. Repeats of an event carry the same ID |
| `type`, `schema_version` | Which schema to read it with |
| `occurred_at` | When the change happened, in UTC |
| `user_id` | Opaque ID, with no personal data |
| `currency` | Amounts are integers in the currency's smallest unit (10000 = 100.00 MXN, or 10,000 CLP) |
| `available_after` | Available balance after the change |
| `wallet_version` | Increases with every change to the user's wallet. The highest one has the latest balance |

`available_after` and `wallet_version` are left out when a bet is settled as lost: the stake left the balance at placement, so the wallet does not change.

A full example is in [specs/examples.md](../specs/examples.md).

### Guarantees

| Topic | What teams can rely on |
|---|---|
| **Delivery** | At least once. Teams must ignore an `event_id` they have already processed |
| **Order** | Events of the same bet or withdrawal are first delivered in order. No order is promised between different bets, or between topics, but `wallet_version` orders balance changes |
| **Replay** | 7 days in Kafka. Older history comes from the archive |
| **Schema changes** | Within a version, we only add optional fields, and teams must ignore fields they do not know. A breaking change gets a new version, published alongside the old one for 90 days |

The order holds because the stream keeps all changes to one item in sequence, and each bet or withdrawal is one item. This is why events come from those tables and not from `ledger`, where each change is a new item. For the publisher to fill in the events, each item also stores the `available_after` and `wallet_version` of its last change.

Events are plain JSON. Schemas live in the repository, and the build fails if a change breaks them.
