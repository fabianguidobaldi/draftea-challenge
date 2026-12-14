# 002. Store money and bets in DynamoDB, not sharded PostgreSQL

**Status:** accepted. Replaces our first draft, PostgreSQL split into 8 shards.

## Context

The worst peak is a goal burst (12,000 bets/s) while 4 markets of 500,000 bets settle at once *(est.)*. That is 180,000 row writes/s in PostgreSQL, or 268,000 write units/s in DynamoDB. Six engineers build and run everything, including on-call.

## Options

| | One PostgreSQL | Sharded PostgreSQL | DynamoDB |
|---|---|---|---|
| **Worst peak** | 2.2 times what a 16 vCPU server with local disks handles ([vendor test](https://clickhouse.com/resources/engineering/scale-postgres-increase-tps-without-sharding), converted to row writes) | Fits in 8 shards with local disks | Fits, after a quota increase |
| **A server fails** | All users stop | 1/8 of users stop | Handled by AWS |
| **Who operates it** | Us | Us: 24 servers | AWS |
| **Cost per month** | Not estimated | ~$15,000 *(rough est.)* | ~$12,500 *(est.)* at 1B bets |
| **Rules in the database** | Constraints and SQL | Constraints and SQL | Conditions on each write; the rest is in our code |

## Choice

**DynamoDB, with on-demand pricing.** Almost everything is read and written by user, which suits it. Traffic is spiky: the average is ~2% of the worst peak, and provisioned capacity is only cheaper above ~29% use. It also removes shards, failovers and standby lag from a six-person on-call.

Cost did not decide it: the two estimates are close, and the PostgreSQL one is rough.

## What we give up

- **Portability.** Leaving AWS would mean rewriting the storage layer.
- **SQL and constraints.** "Entries sum to zero" is checked in our code and by a nightly job. Audits across users need an export.
- **Batch settlement.** Each bet is its own transaction, because one transaction holds at most [100 items](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html).

## What would change our mind

- **AWS refuses the quota.** The [default is 40,000 units/s per table](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ServiceQuotas.html). We would ask before building.
- **Volume stays above ~1.2B bets per month.** DynamoDB would then cost more than our PostgreSQL estimate, before counting the people to run it.
- **The first rollout steps miss** 400 ms p99, or show many conflicts.
