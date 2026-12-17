# Range-Scalp Bot

*Updated Thu Dec 17 03:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88033 | 76766 | 11267 (224) | 0 | $-23841.47 | -4.3% |
| **+10¢** | 65343 | 52178 | 13165 (279) | 0 | $-22362.64 | -5.4% |
| **+15¢** | 54692 | 40521 | 14171 (353) | 0 | $-20159.36 | -5.9% |
| **+20¢** | 48672 | 33766 | 14906 (433) | 1 | $-18200.00 | -6.0% |
| **+10¢ (15¢ stop)** | 106579 | 106279 | 300 (182) | 0 | $-38798.52 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 03:42 | +10 stop | ZEC | UP | 0.49 | 0.24 | -2.81 |
| 12-17 03:41 | +10 stop | HYPE | DOWN | 0.70 | 0.48 | -2.53 |
| 12-17 03:41 | +20 | HYPE | DOWN | 0.69 | 0.95 | 2.38 |
| 12-17 03:41 | +15 | HYPE | DOWN | 0.69 | 0.87 | 1.57 |
| 12-17 03:41 | +10 | HYPE | DOWN | 0.69 | 0.87 | 1.57 |
| 12-17 03:41 | +5 | HYPE | DOWN | 0.69 | 0.87 | 1.57 |
| 12-17 03:41 | +10 stop | ZEC | DOWN | 0.66 | 0.40 | -2.93 |
| 12-17 03:41 | +20 | ZEC | DOWN | 0.67 | 0.87 | 1.76 |
| 12-17 03:41 | +15 | ZEC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-17 03:41 | +10 | ZEC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-17 03:41 | +5 | ZEC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-17 03:40 | +10 stop | BNB | DOWN | 0.39 | 0.56 | 1.35 |
| 12-17 03:40 | +20 | BNB | DOWN | 0.39 | open |  |
| 12-17 03:40 | +15 | BNB | DOWN | 0.39 | 0.56 | 1.35 |
| 12-17 03:40 | +10 | BNB | DOWN | 0.39 | 0.56 | 1.35 |
| 12-17 03:40 | +5 | BNB | DOWN | 0.39 | 0.56 | 1.35 |
| 12-17 03:38 | +10 stop | ETH | UP | 0.70 | 0.84 | 1.15 |
| 12-17 03:38 | +5 | ETH | UP | 0.70 | 0.84 | 1.15 |
| 12-17 03:37 | +10 stop | HYPE | UP | 0.48 | 0.30 | -2.13 |
| 12-17 03:35 | +5 | ETH | UP | 0.58 | 0.65 | 0.36 |
| 12-17 03:35 | +5 | HYPE | DOWN | 0.69 | 0.85 | 1.36 |
| 12-17 03:34 | +5 | ETH | UP | 0.61 | 0.70 | 0.58 |
| 12-17 03:34 | +10 stop | HYPE | DOWN | 0.65 | 0.41 | -2.73 |
| 12-17 03:34 | +10 | HYPE | DOWN | 0.65 | 0.85 | 1.75 |
| 12-17 03:34 | +10 stop | BNB | DOWN | 0.60 | 0.71 | 0.78 |
| 12-17 03:34 | +15 | BNB | DOWN | 0.60 | 0.77 | 1.40 |
| 12-17 03:34 | +10 | BNB | DOWN | 0.60 | 0.71 | 0.78 |
| 12-17 03:34 | +5 | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-17 03:33 | +5 | SOL | UP | 0.62 | 0.71 | 0.54 |
| 12-17 03:33 | +5 | HYPE | DOWN | 0.67 | 0.72 | 0.19 |
| 12-17 03:32 | +5 | SOL | UP | 0.57 | 0.64 | 0.35 |
| 12-17 03:32 | +5 | ZEC | DOWN | 0.71 | 0.76 | 0.22 |
| 12-17 03:32 | +5 | BNB | DOWN | 0.66 | 0.72 | 0.29 |
| 12-17 03:31 | +10 stop | ZEC | DOWN | 0.59 | 0.44 | -1.85 |
| 12-17 03:31 | +20 | ZEC | DOWN | 0.59 | 0.83 | 2.13 |
| 12-17 03:31 | +15 | ZEC | DOWN | 0.59 | 0.76 | 1.40 |
| 12-17 03:31 | +10 | ZEC | DOWN | 0.59 | 0.76 | 1.40 |
| 12-17 03:31 | +5 | ZEC | DOWN | 0.59 | 0.65 | 0.27 |
| 12-17 03:31 | +10 stop | BNB | DOWN | 0.60 | 0.72 | 0.88 |
| 12-17 03:31 | +20 | BNB | DOWN | 0.60 | 0.82 | 1.92 |
