# Assumptions

Only the ones that would change the design if we are wrong, ordered by impact. Figures marked *(est.)* are ours.

| # | Gap or conflict | Assumption | We would have asked |
|---|---|---|---|
| 1 | **Conflict:** pay winners in 60 s, but results can be corrected after payment | Pay immediately, and apply corrections automatically. The balance may go negative, which blocks bets and holds unsent withdrawals. **Accepted risk:** nobody reviews a wrong mass correction first | How late do corrections arrive? Can we legally take winnings back? |
| 2 | **Gap:** a late result looks the same as a correction | Each result carries an increasing version per market, and the highest wins | Is there a version or sequence number? |
| 3 | **Gap:** payments can be repeated or have an unknown outcome | The provider repeats the same ID for the same deposit, and pays a repeated withdrawal ID only once. Until we know the outcome, the money stays reserved | Are both true? |
| 4 | **Conflict:** odds are external, but placement needs 99.95% and 400 ms | We keep prices from a feed in memory, and accept only an equal or better price for the user. A feed silent for 2 s counts as suspended | Is there a push feed? What is its SLA? |
| 5 | **Conflict:** the burst follows a goal, when markets are usually suspended | Size for 12,000 accepted bets/s, and reject at once if suspended. **Accepted risk:** bets placed between the goal and the suspension | Is 12,000/s attempts or accepted bets? |
| 6 | **Gap:** the settlement target is per market, but a final whistle resolves several | Size for 4 markets of 500,000 bets *(est.)* settling during a goal burst. Placement has priority | How many markets resolve together? |
| 7 | **Gap:** the brief gives rates, not totals | ~1B bets per month: 200/s all week, plus 8 hours a week at 4,000/s *(est.)* | What are the real monthly totals? |
| 8 | **Gap:** no recovery target behind "never lost" | One region, three zones. Losing the region stops the system | Which failures must we survive? |

**Second country:** one currency per wallet, with no conversion. Amounts are whole numbers of its smallest unit, and payouts are rounded down once, when the bet is accepted.

**Out of scope:** parlays (selections are already a list, to prepare for them), cash-out, results withdrawn without a new one, operator tools other than adjustments, tax on winnings and bonus money.
