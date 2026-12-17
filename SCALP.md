# Range-Scalp Bot

*Updated Thu Dec 17 03:35 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88024 | 76757 | 11267 (224) | 3 | $-23850.14 | -4.3% |
| **+10¢** | 65335 | 52170 | 13165 (279) | 5 | $-22372.46 | -5.4% |
| **+15¢** | 54684 | 40513 | 14171 (353) | 5 | $-20172.15 | -5.9% |
| **+20¢** | 48663 | 33757 | 14906 (433) | 7 | $-18218.01 | -6.0% |
| **+10¢ (15¢ stop)** | 106568 | 106268 | 300 (182) | 5 | $-38785.79 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 03:34 | +5 | ETH | UP | 0.61 | 0.70 | 0.58 |
| 12-17 03:34 | +10 stop | HYPE | DOWN | 0.65 | open |  |
| 12-17 03:34 | +10 | HYPE | DOWN | 0.65 | open |  |
| 12-17 03:34 | +10 stop | BNB | DOWN | 0.60 | open |  |
| 12-17 03:34 | +15 | BNB | DOWN | 0.60 | open |  |
| 12-17 03:34 | +10 | BNB | DOWN | 0.60 | open |  |
| 12-17 03:34 | +5 | BNB | DOWN | 0.61 | open |  |
| 12-17 03:33 | +5 | SOL | UP | 0.62 | 0.71 | 0.54 |
| 12-17 03:33 | +5 | HYPE | DOWN | 0.67 | 0.72 | 0.19 |
| 12-17 03:32 | +5 | SOL | UP | 0.57 | 0.64 | 0.35 |
| 12-17 03:32 | +5 | ZEC | DOWN | 0.71 | open |  |
| 12-17 03:32 | +5 | BNB | DOWN | 0.66 | 0.72 | 0.29 |
| 12-17 03:31 | +10 stop | ZEC | DOWN | 0.59 | open |  |
| 12-17 03:31 | +20 | ZEC | DOWN | 0.59 | open |  |
| 12-17 03:31 | +15 | ZEC | DOWN | 0.59 | open |  |
| 12-17 03:31 | +10 | ZEC | DOWN | 0.59 | open |  |
| 12-17 03:31 | +5 | ZEC | DOWN | 0.59 | 0.65 | 0.27 |
| 12-17 03:31 | +10 stop | BNB | DOWN | 0.60 | 0.72 | 0.88 |
| 12-17 03:31 | +20 | BNB | DOWN | 0.60 | open |  |
| 12-17 03:31 | +15 | BNB | DOWN | 0.60 | 0.76 | 1.30 |
| 12-17 03:31 | +10 | BNB | DOWN | 0.60 | 0.72 | 0.88 |
| 12-17 03:31 | +5 | BNB | DOWN | 0.60 | 0.67 | 0.37 |
| 12-17 03:31 | +10 stop | SOL | UP | 0.61 | 0.71 | 0.68 |
| 12-17 03:31 | +20 | SOL | UP | 0.61 | 0.83 | 1.93 |
| 12-17 03:31 | +15 | SOL | UP | 0.61 | 0.76 | 1.20 |
| 12-17 03:31 | +10 | SOL | UP | 0.61 | 0.71 | 0.68 |
| 12-17 03:31 | +5 | SOL | UP | 0.61 | 0.66 | 0.17 |
| 12-17 03:31 | +10 stop | HYPE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-17 03:31 | +20 | HYPE | DOWN | 0.58 | open |  |
| 12-17 03:31 | +15 | HYPE | DOWN | 0.58 | open |  |
| 12-17 03:31 | +10 | HYPE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-17 03:31 | +5 | HYPE | DOWN | 0.58 | 0.65 | 0.36 |
| 12-17 03:31 | +10 stop | NEAR | UP | 0.68 | 0.78 | 0.71 |
| 12-17 03:31 | +20 | NEAR | UP | 0.67 | open |  |
| 12-17 03:31 | +15 | NEAR | UP | 0.67 | 0.82 | 1.23 |
| 12-17 03:31 | +10 | NEAR | UP | 0.67 | 0.78 | 0.81 |
| 12-17 03:31 | +5 | NEAR | UP | 0.67 | 0.73 | 0.30 |
| 12-17 03:31 | +10 stop | BTC | UP | 0.64 | 0.79 | 1.21 |
| 12-17 03:31 | +20 | BTC | UP | 0.64 | open |  |
| 12-17 03:31 | +15 | BTC | UP | 0.64 | 0.79 | 1.21 |
