# Range-Scalp Bot

*Updated Thu Dec 10 02:35 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83700 | 73000 | 10700 (200) | 1 | $-22726.63 | -4.3% |
| **+10¢** | 62152 | 49625 | 12527 (252) | 2 | $-21519.73 | -5.5% |
| **+15¢** | 52053 | 38565 | 13488 (316) | 2 | $-19466.22 | -6.0% |
| **+20¢** | 46337 | 32150 | 14187 (391) | 4 | $-17599.84 | -6.1% |
| **+10¢ (15¢ stop)** | 101605 | 101335 | 270 (162) | 2 | $-37539.56 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 02:35 | +10 stop | DOGE | UP | 0.64 | open |  |
| 12-10 02:35 | +20 | DOGE | UP | 0.64 | open |  |
| 12-10 02:35 | +15 | DOGE | UP | 0.64 | open |  |
| 12-10 02:35 | +10 | DOGE | UP | 0.64 | open |  |
| 12-10 02:35 | +5 | DOGE | UP | 0.64 | open |  |
| 12-10 02:35 | +10 stop | XRP | UP | 0.59 | open |  |
| 12-10 02:35 | +15 | XRP | UP | 0.59 | open |  |
| 12-10 02:35 | +10 | XRP | UP | 0.59 | open |  |
| 12-10 02:35 | +5 | XRP | UP | 0.58 | 0.63 | 0.15 |
| 12-10 02:33 | +5 | XRP | UP | 0.65 | 0.76 | 0.81 |
| 12-10 02:32 | +10 stop | NEAR | UP | 0.64 | 0.75 | 0.79 |
| 12-10 02:32 | +20 | NEAR | UP | 0.63 | 0.84 | 1.80 |
| 12-10 02:32 | +15 | NEAR | UP | 0.63 | 0.79 | 1.28 |
| 12-10 02:32 | +10 | NEAR | UP | 0.63 | 0.75 | 0.86 |
| 12-10 02:32 | +5 | NEAR | UP | 0.62 | 0.75 | 0.95 |
| 12-10 02:31 | +10 stop | XRP | UP | 0.61 | 0.76 | 1.20 |
| 12-10 02:31 | +20 | XRP | UP | 0.61 | open |  |
| 12-10 02:31 | +15 | XRP | UP | 0.61 | 0.76 | 1.20 |
| 12-10 02:31 | +10 | XRP | UP | 0.61 | 0.76 | 1.20 |
| 12-10 02:31 | +5 | XRP | UP | 0.61 | 0.69 | 0.48 |
| 12-10 02:31 | +10 stop | BTC | UP | 0.60 | 0.78 | 1.50 |
| 12-10 02:31 | +20 | BTC | UP | 0.59 | 0.79 | 1.71 |
| 12-10 02:31 | +15 | BTC | UP | 0.59 | 0.78 | 1.60 |
| 12-10 02:31 | +10 | BTC | UP | 0.59 | 0.78 | 1.60 |
| 12-10 02:31 | +5 | BTC | UP | 0.59 | 0.67 | 0.47 |
| 12-10 02:31 | +10 stop | HYPE | UP | 0.60 | 0.75 | 1.19 |
| 12-10 02:31 | +20 | HYPE | UP | 0.60 | 0.81 | 1.82 |
| 12-10 02:31 | +15 | HYPE | UP | 0.60 | 0.75 | 1.19 |
| 12-10 02:31 | +10 | HYPE | UP | 0.60 | 0.75 | 1.19 |
| 12-10 02:31 | +5 | HYPE | UP | 0.60 | 0.75 | 1.19 |
| 12-10 02:31 | +10 stop | DOGE | UP | 0.61 | 0.71 | 0.68 |
| 12-10 02:31 | +20 | DOGE | UP | 0.61 | 0.83 | 1.93 |
| 12-10 02:31 | +15 | DOGE | UP | 0.60 | 0.78 | 1.50 |
| 12-10 02:31 | +10 | DOGE | UP | 0.61 | 0.71 | 0.68 |
| 12-10 02:31 | +5 | DOGE | UP | 0.61 | 0.66 | 0.17 |
| 12-10 02:31 | +10 stop | SOL | UP | 0.65 | 0.79 | 1.12 |
| 12-10 02:31 | +20 | SOL | UP | 0.67 | open |  |
| 12-10 02:31 | +15 | SOL | UP | 0.68 | 0.83 | 1.24 |
| 12-10 02:31 | +10 | SOL | UP | 0.68 | 0.79 | 0.82 |
| 12-10 02:31 | +5 | SOL | UP | 0.68 | 0.74 | 0.30 |
