# Range-Scalp Bot

*Updated Sat Dec 05 04:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79328 | 69194 | 10134 (182) | 0 | $-21505.09 | -4.3% |
| **+10¢** | 58987 | 47125 | 11862 (228) | 1 | $-20345.37 | -5.5% |
| **+15¢** | 49406 | 36637 | 12769 (289) | 2 | $-18306.41 | -5.9% |
| **+20¢** | 43970 | 30531 | 13439 (362) | 3 | $-16598.40 | -6.0% |
| **+10¢ (15¢ stop)** | 96434 | 96193 | 241 (144) | 1 | $-35718.40 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 04:24 | +10 stop | DOGE | DOWN | 0.60 | open |  |
| 12-05 04:23 | +10 stop | XRP | DOWN | 0.57 | 0.78 | 1.79 |
| 12-05 04:23 | +10 | XRP | DOWN | 0.57 | 0.78 | 1.79 |
| 12-05 04:23 | +5 | XRP | DOWN | 0.57 | 0.78 | 1.79 |
| 12-05 04:22 | +10 | DOGE | DOWN | 0.55 | open |  |
| 12-05 04:22 | +5 | DOGE | DOWN | 0.55 | 0.62 | 0.35 |
| 12-05 04:22 | +5 | HYPE | DOWN | 0.65 | 0.81 | 1.33 |
| 12-05 04:18 | +10 stop | XRP | DOWN | 0.66 | 0.77 | 0.81 |
| 12-05 04:18 | +10 stop | DOGE | DOWN | 0.71 | 0.52 | -2.23 |
| 12-05 04:18 | +10 stop | SOL | UP | 0.60 | 0.26 | -3.71 |
| 12-05 04:18 | +10 stop | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-05 04:18 | +20 | BNB | DOWN | 0.67 | 0.90 | 2.08 |
| 12-05 04:18 | +15 | BNB | DOWN | 0.67 | 0.83 | 1.34 |
| 12-05 04:18 | +10 | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-05 04:18 | +5 | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-05 04:18 | +10 stop | DOGE | UP | 0.61 | 0.33 | -3.13 |
| 12-05 04:17 | +10 stop | BTC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-05 04:17 | +20 | BTC | DOWN | 0.66 | 0.88 | 1.96 |
| 12-05 04:17 | +15 | BTC | DOWN | 0.65 | 0.83 | 1.54 |
| 12-05 04:17 | +10 | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-05 04:17 | +5 | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-05 04:17 | +10 stop | ETH | DOWN | 0.52 | 0.66 | 1.06 |
| 12-05 04:17 | +20 | ETH | DOWN | 0.52 | 0.74 | 1.88 |
| 12-05 04:17 | +15 | ETH | DOWN | 0.52 | 0.74 | 1.88 |
| 12-05 04:17 | +10 | ETH | DOWN | 0.51 | 0.66 | 1.16 |
| 12-05 04:17 | +5 | ETH | DOWN | 0.51 | 0.58 | 0.34 |
| 12-05 04:16 | +10 stop | DOGE | DOWN | 0.65 | 0.48 | -2.04 |
| 12-05 04:16 | +20 | DOGE | DOWN | 0.65 | open |  |
| 12-05 04:16 | +15 | DOGE | DOWN | 0.65 | open |  |
| 12-05 04:16 | +10 | DOGE | DOWN | 0.65 | 0.78 | 1.01 |
| 12-05 04:16 | +5 | DOGE | DOWN | 0.65 | 0.71 | 0.29 |
| 12-05 04:16 | +10 stop | HYPE | DOWN | 0.64 | 0.49 | -1.85 |
| 12-05 04:16 | +20 | HYPE | DOWN | 0.64 | open |  |
| 12-05 04:16 | +15 | HYPE | DOWN | 0.64 | 0.81 | 1.42 |
| 12-05 04:16 | +10 | HYPE | DOWN | 0.65 | 0.81 | 1.33 |
| 12-05 04:16 | +5 | HYPE | DOWN | 0.65 | 0.70 | 0.19 |
| 12-05 04:16 | +10 stop | SOL | DOWN | 0.64 | 0.44 | -2.35 |
| 12-05 04:16 | +20 | SOL | DOWN | 0.65 | 0.85 | 1.75 |
| 12-05 04:16 | +15 | SOL | DOWN | 0.65 | 0.83 | 1.54 |
| 12-05 04:16 | +10 | SOL | DOWN | 0.65 | 0.83 | 1.54 |
