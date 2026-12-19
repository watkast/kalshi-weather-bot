# Range-Scalp Bot

*Updated Sat Dec 19 20:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92094 | 80325 | 11769 (237) | 3 | $-24815.38 | -4.3% |
| **+10¢** | 68280 | 54514 | 13766 (294) | 5 | $-23397.97 | -5.5% |
| **+15¢** | 57159 | 42343 | 14816 (375) | 6 | $-21031.60 | -5.9% |
| **+20¢** | 50859 | 35280 | 15579 (459) | 7 | $-18937.96 | -5.9% |
| **+10¢ (15¢ stop)** | 111358 | 111039 | 319 (192) | 3 | $-40358.43 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 20:36 | +10 stop | ZEC | DOWN | 0.69 | open |  |
| 12-19 20:35 | +10 stop | XRP | DOWN | 0.59 | 0.34 | -2.83 |
| 12-19 20:35 | +10 stop | DOGE | DOWN | 0.58 | open |  |
| 12-19 20:35 | +10 stop | NEAR | DOWN | 0.58 | 0.81 | 2.01 |
| 12-19 20:35 | +10 stop | SOL | UP | 0.69 | open |  |
| 12-19 20:35 | +15 | SOL | UP | 0.70 | open |  |
| 12-19 20:35 | +10 | SOL | UP | 0.70 | open |  |
| 12-19 20:35 | +5 | SOL | UP | 0.70 | 0.76 | 0.32 |
| 12-19 20:35 | +5 | NEAR | DOWN | 0.59 | 0.81 | 1.92 |
| 12-19 20:35 | +5 | NEAR | UP | 0.64 | 0.69 | 0.18 |
| 12-19 20:34 | +10 stop | ZEC | DOWN | 0.61 | 0.71 | 0.68 |
| 12-19 20:34 | +5 | BTC | UP | 0.67 | 0.72 | 0.19 |
| 12-19 20:34 | +10 stop | BTC | UP | 0.66 | 0.79 | 1.02 |
| 12-19 20:34 | +15 | BTC | UP | 0.66 | open |  |
| 12-19 20:34 | +10 | BTC | UP | 0.65 | 0.75 | 0.70 |
| 12-19 20:34 | +5 | BTC | UP | 0.64 | 0.69 | 0.18 |
| 12-19 20:33 | +10 stop | BNB | UP | 0.63 | 0.74 | 0.75 |
| 12-19 20:33 | +10 | BNB | UP | 0.63 | 0.74 | 0.75 |
| 12-19 20:33 | +5 | BNB | UP | 0.63 | 0.74 | 0.75 |
| 12-19 20:33 | +5 | HYPE | UP | 0.57 | 0.67 | 0.66 |
| 12-19 20:33 | +5 | XRP | UP | 0.64 | open |  |
| 12-19 20:33 | +10 stop | ETH | UP | 0.56 | 0.72 | 1.27 |
| 12-19 20:33 | +5 | ETH | UP | 0.56 | 0.72 | 1.27 |
| 12-19 20:33 | +10 stop | DOGE | UP | 0.65 | 0.48 | -2.04 |
| 12-19 20:33 | +20 | DOGE | UP | 0.66 | open |  |
| 12-19 20:33 | +15 | DOGE | UP | 0.66 | open |  |
| 12-19 20:33 | +10 | DOGE | UP | 0.65 | open |  |
| 12-19 20:33 | +5 | DOGE | UP | 0.65 | open |  |
| 12-19 20:32 | +5 | XRP | UP | 0.64 | 0.69 | 0.18 |
| 12-19 20:32 | +5 | SOL | UP | 0.69 | 0.79 | 0.73 |
| 12-19 20:31 | +10 stop | HYPE | UP | 0.51 | 0.67 | 1.26 |
| 12-19 20:31 | +20 | HYPE | UP | 0.51 | open |  |
| 12-19 20:31 | +15 | HYPE | UP | 0.51 | 0.67 | 1.26 |
| 12-19 20:31 | +10 | HYPE | UP | 0.51 | 0.67 | 1.26 |
| 12-19 20:31 | +5 | HYPE | UP | 0.51 | 0.60 | 0.55 |
| 12-19 20:31 | +10 stop | ETH | UP | 0.54 | 0.65 | 0.75 |
| 12-19 20:31 | +20 | ETH | UP | 0.54 | open |  |
| 12-19 20:31 | +15 | ETH | UP | 0.54 | 0.72 | 1.47 |
| 12-19 20:31 | +10 | ETH | UP | 0.58 | 0.72 | 1.07 |
| 12-19 20:31 | +5 | ETH | UP | 0.58 | 0.65 | 0.36 |
