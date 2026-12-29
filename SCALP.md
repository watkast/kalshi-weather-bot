# Range-Scalp Bot

*Updated Tue Dec 29 04:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105225 | 91807 | 13418 (277) | 5 | $-28210.09 | -4.3% |
| **+10¢** | 77778 | 62052 | 15726 (343) | 5 | $-26914.46 | -5.5% |
| **+15¢** | 65051 | 48152 | 16899 (427) | 7 | $-24091.69 | -5.9% |
| **+20¢** | 57899 | 40122 | 17777 (528) | 7 | $-21662.16 | -6.0% |
| **+10¢ (15¢ stop)** | 126594 | 126220 | 374 (222) | 2 | $-44773.02 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 04:09 | +10 stop | ETH | DOWN | 0.70 | open |  |
| 12-29 04:09 | +10 | ETH | DOWN | 0.70 | open |  |
| 12-29 04:09 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-29 04:09 | +10 stop | DOGE | DOWN | 0.56 | open |  |
| 12-29 04:09 | +15 | DOGE | DOWN | 0.56 | open |  |
| 12-29 04:09 | +10 | DOGE | DOWN | 0.58 | open |  |
| 12-29 04:09 | +5 | DOGE | DOWN | 0.58 | open |  |
| 12-29 04:07 | +5 | SOL | DOWN | 0.64 | 0.75 | 0.79 |
| 12-29 04:05 | +5 | ZEC | UP | 0.65 | 0.87 | 1.96 |
| 12-29 04:05 | +10 stop | ZEC | UP | 0.63 | 0.87 | 2.15 |
| 12-29 04:04 | +10 stop | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-29 04:04 | +10 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-29 04:04 | +5 | ETH | DOWN | 0.66 | 0.74 | 0.50 |
| 12-29 04:04 | +10 stop | DOGE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-29 04:04 | +10 | DOGE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-29 04:04 | +5 | DOGE | DOWN | 0.63 | 0.71 | 0.48 |
| 12-29 04:04 | +10 stop | HYPE | UP | 0.58 | 0.70 | 0.87 |
| 12-29 04:04 | +10 stop | XRP | DOWN | 0.71 | 0.82 | 0.84 |
| 12-29 04:04 | +20 | XRP | DOWN | 0.71 | open |  |
| 12-29 04:04 | +15 | XRP | DOWN | 0.71 | open |  |
| 12-29 04:04 | +10 | XRP | DOWN | 0.71 | 0.82 | 0.84 |
| 12-29 04:04 | +5 | XRP | DOWN | 0.71 | 0.77 | 0.32 |
| 12-29 04:04 | +10 stop | BNB | UP | 0.63 | 0.77 | 1.10 |
| 12-29 04:04 | +10 stop | SOL | DOWN | 0.61 | 0.75 | 1.09 |
| 12-29 04:04 | +10 | SOL | DOWN | 0.61 | 0.75 | 1.09 |
| 12-29 04:04 | +5 | SOL | DOWN | 0.61 | 0.67 | 0.27 |
| 12-29 04:03 | +10 stop | NEAR | UP | 0.53 | 0.66 | 0.96 |
| 12-29 04:01 | +10 stop | HYPE | DOWN | 0.60 | 0.45 | -1.85 |
| 12-29 04:01 | +20 | HYPE | DOWN | 0.60 | open |  |
| 12-29 04:01 | +15 | HYPE | DOWN | 0.61 | open |  |
| 12-29 04:01 | +10 | HYPE | DOWN | 0.61 | open |  |
| 12-29 04:01 | +5 | HYPE | DOWN | 0.62 | open |  |
| 12-29 04:01 | +10 stop | BNB | DOWN | 0.65 | 0.48 | -2.04 |
| 12-29 04:01 | +20 | BNB | DOWN | 0.65 | open |  |
| 12-29 04:01 | +15 | BNB | DOWN | 0.65 | open |  |
| 12-29 04:01 | +10 | BNB | DOWN | 0.65 | open |  |
| 12-29 04:01 | +5 | BNB | DOWN | 0.65 | open |  |
| 12-29 04:01 | +10 stop | NEAR | UP | 0.68 | 0.52 | -1.94 |
| 12-29 04:01 | +20 | NEAR | UP | 0.68 | 0.88 | 1.76 |
| 12-29 04:01 | +15 | NEAR | UP | 0.68 | 0.88 | 1.76 |
