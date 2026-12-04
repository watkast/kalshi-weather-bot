# Range-Scalp Bot

*Updated Fri Dec 04 21:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78905 | 68834 | 10071 (177) | 4 | $-21353.49 | -4.3% |
| **+10¢** | 58685 | 46899 | 11786 (223) | 4 | $-20153.66 | -5.5% |
| **+15¢** | 49161 | 36473 | 12688 (284) | 4 | $-18101.01 | -5.9% |
| **+20¢** | 43749 | 30394 | 13355 (357) | 6 | $-16406.09 | -6.0% |
| **+10¢ (15¢ stop)** | 95991 | 95755 | 236 (139) | 0 | $-35659.46 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 21:34 | +10 stop | SOL | UP | 0.68 | 0.82 | 1.13 |
| 12-04 21:34 | +10 stop | ETH | UP | 0.68 | 0.83 | 1.24 |
| 12-04 21:34 | +10 stop | BTC | UP | 0.70 | 0.83 | 1.05 |
| 12-04 21:32 | +10 stop | NEAR | UP | 0.66 | 0.76 | 0.71 |
| 12-04 21:32 | +10 | NEAR | UP | 0.66 | 0.76 | 0.71 |
| 12-04 21:32 | +5 | NEAR | UP | 0.66 | 0.76 | 0.71 |
| 12-04 21:32 | +10 stop | BNB | UP | 0.52 | 0.68 | 1.30 |
| 12-04 21:32 | +10 stop | SOL | UP | 0.51 | 0.62 | 0.75 |
| 12-04 21:32 | +5 | XRP | UP | 0.63 | 0.70 | 0.40 |
| 12-04 21:32 | +10 stop | HYPE | UP | 0.65 | 0.76 | 0.81 |
| 12-04 21:32 | +20 | HYPE | UP | 0.65 | open |  |
| 12-04 21:32 | +15 | HYPE | UP | 0.65 | 0.81 | 1.33 |
| 12-04 21:32 | +10 | HYPE | UP | 0.64 | 0.76 | 0.91 |
| 12-04 21:32 | +5 | HYPE | UP | 0.64 | 0.69 | 0.19 |
| 12-04 21:32 | +10 stop | XRP | UP | 0.63 | 0.73 | 0.69 |
| 12-04 21:32 | +20 | XRP | UP | 0.63 | 0.87 | 2.15 |
| 12-04 21:32 | +15 | XRP | UP | 0.63 | 0.87 | 2.15 |
| 12-04 21:32 | +10 | XRP | UP | 0.63 | 0.73 | 0.69 |
| 12-04 21:32 | +5 | XRP | UP | 0.63 | 0.68 | 0.17 |
| 12-04 21:32 | +10 stop | DOGE | UP | 0.67 | 0.83 | 1.34 |
| 12-04 21:32 | +20 | DOGE | UP | 0.67 | open |  |
| 12-04 21:32 | +15 | DOGE | UP | 0.67 | 0.83 | 1.34 |
| 12-04 21:32 | +10 | DOGE | UP | 0.67 | 0.83 | 1.34 |
| 12-04 21:32 | +5 | DOGE | UP | 0.67 | 0.73 | 0.32 |
| 12-04 21:31 | +10 stop | NEAR | UP | 0.63 | 0.73 | 0.69 |
| 12-04 21:31 | +20 | NEAR | UP | 0.63 | 0.85 | 1.94 |
| 12-04 21:31 | +15 | NEAR | UP | 0.63 | 0.78 | 1.20 |
| 12-04 21:31 | +10 | NEAR | UP | 0.63 | 0.73 | 0.69 |
| 12-04 21:31 | +5 | NEAR | UP | 0.64 | 0.73 | 0.59 |
| 12-04 21:31 | +10 stop | ZEC | UP | 0.64 | 0.75 | 0.79 |
| 12-04 21:31 | +20 | ZEC | UP | 0.64 | 0.84 | 1.73 |
| 12-04 21:31 | +15 | ZEC | UP | 0.64 | 0.84 | 1.73 |
| 12-04 21:31 | +10 | ZEC | UP | 0.64 | 0.75 | 0.79 |
| 12-04 21:31 | +5 | ZEC | UP | 0.64 | 0.70 | 0.28 |
| 12-04 21:31 | +10 stop | BNB | DOWN | 0.59 | 0.36 | -2.64 |
| 12-04 21:31 | +20 | BNB | DOWN | 0.59 | open |  |
| 12-04 21:31 | +15 | BNB | DOWN | 0.59 | open |  |
| 12-04 21:31 | +10 | BNB | DOWN | 0.59 | open |  |
| 12-04 21:31 | +5 | BNB | DOWN | 0.59 | open |  |
| 12-04 21:31 | +10 stop | SOL | DOWN | 0.54 | 0.36 | -2.15 |
