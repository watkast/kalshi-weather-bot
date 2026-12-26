# Range-Scalp Bot

*Updated Sat Dec 26 01:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100865 | 88021 | 12844 (263) | 4 | $-26876.97 | -4.2% |
| **+10¢** | 74593 | 59544 | 15049 (321) | 3 | $-25610.34 | -5.5% |
| **+15¢** | 62409 | 46238 | 16171 (405) | 5 | $-22855.04 | -5.8% |
| **+20¢** | 55508 | 38483 | 17025 (504) | 6 | $-20626.25 | -5.9% |
| **+10¢ (15¢ stop)** | 121454 | 121094 | 360 (214) | 0 | $-43362.27 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 01:55 | +10 stop | ETH | DOWN | 0.64 | 0.79 | 1.21 |
| 12-26 01:55 | +10 | ETH | DOWN | 0.64 | 0.79 | 1.21 |
| 12-26 01:55 | +5 | ETH | DOWN | 0.64 | 0.79 | 1.21 |
| 12-26 01:54 | +5 | ETH | DOWN | 0.71 | 0.78 | 0.42 |
| 12-26 01:54 | +15 | SOL | DOWN | 0.53 | open |  |
| 12-26 01:54 | +10 | SOL | DOWN | 0.52 | 0.67 | 1.16 |
| 12-26 01:54 | +10 stop | SOL | DOWN | 0.50 | 0.67 | 1.36 |
| 12-26 01:54 | +10 stop | XRP | DOWN | 0.60 | 0.38 | -2.54 |
| 12-26 01:52 | +10 stop | ETH | DOWN | 0.68 | 0.78 | 0.71 |
| 12-26 01:52 | +10 stop | HYPE | UP | 0.53 | 0.67 | 1.06 |
| 12-26 01:52 | +10 stop | BNB | DOWN | 0.62 | 0.73 | 0.79 |
| 12-26 01:51 | +10 | XRP | UP | 0.61 | open |  |
| 12-26 01:51 | +5 | XRP | UP | 0.61 | open |  |
| 12-26 01:50 | +10 stop | DOGE | DOWN | 0.55 | 0.66 | 0.76 |
| 12-26 01:50 | +10 stop | NEAR | DOWN | 0.63 | 0.78 | 1.20 |
| 12-26 01:50 | +10 | NEAR | DOWN | 0.63 | 0.78 | 1.20 |
| 12-26 01:50 | +5 | NEAR | DOWN | 0.63 | 0.72 | 0.58 |
| 12-26 01:49 | +10 stop | HYPE | DOWN | 0.64 | 0.49 | -1.85 |
| 12-26 01:49 | +10 stop | XRP | UP | 0.69 | 0.44 | -2.83 |
| 12-26 01:49 | +5 | XRP | UP | 0.69 | 0.78 | 0.62 |
| 12-26 01:49 | +10 stop | ETH | UP | 0.53 | 0.33 | -2.32 |
| 12-26 01:48 | +10 stop | DOGE | UP | 0.68 | 0.50 | -2.14 |
| 12-26 01:48 | +10 stop | SOL | UP | 0.68 | 0.49 | -2.24 |
| 12-26 01:48 | +5 | SOL | UP | 0.68 | open |  |
| 12-26 01:48 | +10 stop | BNB | UP | 0.62 | 0.41 | -2.44 |
| 12-26 01:48 | +10 stop | BTC | UP | 0.70 | 0.54 | -1.93 |
| 12-26 01:47 | +5 | SOL | UP | 0.60 | 0.66 | 0.27 |
| 12-26 01:47 | +10 stop | NEAR | UP | 0.57 | 0.38 | -2.25 |
| 12-26 01:47 | +10 stop | HYPE | UP | 0.70 | 0.43 | -3.03 |
| 12-26 01:47 | +20 | HYPE | UP | 0.70 | open |  |
| 12-26 01:47 | +15 | HYPE | UP | 0.70 | open |  |
| 12-26 01:47 | +10 | HYPE | UP | 0.70 | 0.82 | 0.94 |
| 12-26 01:47 | +5 | HYPE | UP | 0.70 | 0.82 | 0.94 |
| 12-26 01:47 | +10 stop | ZEC | UP | 0.65 | 0.76 | 0.81 |
| 12-26 01:47 | +5 | SOL | UP | 0.59 | 0.64 | 0.16 |
| 12-26 01:47 | +10 stop | XRP | UP | 0.61 | 0.71 | 0.68 |
| 12-26 01:47 | +20 | XRP | UP | 0.61 | open |  |
| 12-26 01:47 | +15 | XRP | UP | 0.64 | open |  |
| 12-26 01:47 | +10 | XRP | UP | 0.64 | 0.78 | 1.10 |
| 12-26 01:47 | +5 | XRP | UP | 0.65 | 0.70 | 0.19 |
