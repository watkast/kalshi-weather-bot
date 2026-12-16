# Range-Scalp Bot

*Updated Wed Dec 16 19:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87579 | 76363 | 11216 (224) | 1 | $-23767.51 | -4.3% |
| **+10¢** | 65007 | 51897 | 13110 (279) | 1 | $-22344.26 | -5.5% |
| **+15¢** | 54410 | 40296 | 14114 (353) | 1 | $-20181.62 | -5.9% |
| **+20¢** | 48428 | 33580 | 14848 (433) | 1 | $-18239.05 | -6.0% |
| **+10¢ (15¢ stop)** | 106072 | 105772 | 300 (182) | 0 | $-38770.06 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 19:28 | +5 | BNB | UP | 0.67 | no | -6.86 |
| 12-16 19:28 | +10 stop | BTC | UP | 0.65 | 0.32 | -3.62 |
| 12-16 19:28 | +5 | BTC | UP | 0.65 | 0.70 | 0.19 |
| 12-16 19:28 | +10 stop | BNB | UP | 0.67 | 0.45 | -2.54 |
| 12-16 19:28 | +10 | BNB | UP | 0.70 | no | -7.15 |
| 12-16 19:27 | +10 stop | ETH | DOWN | 0.68 | 0.25 | -4.60 |
| 12-16 19:26 | +10 stop | NEAR | UP | 0.67 | 0.39 | -3.13 |
| 12-16 19:26 | +10 stop | BNB | UP | 0.56 | 0.26 | -3.27 |
| 12-16 19:26 | +5 | BNB | UP | 0.56 | 0.67 | 0.76 |
| 12-16 19:25 | +5 | BNB | DOWN | 0.41 | 0.57 | 1.25 |
| 12-16 19:25 | +10 stop | BNB | DOWN | 0.45 | 0.57 | 0.84 |
| 12-16 19:25 | +10 stop | BTC | DOWN | 0.68 | 0.42 | -2.94 |
| 12-16 19:24 | +10 | NEAR | UP | 0.57 | 0.70 | 0.97 |
| 12-16 19:23 | +10 stop | NEAR | UP | 0.68 | 0.46 | -2.53 |
| 12-16 19:23 | +5 | NEAR | UP | 0.68 | 0.74 | 0.30 |
| 12-16 19:23 | +10 stop | HYPE | UP | 0.54 | 0.67 | 0.96 |
| 12-16 19:23 | +10 stop | ETH | UP | 0.60 | 0.44 | -1.95 |
| 12-16 19:23 | +10 stop | BNB | UP | 0.63 | 0.48 | -1.85 |
| 12-16 19:22 | +10 stop | ETH | DOWN | 0.64 | 0.40 | -2.74 |
| 12-16 19:22 | +20 | ETH | DOWN | 0.64 | open |  |
| 12-16 19:22 | +15 | ETH | DOWN | 0.64 | open |  |
| 12-16 19:22 | +10 | ETH | DOWN | 0.65 | open |  |
| 12-16 19:22 | +5 | ETH | DOWN | 0.65 | open |  |
| 12-16 19:22 | +10 stop | HYPE | DOWN | 0.57 | 0.40 | -2.05 |
| 12-16 19:22 | +20 | HYPE | DOWN | 0.57 | yes | -5.88 |
| 12-16 19:22 | +15 | HYPE | DOWN | 0.57 | yes | -5.88 |
| 12-16 19:22 | +10 | HYPE | DOWN | 0.57 | yes | -5.88 |
| 12-16 19:22 | +5 | HYPE | DOWN | 0.57 | yes | -5.88 |
| 12-16 19:22 | +10 stop | BNB | DOWN | 0.60 | 0.34 | -2.93 |
| 12-16 19:22 | +10 | BNB | DOWN | 0.60 | 0.73 | 0.99 |
| 12-16 19:22 | +5 | BNB | DOWN | 0.60 | 0.65 | 0.17 |
| 12-16 19:22 | +10 stop | NEAR | DOWN | 0.64 | 0.36 | -3.14 |
| 12-16 19:22 | +10 stop | BTC | DOWN | 0.70 | 0.48 | -2.53 |
| 12-16 19:22 | +15 | BTC | DOWN | 0.70 | no | 2.85 |
| 12-16 19:22 | +10 | BTC | DOWN | 0.70 | no | 2.85 |
| 12-16 19:22 | +5 | BTC | DOWN | 0.70 | 0.77 | 0.42 |
| 12-16 19:21 | +10 stop | ZEC | UP | 0.68 | 0.78 | 0.71 |
| 12-16 19:21 | +15 | ZEC | UP | 0.67 | 0.88 | 1.87 |
| 12-16 19:21 | +10 | ZEC | UP | 0.67 | 0.78 | 0.82 |
| 12-16 19:21 | +5 | ZEC | UP | 0.67 | 0.78 | 0.82 |
