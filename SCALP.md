# Range-Scalp Bot

*Updated Thu Dec 17 02:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87966 | 76704 | 11262 (224) | 2 | $-23846.97 | -4.3% |
| **+10¢** | 65289 | 52131 | 13158 (279) | 3 | $-22370.45 | -5.5% |
| **+15¢** | 54646 | 40483 | 14163 (353) | 3 | $-20170.71 | -5.9% |
| **+20¢** | 48632 | 33734 | 14898 (433) | 3 | $-18217.33 | -6.0% |
| **+10¢ (15¢ stop)** | 106514 | 106214 | 300 (182) | 0 | $-38809.77 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 02:42 | +10 stop | DOGE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-17 02:41 | +10 stop | DOGE | UP | 0.55 | 0.38 | -2.05 |
| 12-17 02:40 | +10 stop | NEAR | UP | 0.69 | 0.54 | -1.83 |
| 12-17 02:38 | +5 | HYPE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-17 02:36 | +10 stop | HYPE | DOWN | 0.69 | 0.82 | 1.05 |
| 12-17 02:36 | +20 | HYPE | DOWN | 0.69 | 0.94 | 2.29 |
| 12-17 02:36 | +15 | HYPE | DOWN | 0.69 | 0.85 | 1.37 |
| 12-17 02:36 | +10 | HYPE | DOWN | 0.69 | 0.82 | 1.05 |
| 12-17 02:36 | +5 | HYPE | DOWN | 0.69 | 0.75 | 0.31 |
| 12-17 02:36 | +10 stop | NEAR | DOWN | 0.67 | 0.46 | -2.44 |
| 12-17 02:36 | +10 | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-17 02:36 | +5 | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-17 02:35 | +10 stop | BTC | UP | 0.67 | 0.79 | 0.92 |
| 12-17 02:34 | +10 stop | XRP | UP | 0.60 | 0.73 | 0.99 |
| 12-17 02:34 | +10 stop | ETH | DOWN | 0.51 | 0.30 | -2.43 |
| 12-17 02:34 | +10 stop | BTC | DOWN | 0.60 | 0.40 | -2.34 |
| 12-17 02:34 | +10 stop | SOL | UP | 0.58 | 0.68 | 0.66 |
| 12-17 02:34 | +10 | SOL | UP | 0.58 | 0.68 | 0.66 |
| 12-17 02:34 | +5 | SOL | UP | 0.58 | 0.63 | 0.15 |
| 12-17 02:34 | +10 stop | DOGE | DOWN | 0.67 | 0.43 | -2.73 |
| 12-17 02:34 | +5 | ZEC | UP | 0.63 | 0.69 | 0.28 |
| 12-17 02:34 | +10 stop | BNB | UP | 0.56 | 0.70 | 1.07 |
| 12-17 02:34 | +15 | BNB | UP | 0.56 | 0.73 | 1.38 |
| 12-17 02:34 | +10 | BNB | UP | 0.56 | 0.70 | 1.07 |
| 12-17 02:34 | +5 | BNB | UP | 0.57 | 0.64 | 0.36 |
| 12-17 02:33 | +15 | XRP | UP | 0.55 | 0.73 | 1.48 |
| 12-17 02:33 | +5 | XRP | UP | 0.55 | 0.61 | 0.25 |
| 12-17 02:33 | +10 stop | SOL | UP | 0.54 | 0.64 | 0.65 |
| 12-17 02:33 | +10 | SOL | UP | 0.54 | 0.64 | 0.65 |
| 12-17 02:33 | +5 | SOL | UP | 0.54 | 0.64 | 0.65 |
| 12-17 02:33 | +10 stop | NEAR | UP | 0.54 | 0.64 | 0.65 |
| 12-17 02:33 | +10 | NEAR | UP | 0.54 | 0.64 | 0.65 |
| 12-17 02:33 | +5 | NEAR | UP | 0.54 | 0.64 | 0.65 |
| 12-17 02:33 | +10 stop | ETH | UP | 0.62 | 0.45 | -2.05 |
| 12-17 02:33 | +10 stop | XRP | UP | 0.70 | 0.50 | -2.29 |
| 12-17 02:33 | +10 | XRP | UP | 0.67 | 0.82 | 1.23 |
| 12-17 02:32 | +10 stop | ETH | DOWN | 0.62 | 0.43 | -2.25 |
| 12-17 02:32 | +20 | ETH | DOWN | 0.62 | open |  |
| 12-17 02:32 | +15 | ETH | DOWN | 0.62 | open |  |
| 12-17 02:32 | +10 | ETH | DOWN | 0.62 | open |  |
