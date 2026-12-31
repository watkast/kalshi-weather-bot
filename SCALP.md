# Range-Scalp Bot

*Updated Thu Dec 31 18:48 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108455 | 94624 | 13831 (284) | 8 | $-29100.11 | -4.3% |
| **+10¢** | 80167 | 63953 | 16214 (354) | 9 | $-27745.49 | -5.5% |
| **+15¢** | 67033 | 49603 | 17430 (446) | 9 | $-24905.77 | -5.9% |
| **+20¢** | 59636 | 41308 | 18328 (549) | 9 | $-22371.20 | -6.0% |
| **+10¢ (15¢ stop)** | 130362 | 129972 | 390 (235) | 9 | $-46060.64 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 18:48 | +5 | DOGE | DOWN | 0.56 | 0.62 | 0.25 |
| 12-31 18:48 | +5 | ETH | DOWN | 0.66 | open |  |
| 12-31 18:47 | +10 stop | ZEC | UP | 0.69 | open |  |
| 12-31 18:47 | +10 stop | NEAR | UP | 0.60 | open |  |
| 12-31 18:46 | +5 | ETH | DOWN | 0.60 | 0.65 | 0.17 |
| 12-31 18:46 | +10 stop | DOGE | DOWN | 0.58 | open |  |
| 12-31 18:46 | +20 | DOGE | DOWN | 0.58 | open |  |
| 12-31 18:46 | +15 | DOGE | DOWN | 0.58 | open |  |
| 12-31 18:46 | +10 | DOGE | DOWN | 0.58 | open |  |
| 12-31 18:46 | +5 | DOGE | DOWN | 0.58 | 0.66 | 0.46 |
| 12-31 18:46 | +5 | HYPE | DOWN | 0.66 | open |  |
| 12-31 18:46 | +5 | XRP | DOWN | 0.59 | open |  |
| 12-31 18:46 | +5 | ZEC | DOWN | 0.59 | open |  |
| 12-31 18:46 | +10 stop | SOL | DOWN | 0.59 | open |  |
| 12-31 18:46 | +20 | SOL | DOWN | 0.59 | open |  |
| 12-31 18:46 | +15 | SOL | DOWN | 0.59 | open |  |
| 12-31 18:46 | +10 | SOL | DOWN | 0.59 | open |  |
| 12-31 18:46 | +5 | SOL | DOWN | 0.59 | open |  |
| 12-31 18:45 | +10 stop | BNB | DOWN | 0.60 | open |  |
| 12-31 18:45 | +20 | BNB | DOWN | 0.60 | open |  |
| 12-31 18:45 | +15 | BNB | DOWN | 0.61 | open |  |
| 12-31 18:45 | +10 | BNB | DOWN | 0.61 | open |  |
| 12-31 18:45 | +5 | BNB | DOWN | 0.62 | open |  |
| 12-31 18:45 | +10 stop | BTC | DOWN | 0.61 | open |  |
| 12-31 18:45 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-31 18:45 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-31 18:45 | +10 | BTC | DOWN | 0.60 | open |  |
| 12-31 18:45 | +5 | BTC | DOWN | 0.60 | open |  |
| 12-31 18:45 | +10 stop | ETH | DOWN | 0.60 | open |  |
| 12-31 18:45 | +20 | ETH | DOWN | 0.60 | open |  |
| 12-31 18:45 | +15 | ETH | DOWN | 0.60 | open |  |
| 12-31 18:45 | +10 | ETH | DOWN | 0.60 | open |  |
| 12-31 18:45 | +5 | ETH | DOWN | 0.60 | 0.65 | 0.17 |
| 12-31 18:45 | +10 stop | HYPE | DOWN | 0.64 | open |  |
| 12-31 18:45 | +20 | HYPE | DOWN | 0.64 | open |  |
| 12-31 18:45 | +15 | HYPE | DOWN | 0.64 | open |  |
| 12-31 18:45 | +10 | HYPE | DOWN | 0.64 | open |  |
| 12-31 18:45 | +5 | HYPE | DOWN | 0.64 | 0.71 | 0.38 |
| 12-31 18:45 | +10 stop | NEAR | DOWN | 0.57 | 0.42 | -1.86 |
| 12-31 18:45 | +20 | NEAR | DOWN | 0.57 | open |  |
