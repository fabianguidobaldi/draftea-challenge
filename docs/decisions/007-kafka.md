# 007. Send events to other teams through Kafka

**Status:** accepted

## Context

Notifications, bonuses, risk, analytics and regulatory reporting all react to what happens in our system. The worst peak is ~44,000 events/s *(est.)*. These teams need to:

- receive the events of one bet in order,
- read at their own pace, without affecting each other or us,
- read old events again after fixing a problem.

## Options

| | Kafka, managed by AWS (MSK) | Kinesis | SNS with a queue per team |
|---|---|---|---|
| **Order per bet** | Yes | Yes | Only with its FIFO version |
| **Read old events again** | Yes, 7 days in our case | Yes | Not designed for it |
| **To operate** | We choose and resize brokers | Almost nothing | Almost nothing |
| **For other teams** | Common standard, with tools in most languages | Specific to AWS | Specific to AWS |

## Choice

**Kafka, managed by AWS.** This is the interface that five other teams depend on, so it is the hardest part to change later. A common standard keeps them independent of our choice of AWS for storage.

Kafka only carries events out. Betting and settlement never read from it, so they continue if it fails. Events then wait in DynamoDB's change stream for up to 24 hours.

We use a different tool, SQS, to share out settlement work. That needs delays and a timer per message, which Kafka does not offer, and settlement should not depend on Kafka.

## What we give up

- **The least work for us.** Our other services have no servers to size. Here we must choose brokers, watch their disks and plan their growth.
- **A direct connection.** DynamoDB can send its changes to Kinesis without any code. We run a small publisher instead, which also turns internal changes into the events we promise to other teams.
- **A single messaging tool.** The team must know both Kafka and SQS.

## What would change our mind

- **Draftea's teams do not use Kafka today.** Kinesis would then give them the same guarantees with less work for us.
- **Operating it takes more time than expected** from a six-person team.
