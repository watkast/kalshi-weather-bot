# Range-Scalp Bot

*Updated Thu Dec 31 18:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108429 | 94601 | 13828 (284) | 2 | $-29093.58 | -4.3% |
| **+10¢** | 80151 | 63939 | 16212 (354) | 2 | $-27750.40 | -5.5% |
| **+15¢** | 67016 | 49590 | 17426 (446) | 4 | $-24901.00 | -5.9% |
| **+20¢** | 59621 | 41297 | 18324 (549) | 5 | $-22372.70 | -6.0% |
| **+10¢ (15¢ stop)** | 130327 | 129937 | 390 (235) | 0 | $-46025.37 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 18:27 | +10 stop | HYPE | DOWN | 0.35 | 0.54 | 1.56 |
| 12-31 18:27 | +10 | HYPE | DOWN | 0.34 | 0.54 | 1.66 |
| 12-31 18:27 | +5 | HYPE | DOWN | 0.34 | 0.54 | 1.66 |
| 12-31 18:26 | +10 stop | BTC | DOWN | 0.67 | 0.81 | 1.13 |
| 12-31 18:25 | +10 stop | ZEC | DOWN | 0.64 | 0.37 | -3.04 |
| 12-31 18:25 | +5 | ZEC | DOWN | 0.64 | open |  |
| 12-31 18:25 | +10 stop | XRP | UP | 0.59 | 0.74 | 1.19 |
| 12-31 18:25 | +15 | XRP | UP | 0.58 | 0.74 | 1.28 |
| 12-31 18:25 | +10 | XRP | UP | 0.57 | 0.74 | 1.38 |
| 12-31 18:25 | +5 | XRP | UP | 0.59 | 0.66 | 0.37 |
| 12-31 18:24 | +10 stop | BTC | UP | 0.61 | 0.37 | -2.74 |
| 12-31 18:24 | +5 | BNB | DOWN | 0.67 | 0.75 | 0.50 |
| 12-31 18:24 | +10 stop | HYPE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-31 18:24 | +15 | HYPE | DOWN | 0.60 | open |  |
| 12-31 18:24 | +10 | HYPE | DOWN | 0.60 | 0.71 | 0.78 |
| 12-31 18:24 | +5 | HYPE | DOWN | 0.60 | 0.69 | 0.58 |
| 12-31 18:24 | +10 stop | NEAR | UP | 0.56 | 0.33 | -2.64 |
| 12-31 18:24 | +20 | NEAR | UP | 0.56 | 0.82 | 2.31 |
| 12-31 18:24 | +15 | NEAR | UP | 0.56 | 0.82 | 2.31 |
| 12-31 18:24 | +10 | NEAR | UP | 0.56 | 0.82 | 2.31 |
| 12-31 18:24 | +5 | NEAR | UP | 0.57 | 0.82 | 2.21 |
| 12-31 18:23 | +10 stop | DOGE | DOWN | 0.71 | 0.50 | -2.43 |
| 12-31 18:22 | +10 stop | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-31 18:22 | +10 | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-31 18:22 | +5 | BNB | DOWN | 0.64 | 0.69 | 0.18 |
| 12-31 18:22 | +10 stop | ETH | DOWN | 0.60 | 0.74 | 1.09 |
| 12-31 18:22 | +5 | DOGE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-31 18:22 | +10 stop | HYPE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-31 18:21 | +10 stop | BTC | UP | 0.68 | 0.53 | -1.84 |
| 12-31 18:21 | +15 | BTC | UP | 0.68 | open |  |
| 12-31 18:21 | +10 | BTC | UP | 0.68 | open |  |
| 12-31 18:21 | +5 | BTC | UP | 0.68 | open |  |
| 12-31 18:21 | +10 stop | NEAR | DOWN | 0.62 | 0.73 | 0.79 |
| 12-31 18:21 | +10 | NEAR | DOWN | 0.62 | 0.73 | 0.79 |
| 12-31 18:21 | +5 | NEAR | DOWN | 0.62 | 0.70 | 0.48 |
| 12-31 18:20 | +5 | ETH | DOWN | 0.61 | 0.74 | 0.99 |
| 12-31 18:20 | +5 | HYPE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-31 18:20 | +10 stop | BTC | UP | 0.56 | 0.72 | 1.27 |
| 12-31 18:20 | +20 | BTC | UP | 0.56 | open |  |
| 12-31 18:20 | +15 | BTC | UP | 0.57 | 0.72 | 1.17 |
