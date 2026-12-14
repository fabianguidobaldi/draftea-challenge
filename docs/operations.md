# Operations

> Figures marked *(est.)* are ours. Capacity comes from AWS limits and our own math.

## Capacity

The worst peak is a goal burst (12,000 bets/s) while 4 markets of 500,000 bets settle at once.

**Each bet costs ~12.8 write units.** Placing it takes 7: two each for the wallet, bet and ledger, because transactional writes cost double, plus one for the index. Settling it takes 5 if lost and 7 if won or voided, or 5.8 on average with 40% winners *(est.)*.

| | Write units/s | Prepared | Read units/s |
|---|---|---|---|
| `wallet` | 49,000 | 65,000 | 145,000 |
| `bet` | 87,000 | 115,000 | 12,000 |
| `ledger` | 87,000 | 115,000 | |
| `bet_by_market` | 44,000 | 150,000 | Small |
| `market` | Small | | 12,000 |
| **Total** | **~268,000** | **~445,000** | **~169,000** |

Tables have a ~30% margin. The index needs more than three times its traffic, because its keys do not spread evenly. The default limit is 40,000 units/s per table, so we need a quota increase and must pre-warm the tables before launch.

At that peak, 20 API instances of 8 vCPU *(est.)* serve 252,000 requests/s, and 3 Kafka brokers *(est.)* carry ~44,000 events/s (~22 MB/s).

**A goal burst is too fast for autoscaling.** Load triples in seconds, and new instances take minutes. A market must also be settled in 60 seconds, so waiting for the queue to grow is too late. We start the full `api` and `settlement` capacity before big matches, using the match calendar, and scale down once their markets are settled.

### Settlement time

**One market takes ~23 s** to settle 95% of its 500,000 bets. Workers settle up to 80 bets/s on each of its 256 parts, or ~20,000 bets/s, so that it does not overload the index.

**Four markets during a goal burst take ~42 s**, at the ~45,500 bets/s that placement leaves free. A crashed server adds up to 15 s, so the worst case is ~57 s, just inside the 60-second target.

### Placement latency

One attempt takes **~65 ms** in a slow case *(est.)*: 5 ms of checks in memory, three reads of 10 ms and a 30 ms transaction. If the wallet changed meanwhile, each retry adds ~70 ms. Four retries still fit in the 400 ms target, at ~345 ms.

## What breaks first at 10 times the load

| Order | What breaks | At | What we would do |
|---|---|---|---|
| 1 | **Prepared DynamoDB capacity** | 1.3 times the worst peak | Raise the quota and pre-warm again. At 10 times, ~870,000 write units/s on each of `bet` and `ledger` |
| 2 | **Kafka** | A few times *(est.)*; it would need ~440,000 events/s | Add brokers and partitions. Betting does not depend on it |
| 3 | **Market index keys**, if all bets go to one market | ~10 times, when two keys fill one partition | 1,024 keys instead of 256, for new markets only |

Going past the first limit does not lose money. DynamoDB refuses some writes, workers slow down first, and then some bets fail with an error that is safe to retry.

## Service levels

| What | Target | How we measure it |
|---|---|---|
| **Placement availability** | 99.95% during live events | Valid requests that get a valid answer. A rejection for price or balance counts as valid; an error, a timeout or a silent odds feed does not |
| **Placement latency** | p99 under 400 ms | At the API, from request to answer |
| **Settlement** | 95% of a market in 60 s, all in 5 min | Per market, from the moment we receive the result until each bet is settled |
| **Displayed balance** | 99% less than 1 s old | A test wallet changes every few seconds, and we time when the new balance appears |
| **Money** | Zero differences | The [daily checks](data-and-events.md#protecting-the-ledger). Any difference is an incident |

**Our margin is small.** With 250 live hours a month *(est.)*, 99.95% allows 7.5 minutes of downtime. [AWS commits to 99.99%](https://aws.amazon.com/dynamodb/sla/) for DynamoDB, which allows 4.3 minutes a month. If they all fell during matches, that leaves us about 3 minutes.

**Alerts.** On-call is paged when users or money are affected: placement failing or slow, a market not settled after 5 minutes, any money difference, or the event publisher falling behind.

## Failure modes

What happens when one of our own components stops is in [architecture.md](architecture.md#containers).

| Failure | What users see | What we do |
|---|---|---|
| **DynamoDB refuses writes** | Slower bets, then some errors | Workers slow down automatically. On-call raises the capacity |
| **DynamoDB fails in the region** | No bets, balances or withdrawals | Wait for AWS. Nothing accepted is lost, and settlement continues afterwards |
| **Odds feed is silent for 2 s** | Bets are rejected as suspended | Automatic. On-call contacts the provider |
| **Results arrive late or never** | Bets stay open | Alert when a market is overdue |
| **Wrong result sent** | Winners paid by mistake | The correction reverses it automatically. On-call can pause settlement and payouts |
| **One bet always fails to settle** | That bet stays open | Its message moves to a separate queue and on-call is alerted. Other bets continue |
| **A bug moves money wrongly** | Wrong balances | Stop the affected operation, fix the code, and correct each balance with an [adjustment](data-and-events.md#adjustments). We never edit the ledger |

## Rollout

We assume there are no existing wallets or open bets to migrate *(est.)*.

| Step | What we do | Move on when |
|---|---|---|
| **0. Before building** | Ask AWS for the quota. Confirm that results carry a version and that the payment provider recognises a repeated withdrawal ID | All three are confirmed, because the design depends on them |
| **1. Employees** | Real money, with low limits | 1 week with zero money differences |
| **2. 1%, then 10% of users** | Low stake limits | 1 week each, with every target met |
| **3. 50%, then everyone** | Normal limits. The first full-traffic weekend is not a final | 2 weekends with every target met |

- **Going back:** a switch stops new bets for a group of users. Bets already accepted still settle, and balances stay where they are.

## Monthly cost

At ~1B bets per month, in US East prices:

| | Per month | Calculation |
|---|---|---|
| **DynamoDB writes** | $8,500 | 12.8 units per bet at $0.625 per million, plus 5% for retries and rejections *(est.)* |
| **DynamoDB storage, backups** | $2,100 | 4.5 TB (90 days) at $0.45 per GB |
| **DynamoDB reads, streams** | $1,950 | Per bet: 20 balance reads of half a unit, and 3.4 units to place and settle. Streams $250 *(est.)* |
| **Deployments** *(est.)* | $1,400 | Fargate: 40 vCPU always, 200 vCPU for 8 hours a week |
| **Traffic, logs, tests** *(est.)* | $3,300 | 20B balance reads of 0.5 KB ($1,300), 1 TB of logs ($500), test environments ($1,500) |
| **Kafka** *(est.)* | $1,000 | 3 `m7g.xlarge` brokers at $0.408 an hour, 700 GB at $0.10 |
| **Scheduled jobs** *(est.)* | $250 | 2 TB exported to S3 at $0.10 per GB, 16 vCPU for 2 hours a night |
| **S3, 5-year archive** *(est.)* | $150 to $450 | Year 1 to year 5, adding 1.5 TB a month. 90 days at $0.023 per GB, then $0.004 |
| **Total** | **~$19,000** | |

Unit prices come from AWS, except internet traffic. Traffic between zones, support, taxes and staff are not included.

- **The bill follows the number of bets.** DynamoDB is about two thirds of it. Each extra hour per week at 4,000 bets/s adds ~$700 in DynamoDB.
- **The worst peak costs almost nothing extra**, because we pay per request. With provisioned capacity, keeping 445,000 write units/s ready all month would cost ~$211,000.
