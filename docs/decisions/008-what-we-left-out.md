# 008. What we chose not to build

**Status:** accepted

## Context

Six engineers build and run this. For each item below, the options were to build it now or to leave it out. We left it out when the brief does not ask for it, or when it costs more than the problem it solves.

## Choice and what we give up

| Left out | Why | What we give up |
|---|---|---|
| **A second region** | The brief sets no recovery target, and it adds cost and complexity | A region outage stops the system |
| **Parlays and cash-out** | The brief does not mention them. Selections are already a list | Parlays will need one index item per market |
| **Review of mass corrections** | It needs an operator and delays every correction | A wrong mass correction applies before anyone sees it |
| **Cancelling a withdrawal to cover a debt** | It is a business and regulatory decision | Held withdrawals wait until the balance is positive |
| **A delay on live bets** | The brief does not ask for it | Some bets are accepted between a goal and the suspension |
| **Checking the market inside the transaction** | Every bet would pay for it and compete for the same items | Up to ~900 bets a week *(est.)* settle a few seconds late |
| **Linking ledger entries with hashes** | An administrator could recalculate them, so we need the write-once copy anyway | Changes are found at night, not at once |
| **Markets far above 500,000 bets** | It is the brief's limit | Above ~1.3M bets, one market misses the 60-second target |

Patterns we left out, such as microservices and event sourcing, are in [architecture.md](../architecture.md#code-organization).

## What would change our mind

- **Draftea sets a recovery target** that one region cannot meet.
- **Parlays are planned** within the next year.
- **The provider sends a wrong mass correction**, or the regulator requires a review.
- **The 1-minute check finds many late bets.**
