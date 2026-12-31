# Range-Scalp Bot

*Updated Thu Dec 31 18:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108442 | 94612 | 13830 (284) | 5 | $-29100.46 | -4.3% |
| **+10¢** | 80161 | 63947 | 16214 (354) | 5 | $-27756.02 | -5.5% |
| **+15¢** | 67027 | 49597 | 17430 (446) | 5 | $-24916.60 | -5.9% |
| **+20¢** | 59630 | 41302 | 18328 (549) | 6 | $-22385.45 | -6.0% |
| **+10¢ (15¢ stop)** | 130350 | 129960 | 390 (235) | 3 | $-46053.45 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 18:38 | +10 stop | BNB | DOWN | 0.57 | open |  |
| 12-31 18:36 | +10 stop | HYPE | DOWN | 0.62 | open |  |
| 12-31 18:35 | +15 | ETH | DOWN | 0.68 | open |  |
| 12-31 18:35 | +10 | ETH | DOWN | 0.69 | open |  |
| 12-31 18:35 | +10 stop | BNB | DOWN | 0.64 | 0.48 | -1.95 |
| 12-31 18:35 | +10 stop | BTC | DOWN | 0.63 | 0.48 | -1.85 |
| 12-31 18:35 | +10 stop | ETH | DOWN | 0.63 | open |  |
| 12-31 18:35 | +10 stop | ZEC | DOWN | 0.70 | 0.54 | -1.93 |
| 12-31 18:35 | +5 | HYPE | DOWN | 0.70 | open |  |
| 12-31 18:34 | +10 stop | HYPE | DOWN | 0.51 | 0.62 | 0.75 |
| 12-31 18:34 | +10 stop | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-31 18:34 | +10 stop | BNB | UP | 0.68 | 0.47 | -2.44 |
| 12-31 18:34 | +15 | BNB | UP | 0.68 | open |  |
| 12-31 18:34 | +10 | BNB | UP | 0.68 | open |  |
| 12-31 18:34 | +5 | BNB | UP | 0.68 | open |  |
| 12-31 18:34 | +10 stop | BTC | UP | 0.66 | 0.47 | -2.24 |
| 12-31 18:34 | +20 | BTC | UP | 0.66 | open |  |
| 12-31 18:34 | +15 | BTC | UP | 0.65 | open |  |
| 12-31 18:34 | +10 | BTC | UP | 0.66 | open |  |
| 12-31 18:34 | +5 | BTC | UP | 0.66 | open |  |
| 12-31 18:34 | +10 stop | ETH | UP | 0.68 | 0.52 | -1.94 |
| 12-31 18:34 | +5 | ETH | UP | 0.67 | open |  |
| 12-31 18:34 | +5 | HYPE | DOWN | 0.51 | 0.58 | 0.34 |
| 12-31 18:34 | +10 stop | XRP | DOWN | 0.69 | 0.80 | 0.83 |
| 12-31 18:34 | +10 stop | ZEC | UP | 0.68 | 0.53 | -1.84 |
| 12-31 18:34 | +10 | ZEC | UP | 0.68 | open |  |
| 12-31 18:34 | +5 | ZEC | UP | 0.68 | open |  |
| 12-31 18:34 | +10 stop | DOGE | DOWN | 0.68 | 0.80 | 0.92 |
| 12-31 18:33 | +5 | HYPE | UP | 0.43 | 0.54 | 0.74 |
| 12-31 18:33 | +10 stop | SOL | UP | 0.55 | 0.33 | -2.52 |
| 12-31 18:33 | +10 stop | XRP | UP | 0.71 | 0.53 | -2.12 |
| 12-31 18:32 | +10 stop | NEAR | UP | 0.55 | 0.35 | -2.34 |
| 12-31 18:31 | +10 stop | BNB | UP | 0.60 | 0.74 | 1.09 |
| 12-31 18:31 | +20 | BNB | UP | 0.60 | open |  |
| 12-31 18:31 | +15 | BNB | UP | 0.60 | 0.77 | 1.40 |
| 12-31 18:31 | +10 | BNB | UP | 0.60 | 0.74 | 1.09 |
| 12-31 18:31 | +5 | BNB | UP | 0.60 | 0.74 | 1.09 |
| 12-31 18:31 | +10 stop | BTC | UP | 0.57 | 0.70 | 0.97 |
| 12-31 18:31 | +20 | BTC | UP | 0.57 | 0.83 | 2.32 |
| 12-31 18:31 | +15 | BTC | UP | 0.57 | 0.83 | 2.32 |
