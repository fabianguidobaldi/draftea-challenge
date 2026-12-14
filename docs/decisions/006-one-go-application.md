# 006. One application with modules, written in Go

**Status:** accepted

## Context

Every money movement changes the wallet, the ledger and a bet, deposit or withdrawal in one transaction ([decision 002](002-dynamodb.md)). Six engineers build and run everything. Placement must answer in 400 ms, while settlement arrives in bursts and can wait.

## Options

| | One process | One application, several roles | Microservices |
|---|---|---|---|
| **Placing a bet** | One transaction | One transaction | Several steps, each with its own data |
| **If it fails halfway** | Nothing is saved | Nothing is saved | Money is reserved without a bet, and we must undo it |
| **Settlement burst** | Takes CPU from placement | Runs on its own instances | Runs on its own instances |
| **To operate** | 1 application | 1 application, 3 services | Several applications and their contracts |

For the language we compared **Go and Node.js**. Both handle this traffic, which mostly waits for the database.

## Choice

**One application, started as `api`, `settlement` or `background`.** The roles share the code and the image, but scale separately, on Amazon ECS with Fargate.

**Go, because prices live in memory** ([decision 005](005-prices-in-memory.md)). One Go process uses a whole 8 vCPU instance, so 20 instances *(est.)* need 20 copies of the prices and 20 feed connections. Node.js usually runs one process per vCPU, so it would need ~160.

## What we give up

- **Independent code.** A bug in a shared module can affect all three roles.
- **Enforced boundaries.** Only our rules and an automatic check on imports keep modules apart.
- **Team experience**, if the engineers mostly know Node.js.

## What would change our mind

- **Several teams work on this code** and block each other's releases.
- **Most of the six engineers do not know Go.** Their experience matters more than this difference.
- **Prices move out of the API's memory.** Our main argument for Go would disappear.
