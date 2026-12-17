# Range-Scalp Bot

*Updated Thu Dec 17 03:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88007 | 76741 | 11266 (224) | 2 | $-23852.89 | -4.3% |
| **+10¢** | 65325 | 52161 | 13164 (279) | 2 | $-22377.66 | -5.5% |
| **+15¢** | 54676 | 40506 | 14170 (353) | 2 | $-20178.54 | -5.9% |
| **+20¢** | 48657 | 33752 | 14905 (433) | 3 | $-18223.52 | -6.0% |
| **+10¢ (15¢ stop)** | 106558 | 106258 | 300 (182) | 1 | $-38794.83 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 03:24 | +10 stop | HYPE | DOWN | 0.69 | open |  |
| 12-17 03:24 | +10 | HYPE | DOWN | 0.69 | open |  |
| 12-17 03:23 | +10 stop | HYPE | UP | 0.43 | 0.55 | 0.84 |
| 12-17 03:23 | +10 | HYPE | UP | 0.43 | 0.55 | 0.84 |
| 12-17 03:23 | +10 stop | DOGE | DOWN | 0.62 | 0.77 | 1.20 |
| 12-17 03:23 | +20 | DOGE | DOWN | 0.62 | open |  |
| 12-17 03:23 | +15 | DOGE | DOWN | 0.62 | 0.77 | 1.20 |
| 12-17 03:23 | +10 | DOGE | DOWN | 0.62 | 0.77 | 1.20 |
| 12-17 03:23 | +5 | DOGE | DOWN | 0.62 | 0.71 | 0.58 |
| 12-17 03:22 | +10 stop | NEAR | UP | 0.67 | 0.85 | 1.55 |
| 12-17 03:21 | +5 | HYPE | DOWN | 0.68 | open |  |
| 12-17 03:21 | +10 stop | HYPE | DOWN | 0.60 | 0.70 | 0.69 |
| 12-17 03:21 | +15 | HYPE | DOWN | 0.60 | open |  |
| 12-17 03:21 | +10 | HYPE | DOWN | 0.60 | 0.70 | 0.69 |
| 12-17 03:21 | +5 | HYPE | DOWN | 0.60 | 0.67 | 0.38 |
| 12-17 03:20 | +10 stop | NEAR | UP | 0.68 | 0.80 | 0.92 |
| 12-17 03:19 | +10 stop | NEAR | UP | 0.48 | 0.61 | 0.95 |
| 12-17 03:17 | +10 stop | NEAR | UP | 0.48 | 0.64 | 1.25 |
| 12-17 03:16 | +10 stop | HYPE | DOWN | 0.61 | 0.73 | 0.89 |
| 12-17 03:16 | +20 | HYPE | DOWN | 0.61 | open |  |
| 12-17 03:16 | +15 | HYPE | DOWN | 0.61 | 0.76 | 1.20 |
| 12-17 03:16 | +10 | HYPE | DOWN | 0.60 | 0.73 | 0.99 |
| 12-17 03:16 | +5 | HYPE | DOWN | 0.60 | 0.73 | 0.99 |
| 12-17 03:15 | +10 stop | SOL | DOWN | 0.68 | 0.79 | 0.82 |
| 12-17 03:15 | +20 | SOL | DOWN | 0.68 | 0.91 | 2.09 |
| 12-17 03:15 | +15 | SOL | DOWN | 0.68 | 0.83 | 1.24 |
| 12-17 03:15 | +10 | SOL | DOWN | 0.68 | 0.79 | 0.82 |
| 12-17 03:15 | +5 | SOL | DOWN | 0.67 | 0.73 | 0.30 |
| 12-17 03:15 | +10 stop | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-17 03:15 | +20 | DOGE | DOWN | 0.64 | 0.86 | 1.94 |
| 12-17 03:15 | +15 | DOGE | DOWN | 0.64 | 0.79 | 1.21 |
| 12-17 03:15 | +10 | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-17 03:15 | +5 | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-17 03:15 | +10 stop | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-17 03:15 | +20 | BTC | DOWN | 0.64 | 0.85 | 1.84 |
| 12-17 03:15 | +15 | BTC | DOWN | 0.64 | 0.85 | 1.84 |
| 12-17 03:15 | +10 | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-17 03:15 | +5 | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-17 03:15 | +10 stop | NEAR | DOWN | 0.56 | 0.40 | -1.95 |
| 12-17 03:15 | +20 | NEAR | DOWN | 0.56 | open |  |
