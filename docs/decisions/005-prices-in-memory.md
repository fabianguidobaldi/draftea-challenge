# 005. Keep prices in the API's memory

**Status:** accepted

## Context

Every bet is checked against the current price. The odds provider is external and prices change many times per second, while placement needs 99.95% availability and p99 under 400 ms. Figures marked *(est.)* are ours.

We expect ~5,000 prices *(est.)*, or ~1 MB, with 4,000 updates/s *(est.)*. A burst needs 12,000 price checks/s.

## Options

| | Call the provider | Redis | In memory |
|---|---|---|---|
| **Load** | 12,000 calls/s to the provider | 16,000 operations/s; one node typically handles ~100,000 | 4,000 updates/s to each of ~20 API instances *(est.)* |
| **Added latency** | Theirs, on every bet | ~1 ms | None |
| **If it fails** | No bets until the provider recovers | No bets until Redis recovers | One API instance is lost; the others continue |
| **Consistency** | Always current | All instances see the same price | Instances may briefly disagree |
| **Provider connections** | None kept open | One or two | One per API instance |

## Choice

**In memory.** Redis and memory both handle the load, so capacity does not decide it. With ~1 MB of data, Redis would add a dependency that can stop all betting, without solving a capacity problem.

If the feed is silent for 2 seconds, we treat its markets as suspended and reject bets.

## What we give up

- Two instances may briefly hold different prices, so one may accept a price the other would reject.
- A new instance must load all prices before it takes bets.
- Each API instance needs its own connection to the odds provider.

## What would change our mind

- **The provider limits connections.** We would add a small odds receiver (two copies) that forwards prices to the API instances. Prices would still be checked in memory.
- **The data grows by orders of magnitude**, so that loading it makes new instances slow to start.
