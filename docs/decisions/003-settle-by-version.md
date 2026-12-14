# 003. Settle by result version, with progress saved on each bet

**Status:** accepted

## Context

A market can have 500,000 open bets, and 95% must settle in 60 seconds. Workers can die halfway. Results can arrive twice, in the wrong order, or be corrected after winners were paid. No bet may be paid twice or missed.

## Options

| | Mark the market as settled | One job with checkpoints | A version on each bet |
|---|---|---|---|
| **A worker dies halfway** | We do not know which bets were paid | Continues from the last checkpoint, and may repeat the bets after it | Continues with the bets still below the version |
| **Same result twice** | Ignored once the market is marked | Needs its own check | Nothing is left to settle |
| **Wrong order** | Needs its own check | Needs its own check | The older version is ignored |
| **Correction after payment** | Needs a separate process | Needs a separate process | The same process, with a newer version |
| **Bet saved as the market closes** | Missed | Missed if the job already passed it | Found by the next check |

## Choice

**A version on each bet.** One rule covers every case: settle any bet whose `settled_version` is lower than the market's result version, unless it is cancelled.

The version changes in the same transaction that moves the money, so a bet cannot be paid without being marked, or marked without being paid. The queue only distributes work, and losing or repeating a message cannot change a balance.

## What we give up

- **One transaction per bet**, at 5 to 7 write units each, instead of cheaper batches.
- **Extra reads.** Every check reads all the bets in its part again, including the settled ones.
- **A human review.** Corrections apply automatically, so a wrong mass correction also does.

## What would change our mind

- **The provider does not send a version.** We would number results as they arrive, but could not tell a late result from a correction. We must confirm this before building.
- **Corrections need approval**, by regulation or after a bad one. The rule would stay the same, with a pause before it runs.
- **Markets grow above ~1.3M bets.** One market would then miss the 60 seconds, and need more than 256 parts.
