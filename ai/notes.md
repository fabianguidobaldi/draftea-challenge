# AI notes

## What I challenged

| | The AI's proposal | My pushback | Result |
|---|---|---|---|
| **Locking the market on every bet** | A shared lock, so no bet is saved just after its market closes | It adds complexity to every bet for a very specific moment. How many bets fall in it? | ~32 a week, or up to ~900 with today's higher volume. No lock: later checks settle them |
| **Checking again after settling** | Three checks, at 10 s, 1 min and 15 min | Why three, and why those times? | 15 min was only the queue's maximum delay, so it was removed. All checks relied on one index, so we added a nightly one that does not |
| **Rounding** | Store odds as integers, and round down to the cent | The result must still become money, and currencies differ: CLP has no cents. Regulation may also apply | One rule per country and currency, saved on each bet |
| **Bets accepted after the result** | Marked as "voided", so a correction could pay them as winners | Should they not have their own state? | A final "cancelled" state that corrections never change |
| **Order of events** | One topic, to keep all the events of a user in order | No team needs that order, and separate topics are cleaner | A topic per type. It also removed a wallet write for every lost bet |
| **Cost estimate** | No cost for scheduled jobs, and S3 hidden under "Other" | The infrastructure calculation was incomplete | ~$19,000 a month instead of ~$18,500. Some database reads were missing too |
| **Prices in memory** | Chose memory without comparing it | Why not Redis? Show me the math | Both handle the load. Memory stayed, because Redis could stop all betting if it fails |
| **Deciding everything first** | Four more decisions before writing a draft | Draft first, then look for weak spots | The first review answered only 1 of the 9 questions fully, which set the next steps |

## What was verified, and how

| | How |
|---|---|
| **DynamoDB limits and unit prices** | Against AWS documentation and its public price list, except internet traffic |
| **Design** | Several reviews against the brief's 9 questions. The last one found that a correction erased the previous result, and that correcting entries had no process |
| **Capacity, settlement time and latency** | By calculation only. Traffic volumes, the share of winners and instance sizes are estimates |
