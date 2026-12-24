# Range-Scalp Bot

*Updated Thu Dec 24 10:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98522 | 85968 | 12554 (253) | 2 | $-26364.63 | -4.3% |
| **+10¢** | 72911 | 58207 | 14704 (309) | 2 | $-25051.40 | -5.5% |
| **+15¢** | 61046 | 45235 | 15811 (393) | 2 | $-22378.92 | -5.8% |
| **+20¢** | 54281 | 37648 | 16633 (487) | 2 | $-20164.16 | -5.9% |
| **+10¢ (15¢ stop)** | 118803 | 118460 | 343 (203) | 0 | $-42676.35 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 10:26 | +10 stop | XRP | DOWN | 0.69 | 0.80 | 0.83 |
| 12-24 10:26 | +20 | XRP | DOWN | 0.69 | 0.92 | 2.07 |
| 12-24 10:26 | +15 | XRP | DOWN | 0.69 | 0.88 | 1.67 |
| 12-24 10:26 | +10 | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-24 10:26 | +5 | XRP | DOWN | 0.70 | 0.77 | 0.42 |
| 12-24 10:25 | +10 stop | NEAR | DOWN | 0.71 | 0.53 | -2.13 |
| 12-24 10:25 | +20 | NEAR | DOWN | 0.71 | 0.92 | 1.86 |
| 12-24 10:25 | +15 | NEAR | DOWN | 0.71 | 0.89 | 1.58 |
| 12-24 10:25 | +10 stop | BTC | DOWN | 0.57 | 0.67 | 0.66 |
| 12-24 10:25 | +20 | BTC | DOWN | 0.57 | open |  |
| 12-24 10:25 | +15 | BTC | DOWN | 0.57 | open |  |
| 12-24 10:25 | +10 | BTC | DOWN | 0.57 | 0.67 | 0.66 |
| 12-24 10:25 | +5 | BTC | DOWN | 0.57 | 0.67 | 0.66 |
| 12-24 10:23 | +5 | NEAR | UP | 0.59 | open |  |
| 12-24 10:23 | +10 stop | HYPE | UP | 0.50 | 0.62 | 0.85 |
| 12-24 10:23 | +10 stop | HYPE | UP | 0.52 | 0.63 | 0.75 |
| 12-24 10:23 | +5 | SOL | DOWN | 0.63 | 0.73 | 0.69 |
| 12-24 10:21 | +10 stop | SOL | DOWN | 0.65 | 0.81 | 1.33 |
| 12-24 10:21 | +20 | SOL | DOWN | 0.65 | 0.87 | 1.96 |
| 12-24 10:21 | +15 | SOL | DOWN | 0.65 | 0.81 | 1.33 |
| 12-24 10:21 | +10 | SOL | DOWN | 0.65 | 0.81 | 1.33 |
| 12-24 10:21 | +5 | SOL | DOWN | 0.65 | 0.72 | 0.39 |
| 12-24 10:21 | +10 stop | NEAR | UP | 0.64 | 0.48 | -1.95 |
| 12-24 10:21 | +10 | NEAR | UP | 0.64 | open |  |
| 12-24 10:21 | +5 | NEAR | UP | 0.64 | 0.72 | 0.48 |
| 12-24 10:21 | +10 stop | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-24 10:21 | +20 | XRP | DOWN | 0.70 | 0.91 | 1.88 |
| 12-24 10:21 | +15 | XRP | DOWN | 0.70 | 0.85 | 1.26 |
| 12-24 10:21 | +10 | XRP | DOWN | 0.70 | 0.80 | 0.73 |
| 12-24 10:21 | +5 | XRP | DOWN | 0.70 | 0.79 | 0.63 |
| 12-24 10:20 | +10 stop | HYPE | DOWN | 0.68 | 0.52 | -1.94 |
| 12-24 10:20 | +20 | HYPE | DOWN | 0.68 | open |  |
| 12-24 10:20 | +15 | HYPE | DOWN | 0.68 | open |  |
| 12-24 10:20 | +10 | HYPE | DOWN | 0.68 | open |  |
| 12-24 10:20 | +5 | HYPE | DOWN | 0.69 | open |  |
| 12-24 10:20 | +10 stop | NEAR | DOWN | 0.51 | 0.64 | 0.95 |
| 12-24 10:20 | +20 | NEAR | DOWN | 0.51 | 0.81 | 2.71 |
| 12-24 10:20 | +15 | NEAR | DOWN | 0.51 | 0.70 | 1.57 |
| 12-24 10:20 | +10 | NEAR | DOWN | 0.51 | 0.64 | 0.95 |
| 12-24 10:20 | +5 | NEAR | DOWN | 0.51 | 0.64 | 0.95 |
