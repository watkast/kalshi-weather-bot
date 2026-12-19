# Range-Scalp Bot

*Updated Sat Dec 19 11:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91511 | 79826 | 11685 (235) | 2 | $-24606.76 | -4.3% |
| **+10¢** | 67853 | 54189 | 13664 (292) | 3 | $-23126.96 | -5.4% |
| **+15¢** | 56802 | 42094 | 14708 (373) | 5 | $-20780.60 | -5.8% |
| **+20¢** | 50539 | 35081 | 15458 (457) | 6 | $-18615.10 | -5.9% |
| **+10¢ (15¢ stop)** | 110664 | 110354 | 310 (188) | 2 | $-40149.39 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 11:23 | +10 stop | BNB | UP | 0.48 | 0.61 | 0.95 |
| 12-19 11:23 | +10 | BNB | UP | 0.48 | 0.61 | 0.95 |
| 12-19 11:23 | +5 | BNB | UP | 0.48 | 0.56 | 0.44 |
| 12-19 11:22 | +5 | ETH | UP | 0.67 | open |  |
| 12-19 11:21 | +10 stop | BNB | UP | 0.62 | 0.72 | 0.68 |
| 12-19 11:21 | +10 stop | BTC | UP | 0.67 | 0.77 | 0.71 |
| 12-19 11:20 | +10 stop | BNB | DOWN | 0.64 | 0.41 | -2.64 |
| 12-19 11:20 | +10 stop | XRP | UP | 0.66 | 0.79 | 1.02 |
| 12-19 11:20 | +5 | XRP | UP | 0.68 | 0.79 | 0.82 |
| 12-19 11:19 | +10 stop | HYPE | UP | 0.61 | open |  |
| 12-19 11:19 | +10 | HYPE | UP | 0.61 | open |  |
| 12-19 11:19 | +5 | HYPE | UP | 0.61 | open |  |
| 12-19 11:19 | +10 stop | DOGE | UP | 0.70 | 0.87 | 1.47 |
| 12-19 11:18 | +10 stop | DOGE | UP | 0.70 | 0.53 | -2.03 |
| 12-19 11:18 | +10 | DOGE | UP | 0.70 | 0.87 | 1.47 |
| 12-19 11:17 | +5 | DOGE | UP | 0.70 | 0.87 | 1.43 |
| 12-19 11:17 | +10 stop | HYPE | UP | 0.58 | 0.69 | 0.77 |
| 12-19 11:17 | +20 | HYPE | UP | 0.58 | open |  |
| 12-19 11:17 | +15 | HYPE | UP | 0.58 | open |  |
| 12-19 11:17 | +10 | HYPE | UP | 0.58 | 0.69 | 0.77 |
| 12-19 11:17 | +5 | HYPE | UP | 0.58 | 0.69 | 0.77 |
| 12-19 11:16 | +10 stop | BTC | UP | 0.68 | 0.46 | -2.54 |
| 12-19 11:16 | +20 | BTC | UP | 0.68 | open |  |
| 12-19 11:16 | +15 | BTC | UP | 0.68 | open |  |
| 12-19 11:16 | +10 | BTC | UP | 0.68 | open |  |
| 12-19 11:16 | +5 | BTC | UP | 0.68 | 0.77 | 0.61 |
| 12-19 11:16 | +10 stop | ETH | UP | 0.65 | open |  |
| 12-19 11:16 | +20 | ETH | UP | 0.64 | open |  |
| 12-19 11:16 | +15 | ETH | UP | 0.64 | open |  |
| 12-19 11:16 | +10 | ETH | UP | 0.64 | open |  |
| 12-19 11:16 | +5 | ETH | UP | 0.64 | 0.69 | 0.18 |
| 12-19 11:16 | +10 stop | NEAR | UP | 0.71 | 0.83 | 0.96 |
| 12-19 11:16 | +20 | NEAR | UP | 0.71 | open |  |
| 12-19 11:16 | +15 | NEAR | UP | 0.71 | 0.88 | 1.48 |
| 12-19 11:16 | +10 | NEAR | UP | 0.71 | 0.83 | 0.96 |
| 12-19 11:16 | +5 | NEAR | UP | 0.71 | 0.79 | 0.54 |
| 12-19 11:16 | +10 stop | XRP | UP | 0.70 | 0.55 | -1.83 |
| 12-19 11:16 | +20 | XRP | UP | 0.70 | open |  |
| 12-19 11:16 | +15 | XRP | UP | 0.70 | open |  |
| 12-19 11:16 | +10 | XRP | UP | 0.70 | 0.81 | 0.84 |
