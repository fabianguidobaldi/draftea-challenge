# 001. Keep a ledger and a running total

**Status:** accepted

## Context

Every balance change must be explainable for 5 years: what changed, why and in what order. Users also read their balance ~20 times per bet, up to 240,000 times per second, and every bet needs the exact balance before it is accepted.

## Options

| | Balance only | Ledger only | Ledger and running total |
|---|---|---|---|
| **Read a balance** | One item | Add up the user's entries, ~330 bets a month on average | One item |
| **Explain a balance** | Not possible | Yes | Yes |
| **Rebuild a balance** | Not possible | Nothing to rebuild | From the ledger |
| **Two bets at once** | One balance version decides | Both can add an entry, so we would need a lock or a version anyway | One wallet version decides |
| **Risk** | A bug leaves no trace | Slow reads | The two could disagree |

## Choice

**Both, saved in the same transaction.** The ledger is the source of truth, and `wallet` is a running total that we can always rebuild from it. Each ledger entry holds both sides of the movement and sums to zero, so money cannot appear or disappear without being noticed.

Ledger entries carry the wallet version. This gives their exact order, and a missing number reveals a missing entry.

## What we give up

- **More writes.** Updating the wallet takes ~2.8 of the 12.8 write units per bet, or ~$1,800 a month.
- **Two copies of the truth.** A nightly job rebuilds every balance and compares it with `wallet`.
- **One change at a time per user.** Two changes to one wallet compete, and one must retry.
- **No live total for the house.** Every bet would compete to update it, so we add it up from the ledger copy.

## What would change our mind

- **Retries on one wallet become common**, for example for users with many bets settling at once. We would group several movements into one change.
- **The nightly check finds differences** that do not come from a bug we can fix.
