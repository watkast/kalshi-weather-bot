# Range-Scalp Bot

*Updated Mon Nov 30 03:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76142 | 66399 | 9743 (172) | 2 | $-20727.10 | -4.3% |
| **+10¢** | 56704 | 45330 | 11374 (219) | 1 | $-19336.55 | -5.4% |
| **+15¢** | 47484 | 35242 | 12242 (278) | 6 | $-17325.16 | -5.8% |
| **+20¢** | 42255 | 29375 | 12880 (347) | 9 | $-15647.29 | -5.9% |
| **+10¢ (15¢ stop)** | 92720 | 92496 | 224 (136) | 1 | $-34395.83 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 03:04 | +5 | SOL | UP | 0.68 | open |  |
| 11-30 03:04 | +5 | ZEC | UP | 0.68 | open |  |
| 11-30 03:03 | +5 | BNB | UP | 0.71 | 0.79 | 0.55 |
| 11-30 03:03 | +5 | NEAR | UP | 0.59 | 0.67 | 0.47 |
| 11-30 03:03 | +5 | BTC | UP | 0.60 | 0.67 | 0.37 |
| 11-30 03:03 | +10 | NEAR | UP | 0.59 | 0.77 | 1.50 |
| 11-30 03:03 | +10 stop | ZEC | UP | 0.57 | 0.68 | 0.76 |
| 11-30 03:03 | +10 | ZEC | UP | 0.57 | 0.68 | 0.76 |
| 11-30 03:03 | +5 | ZEC | UP | 0.57 | 0.65 | 0.46 |
| 11-30 03:03 | +5 | NEAR | UP | 0.62 | 0.68 | 0.27 |
| 11-30 03:03 | +5 | ETH | UP | 0.64 | 0.74 | 0.69 |
| 11-30 03:03 | +10 stop | SOL | UP | 0.59 | 0.69 | 0.68 |
| 11-30 03:03 | +20 | SOL | UP | 0.58 | open |  |
| 11-30 03:03 | +15 | SOL | UP | 0.58 | open |  |
| 11-30 03:03 | +10 | SOL | UP | 0.58 | 0.69 | 0.77 |
| 11-30 03:03 | +5 | SOL | UP | 0.59 | 0.64 | 0.16 |
| 11-30 03:03 | +10 stop | DOGE | UP | 0.64 | 0.75 | 0.79 |
| 11-30 03:03 | +20 | DOGE | UP | 0.64 | open |  |
| 11-30 03:03 | +15 | DOGE | UP | 0.64 | open |  |
| 11-30 03:03 | +10 | DOGE | UP | 0.64 | 0.75 | 0.79 |
| 11-30 03:03 | +5 | DOGE | UP | 0.64 | 0.69 | 0.18 |
| 11-30 03:03 | +10 stop | XRP | UP | 0.53 | open |  |
| 11-30 03:03 | +20 | XRP | UP | 0.54 | open |  |
| 11-30 03:03 | +15 | XRP | UP | 0.54 | open |  |
| 11-30 03:03 | +10 | XRP | UP | 0.54 | open |  |
| 11-30 03:03 | +5 | XRP | UP | 0.54 | 0.61 | 0.35 |
| 11-30 03:02 | +5 | ZEC | UP | 0.59 | 0.68 | 0.57 |
| 11-30 03:01 | +10 stop | BTC | UP | 0.57 | 0.67 | 0.66 |
| 11-30 03:01 | +20 | BTC | UP | 0.57 | open |  |
| 11-30 03:01 | +15 | BTC | UP | 0.57 | open |  |
| 11-30 03:01 | +10 | BTC | UP | 0.58 | 0.68 | 0.66 |
| 11-30 03:01 | +5 | BTC | UP | 0.58 | 0.63 | 0.15 |
| 11-30 03:01 | +10 stop | NEAR | UP | 0.62 | 0.77 | 1.21 |
| 11-30 03:01 | +20 | NEAR | UP | 0.61 | open |  |
| 11-30 03:01 | +15 | NEAR | UP | 0.55 | 0.77 | 1.89 |
| 11-30 03:01 | +10 | NEAR | UP | 0.55 | 0.68 | 0.96 |
| 11-30 03:01 | +5 | NEAR | UP | 0.55 | 0.61 | 0.25 |
| 11-30 03:01 | +10 stop | ETH | UP | 0.57 | 0.67 | 0.66 |
| 11-30 03:01 | +20 | ETH | UP | 0.57 | open |  |
| 11-30 03:01 | +15 | ETH | UP | 0.56 | 0.74 | 1.48 |
