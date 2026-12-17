# Range-Scalp Bot

*Updated Thu Dec 17 00:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87816 | 76569 | 11247 (224) | 1 | $-23834.91 | -4.3% |
| **+10¢** | 65178 | 52036 | 13142 (279) | 1 | $-22382.32 | -5.5% |
| **+15¢** | 54556 | 40410 | 14146 (353) | 1 | $-20188.47 | -5.9% |
| **+20¢** | 48553 | 33672 | 14881 (433) | 2 | $-18250.03 | -6.0% |
| **+10¢ (15¢ stop)** | 106344 | 106044 | 300 (182) | 0 | $-38795.18 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 00:29 | +10 stop | XRP | UP | 0.03 | 0.58 | 5.33 |
| 12-17 00:29 | +15 | XRP | UP | 0.03 | 0.58 | 5.33 |
| 12-17 00:29 | +10 | XRP | UP | 0.03 | 0.58 | 5.33 |
| 12-17 00:29 | +5 | XRP | UP | 0.03 | 0.58 | 5.33 |
| 12-17 00:24 | +10 stop | NEAR | DOWN | 0.65 | 0.83 | 1.54 |
| 12-17 00:23 | +10 stop | NEAR | UP | 0.57 | 0.40 | -2.05 |
| 12-17 00:21 | +20 | NEAR | UP | 0.61 | open |  |
| 12-17 00:21 | +10 stop | ETH | UP | 0.51 | 0.65 | 1.06 |
| 12-17 00:21 | +5 | ETH | UP | 0.54 | 0.65 | 0.76 |
| 12-17 00:21 | +15 | NEAR | UP | 0.66 | open |  |
| 12-17 00:21 | +10 stop | NEAR | UP | 0.67 | 0.49 | -2.09 |
| 12-17 00:21 | +10 | NEAR | UP | 0.67 | open |  |
| 12-17 00:21 | +5 | NEAR | UP | 0.67 | open |  |
| 12-17 00:21 | +10 stop | BNB | DOWN | 0.61 | 0.78 | 1.40 |
| 12-17 00:21 | +5 | BNB | DOWN | 0.61 | 0.78 | 1.40 |
| 12-17 00:21 | +10 stop | SOL | DOWN | 0.57 | 0.70 | 0.97 |
| 12-17 00:21 | +15 | SOL | DOWN | 0.57 | 0.73 | 1.28 |
| 12-17 00:21 | +10 | SOL | DOWN | 0.57 | 0.70 | 0.97 |
| 12-17 00:21 | +5 | SOL | DOWN | 0.57 | 0.63 | 0.25 |
| 12-17 00:21 | +10 stop | ETH | DOWN | 0.55 | 0.39 | -1.95 |
| 12-17 00:21 | +20 | ETH | DOWN | 0.55 | 0.75 | 1.68 |
| 12-17 00:21 | +15 | ETH | DOWN | 0.55 | 0.73 | 1.48 |
| 12-17 00:21 | +10 | ETH | DOWN | 0.55 | 0.73 | 1.48 |
| 12-17 00:21 | +5 | ETH | DOWN | 0.55 | 0.60 | 0.15 |
| 12-17 00:20 | +10 stop | NEAR | DOWN | 0.48 | 0.58 | 0.65 |
| 12-17 00:20 | +10 | NEAR | DOWN | 0.48 | 0.58 | 0.65 |
| 12-17 00:20 | +5 | NEAR | DOWN | 0.48 | 0.58 | 0.65 |
| 12-17 00:19 | +10 stop | NEAR | UP | 0.45 | 0.58 | 0.95 |
| 12-17 00:19 | +20 | NEAR | UP | 0.44 | 0.64 | 1.65 |
| 12-17 00:19 | +15 | NEAR | UP | 0.45 | 0.61 | 1.25 |
| 12-17 00:19 | +10 | NEAR | UP | 0.45 | 0.58 | 0.94 |
| 12-17 00:19 | +5 | NEAR | UP | 0.45 | 0.58 | 0.94 |
| 12-17 00:19 | +5 | ETH | DOWN | 0.71 | 0.78 | 0.42 |
| 12-17 00:19 | +10 stop | XRP | DOWN | 0.65 | 0.79 | 1.12 |
| 12-17 00:18 | +5 | SOL | DOWN | 0.69 | 0.77 | 0.52 |
| 12-17 00:18 | +5 | DOGE | DOWN | 0.59 | 0.68 | 0.58 |
| 12-17 00:18 | +5 | XRP | DOWN | 0.65 | 0.74 | 0.60 |
| 12-17 00:18 | +15 | ZEC | DOWN | 0.70 | 0.96 | 2.44 |
| 12-17 00:17 | +10 stop | ETH | DOWN | 0.62 | 0.78 | 1.30 |
| 12-17 00:17 | +20 | ETH | DOWN | 0.62 | 0.82 | 1.72 |
