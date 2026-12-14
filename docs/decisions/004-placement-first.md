# 004. Give placement priority over settlement

**Status:** accepted

## Context

Both can peak together: a goal brings 12,000 bets/s while several markets settle. They write to the same wallets, bets and ledger, so they share DynamoDB's capacity. At the worst peak, placement needs ~84,000 write units/s and settlement ~184,000. When capacity runs out, DynamoDB refuses writes from either one.

Their deadlines are very different: a bet has 400 ms, while a market has 60 seconds for 95% of its bets and 5 minutes for all.

## Options

| | No priority | Settlement first | Placement first |
|---|---|---|---|
| **If capacity runs out** | Both fail at random | Bets fail | Settlement slows down |
| **Who notices** | Users who are betting, and winners | Users who are betting, at the busiest moment | Winners, who wait a few more seconds |
| **Can it wait?** | | A bet cannot: the price changes | Yes, nothing is lost |
| **Targets at risk** | 99.95%, 400 ms and 60 s | 99.95% and 400 ms | 60 s |

Separate capacity for each is not an option, because both write to the same tables.

## Choice

**Placement first.** DynamoDB has no priorities, so our code decides who waits:

- Workers pause when a write is refused, while the API retries immediately.
- Workers run on their own instances, so they never take CPU from placement.
- Each market settles at a limited speed, so it cannot overload its part of the index.

Settlement uses what placement leaves free: ~45,500 bets/s at the worst peak. Four markets then take ~42 s, instead of ~33 s on a quiet day.

## What we give up

- **Margin on settlement.** If a server also crashes, the worst case is ~57 s of the 60.
- **Winners wait longer** during a burst before they can bet that money again.
- **A guarantee.** The priority is a rule in our code, so some bets may still be refused before the workers slow down.

## What would change our mind

- **More than 5 markets of 500,000 bets settle during a burst.** The free capacity would no longer be enough for 60 seconds, so we would prepare more.
- **The settlement target becomes a legal or contractual limit.** We would reserve a minimum speed for it.
