# Range-Scalp Bot

*Updated Sat Nov 28 17:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 74791 | 65269 | 9522 (171) | 1 | $-19962.07 | -4.2% |
| **+10¢** | 55712 | 44589 | 11123 (217) | 1 | $-18588.20 | -5.3% |
| **+15¢** | 46644 | 34665 | 11979 (275) | 1 | $-16645.47 | -5.7% |
| **+20¢** | 41504 | 28891 | 12613 (343) | 1 | $-15044.38 | -5.8% |
| **+10¢ (15¢ stop)** | 91022 | 90802 | 220 (136) | 0 | $-33638.30 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-28 17:22 | +5 | BNB | UP | 0.70 | open |  |
| 11-28 17:21 | +10 stop | BNB | UP | 0.66 | 0.43 | -2.64 |
| 11-28 17:21 | +10 | BNB | UP | 0.66 | open |  |
| 11-28 17:21 | +5 | ETH | DOWN | 0.64 | 0.69 | 0.18 |
| 11-28 17:21 | +5 | ETH | DOWN | 0.54 | 0.66 | 0.86 |
| 11-28 17:21 | +5 | ZEC | DOWN | 0.58 | 0.69 | 0.77 |
| 11-28 17:20 | +10 stop | ZEC | DOWN | 0.70 | 0.85 | 1.29 |
| 11-28 17:19 | +5 | BTC | DOWN | 0.67 | 0.72 | 0.19 |
| 11-28 17:19 | +10 stop | DOGE | DOWN | 0.59 | 0.71 | 0.88 |
| 11-28 17:19 | +5 | BNB | UP | 0.61 | 0.67 | 0.24 |
| 11-28 17:18 | +10 stop | NEAR | DOWN | 0.68 | 0.78 | 0.72 |
| 11-28 17:17 | +5 | ETH | DOWN | 0.62 | 0.67 | 0.17 |
| 11-28 17:16 | +10 stop | BNB | UP | 0.56 | 0.66 | 0.66 |
| 11-28 17:16 | +20 | BNB | UP | 0.56 | open |  |
| 11-28 17:16 | +15 | BNB | UP | 0.56 | open |  |
| 11-28 17:16 | +10 | BNB | UP | 0.56 | 0.66 | 0.66 |
| 11-28 17:16 | +5 | BNB | UP | 0.56 | 0.61 | 0.15 |
| 11-28 17:16 | +10 stop | HYPE | DOWN | 0.62 | 0.72 | 0.68 |
| 11-28 17:16 | +20 | HYPE | DOWN | 0.62 | 0.86 | 2.14 |
| 11-28 17:16 | +15 | HYPE | DOWN | 0.62 | 0.77 | 1.20 |
| 11-28 17:16 | +10 | HYPE | DOWN | 0.62 | 0.72 | 0.68 |
| 11-28 17:16 | +5 | HYPE | DOWN | 0.62 | 0.71 | 0.58 |
| 11-28 17:16 | +10 stop | ETH | DOWN | 0.60 | 0.72 | 0.88 |
| 11-28 17:16 | +20 | ETH | DOWN | 0.60 | 0.87 | 2.45 |
| 11-28 17:16 | +15 | ETH | DOWN | 0.60 | 0.76 | 1.30 |
| 11-28 17:16 | +10 | ETH | DOWN | 0.60 | 0.72 | 0.88 |
| 11-28 17:16 | +5 | ETH | DOWN | 0.60 | 0.65 | 0.17 |
| 11-28 17:16 | +10 stop | SOL | DOWN | 0.60 | 0.70 | 0.68 |
| 11-28 17:16 | +20 | SOL | DOWN | 0.60 | 0.81 | 1.82 |
| 11-28 17:16 | +15 | SOL | DOWN | 0.60 | 0.81 | 1.82 |
| 11-28 17:16 | +10 | SOL | DOWN | 0.60 | 0.70 | 0.68 |
| 11-28 17:16 | +5 | SOL | DOWN | 0.60 | 0.66 | 0.27 |
| 11-28 17:16 | +10 stop | ZEC | DOWN | 0.61 | 0.44 | -2.05 |
| 11-28 17:16 | +20 | ZEC | DOWN | 0.61 | 0.85 | 2.14 |
| 11-28 17:16 | +15 | ZEC | DOWN | 0.61 | 0.76 | 1.20 |
| 11-28 17:16 | +10 | ZEC | DOWN | 0.61 | 0.74 | 0.99 |
| 11-28 17:16 | +5 | ZEC | DOWN | 0.61 | 0.68 | 0.37 |
| 11-28 17:16 | +10 stop | NEAR | DOWN | 0.67 | 0.45 | -2.54 |
| 11-28 17:16 | +20 | NEAR | DOWN | 0.67 | 0.87 | 1.76 |
| 11-28 17:16 | +15 | NEAR | DOWN | 0.67 | 0.84 | 1.44 |
