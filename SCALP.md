# Range-Scalp Bot

*Updated Thu Dec 10 12:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83931 | 73199 | 10732 (206) | 1 | $-22753.96 | -4.3% |
| **+10¢** | 62324 | 49757 | 12567 (258) | 1 | $-21568.86 | -5.5% |
| **+15¢** | 52179 | 38647 | 13532 (323) | 1 | $-19541.37 | -6.0% |
| **+20¢** | 46447 | 32217 | 14230 (399) | 1 | $-17639.36 | -6.1% |
| **+10¢ (15¢ stop)** | 101864 | 101588 | 276 (167) | 0 | $-37622.95 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 12:51 | +10 stop | HYPE | DOWN | 0.67 | 0.86 | 1.65 |
| 12-10 12:48 | +10 stop | BTC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-10 12:48 | +20 | BTC | DOWN | 0.66 | 0.87 | 1.86 |
| 12-10 12:48 | +15 | BTC | DOWN | 0.66 | 0.83 | 1.44 |
| 12-10 12:48 | +10 | BTC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-10 12:48 | +5 | BTC | DOWN | 0.66 | 0.71 | 0.19 |
| 12-10 12:48 | +10 stop | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-10 12:48 | +20 | ZEC | DOWN | 0.65 | 0.86 | 1.85 |
| 12-10 12:48 | +15 | ZEC | DOWN | 0.65 | 0.83 | 1.54 |
| 12-10 12:48 | +10 | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-10 12:48 | +5 | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-10 12:48 | +10 stop | HYPE | UP | 0.63 | 0.45 | -2.15 |
| 12-10 12:48 | +20 | HYPE | UP | 0.63 | open |  |
| 12-10 12:48 | +15 | HYPE | UP | 0.63 | open |  |
| 12-10 12:48 | +10 | HYPE | UP | 0.63 | open |  |
| 12-10 12:48 | +5 | HYPE | UP | 0.63 | open |  |
| 12-10 12:46 | +10 stop | SOL | DOWN | 0.60 | 0.71 | 0.78 |
| 12-10 12:46 | +20 | SOL | DOWN | 0.60 | 0.82 | 1.92 |
| 12-10 12:46 | +15 | SOL | DOWN | 0.61 | 0.76 | 1.20 |
| 12-10 12:46 | +10 | SOL | DOWN | 0.61 | 0.71 | 0.68 |
| 12-10 12:46 | +5 | SOL | DOWN | 0.61 | 0.71 | 0.68 |
| 12-10 12:41 | +10 stop | XRP | UP | 0.70 | 0.80 | 0.73 |
| 12-10 12:41 | +5 | XRP | UP | 0.69 | 0.80 | 0.83 |
| 12-10 12:40 | +10 stop | XRP | DOWN | 0.51 | 0.35 | -1.94 |
| 12-10 12:40 | +15 | XRP | DOWN | 0.51 | yes | -5.28 |
| 12-10 12:40 | +10 | XRP | DOWN | 0.51 | yes | -5.28 |
| 12-10 12:40 | +5 | XRP | DOWN | 0.51 | 0.56 | 0.14 |
| 12-10 12:37 | +10 stop | NEAR | DOWN | 0.68 | 0.82 | 1.13 |
| 12-10 12:37 | +5 | NEAR | DOWN | 0.68 | 0.76 | 0.51 |
| 12-10 12:37 | +10 stop | XRP | UP | 0.50 | 0.69 | 1.57 |
| 12-10 12:37 | +15 | BTC | UP | 0.64 | 0.80 | 1.31 |
| 12-10 12:37 | +5 | BTC | UP | 0.64 | 0.69 | 0.18 |
| 12-10 12:36 | +5 | NEAR | DOWN | 0.55 | 0.77 | 1.89 |
| 12-10 12:36 | +10 stop | ETH | UP | 0.65 | 0.78 | 1.01 |
| 12-10 12:36 | +10 | ETH | UP | 0.65 | 0.78 | 1.01 |
| 12-10 12:36 | +5 | ETH | UP | 0.65 | 0.78 | 1.01 |
| 12-10 12:36 | +10 stop | ZEC | DOWN | 0.70 | 0.44 | -2.93 |
| 12-10 12:35 | +10 stop | BTC | UP | 0.65 | 0.80 | 1.22 |
| 12-10 12:35 | +5 | ETH | UP | 0.42 | 0.51 | 0.54 |
| 12-10 12:35 | +10 stop | XRP | UP | 0.50 | 0.61 | 0.75 |
