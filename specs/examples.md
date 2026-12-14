# Examples

The same won bet, as a ledger entry and as an event. The fields are described in [data-and-events.md](../docs/data-and-events.md).

## Ledger entry

```json
{
  "user_id": "u_8f3k2m",
  "entry_key": "W#000000001182",
  "type": "bet_won",
  "reference": "0197f3a2-5c1e-7b40-9d2a-3f6c8e1b7a55#1",
  "lines": { "open_stakes": -10000, "house": -15000, "available": 25000 },
  "available_after": 45000,
  "currency": "MXN",
  "occurred_at": "2026-12-13T20:41:07.312Z"
}
```

## Event

```json
{
  "event_id": "0197f3a2-5c1e-7b40-9d2a-3f6c8e1b7a55:settled:1",
  "type": "bet.settled",
  "schema_version": 1,
  "occurred_at": "2026-12-13T20:41:07.312Z",
  "user_id": "u_8f3k2m",
  "currency": "MXN",
  "available_after": 45000,
  "wallet_version": 1182,
  "bet_id": "0197f3a2-5c1e-7b40-9d2a-3f6c8e1b7a55",
  "outcome": "won",
  "credited": 25000,
  "result_version": 1
}
```
