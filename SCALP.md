# Range-Scalp Bot

*Updated Sat Dec 12 02:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84777 | 73941 | 10836 (212) | 5 | $-22929.78 | -4.3% |
| **+10¢** | 62957 | 50276 | 12681 (265) | 4 | $-21636.34 | -5.5% |
| **+15¢** | 52696 | 39039 | 13657 (331) | 5 | $-19608.15 | -5.9% |
| **+20¢** | 46896 | 32535 | 14361 (408) | 5 | $-17679.80 | -6.0% |
| **+10¢ (15¢ stop)** | 102838 | 102555 | 283 (172) | 0 | $-37799.17 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 02:43 | +10 stop | BNB | UP | 0.63 | 0.79 | 1.31 |
| 12-12 02:42 | +10 stop | NEAR | UP | 0.56 | 0.68 | 0.91 |
| 12-12 02:42 | +5 | NEAR | UP | 0.56 | 0.68 | 0.86 |
| 12-12 02:42 | +10 stop | HYPE | UP | 0.66 | 0.94 | 2.64 |
| 12-12 02:42 | +10 | HYPE | UP | 0.66 | 0.94 | 2.64 |
| 12-12 02:42 | +5 | HYPE | UP | 0.67 | 0.94 | 2.54 |
| 12-12 02:41 | +10 stop | ETH | DOWN | 0.64 | 0.46 | -2.15 |
| 12-12 02:41 | +10 stop | XRP | UP | 0.55 | 0.65 | 0.66 |
| 12-12 02:41 | +10 stop | DOGE | UP | 0.53 | 0.68 | 1.16 |
| 12-12 02:41 | +10 stop | ZEC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-12 02:40 | +10 stop | NEAR | UP | 0.66 | 0.79 | 1.02 |
| 12-12 02:40 | +20 | NEAR | UP | 0.66 | open |  |
| 12-12 02:40 | +10 stop | DOGE | DOWN | 0.60 | 0.45 | -1.85 |
| 12-12 02:40 | +10 stop | ETH | DOWN | 0.69 | 0.54 | -1.83 |
| 12-12 02:40 | +20 | ETH | DOWN | 0.69 | open |  |
| 12-12 02:40 | +10 | ETH | DOWN | 0.71 | open |  |
| 12-12 02:40 | +5 | ETH | DOWN | 0.71 | open |  |
| 12-12 02:40 | +10 stop | XRP | DOWN | 0.59 | 0.40 | -2.24 |
| 12-12 02:40 | +10 | XRP | DOWN | 0.59 | open |  |
| 12-12 02:40 | +5 | XRP | DOWN | 0.59 | open |  |
| 12-12 02:40 | +15 | NEAR | UP | 0.70 | open |  |
| 12-12 02:40 | +10 | NEAR | UP | 0.70 | 0.83 | 1.05 |
| 12-12 02:40 | +5 | NEAR | UP | 0.70 | 0.79 | 0.63 |
| 12-12 02:40 | +10 stop | SOL | DOWN | 0.67 | 0.79 | 0.92 |
| 12-12 02:40 | +10 stop | HYPE | UP | 0.64 | 0.76 | 0.88 |
| 12-12 02:40 | +20 | HYPE | UP | 0.63 | 0.94 | 2.93 |
| 12-12 02:40 | +15 | HYPE | UP | 0.63 | 0.94 | 2.93 |
| 12-12 02:40 | +10 | HYPE | UP | 0.63 | 0.73 | 0.69 |
| 12-12 02:40 | +5 | HYPE | UP | 0.63 | 0.68 | 0.17 |
| 12-12 02:40 | +10 stop | XRP | UP | 0.46 | 0.59 | 0.95 |
| 12-12 02:40 | +20 | XRP | UP | 0.46 | 0.85 | 3.63 |
| 12-12 02:40 | +15 | XRP | UP | 0.46 | 0.65 | 1.56 |
| 12-12 02:40 | +10 | XRP | UP | 0.47 | 0.59 | 0.85 |
| 12-12 02:40 | +5 | XRP | UP | 0.46 | 0.59 | 0.95 |
| 12-12 02:40 | +10 stop | SOL | UP | 0.38 | 0.55 | 1.35 |
| 12-12 02:38 | +10 stop | ZEC | UP | 0.63 | 0.33 | -3.33 |
| 12-12 02:38 | +20 | BTC | DOWN | 0.64 | 0.86 | 1.94 |
| 12-12 02:38 | +15 | BTC | DOWN | 0.64 | 0.82 | 1.52 |
| 12-12 02:38 | +10 stop | DOGE | UP | 0.69 | 0.45 | -2.73 |
| 12-12 02:38 | +20 | DOGE | UP | 0.69 | 0.94 | 2.35 |
