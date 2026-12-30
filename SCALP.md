# Range-Scalp Bot

*Updated Wed Dec 30 02:17 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106330 | 92773 | 13557 (281) | 2 | $-28475.82 | -4.3% |
| **+10¢** | 78603 | 62710 | 15893 (350) | 3 | $-27142.01 | -5.5% |
| **+15¢** | 65734 | 48649 | 17085 (438) | 4 | $-24350.02 | -5.9% |
| **+20¢** | 58503 | 40532 | 17971 (539) | 9 | $-21906.47 | -6.0% |
| **+10¢ (15¢ stop)** | 127935 | 127554 | 381 (229) | 2 | $-45293.80 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 02:16 | +10 stop | DOGE | UP | 0.70 | open |  |
| 12-30 02:16 | +20 | DOGE | UP | 0.70 | open |  |
| 12-30 02:16 | +15 | DOGE | UP | 0.70 | open |  |
| 12-30 02:16 | +10 | DOGE | UP | 0.70 | open |  |
| 12-30 02:16 | +5 | DOGE | UP | 0.70 | open |  |
| 12-30 02:16 | +10 stop | NEAR | DOWN | 0.54 | open |  |
| 12-30 02:16 | +20 | NEAR | DOWN | 0.54 | open |  |
| 12-30 02:16 | +15 | NEAR | DOWN | 0.54 | open |  |
| 12-30 02:16 | +10 | NEAR | DOWN | 0.54 | open |  |
| 12-30 02:16 | +5 | NEAR | DOWN | 0.54 | open |  |
| 12-30 02:16 | +10 stop | ETH | UP | 0.61 | 0.78 | 1.40 |
| 12-30 02:16 | +20 | ETH | UP | 0.61 | open |  |
| 12-30 02:16 | +15 | ETH | UP | 0.61 | 0.78 | 1.40 |
| 12-30 02:16 | +10 | ETH | UP | 0.61 | 0.78 | 1.40 |
| 12-30 02:16 | +5 | ETH | UP | 0.61 | 0.68 | 0.37 |
| 12-30 02:16 | +10 stop | SOL | UP | 0.67 | 0.77 | 0.71 |
| 12-30 02:16 | +20 | SOL | UP | 0.67 | open |  |
| 12-30 02:16 | +15 | SOL | UP | 0.67 | open |  |
| 12-30 02:16 | +10 | SOL | UP | 0.67 | 0.77 | 0.71 |
| 12-30 02:16 | +5 | SOL | UP | 0.67 | 0.77 | 0.71 |
| 12-30 02:16 | +10 stop | XRP | UP | 0.65 | 0.80 | 1.22 |
| 12-30 02:16 | +20 | XRP | UP | 0.65 | open |  |
| 12-30 02:16 | +15 | XRP | UP | 0.65 | 0.80 | 1.22 |
| 12-30 02:16 | +10 | XRP | UP | 0.65 | 0.80 | 1.22 |
| 12-30 02:16 | +5 | XRP | UP | 0.65 | 0.72 | 0.39 |
| 12-30 02:16 | +10 stop | ZEC | UP | 0.62 | 0.76 | 1.10 |
| 12-30 02:16 | +20 | ZEC | UP | 0.62 | open |  |
| 12-30 02:16 | +15 | ZEC | UP | 0.61 | 0.76 | 1.20 |
| 12-30 02:16 | +10 | ZEC | UP | 0.64 | 0.76 | 0.90 |
| 12-30 02:16 | +5 | ZEC | UP | 0.64 | 0.76 | 0.90 |
| 12-30 02:15 | +10 stop | BNB | UP | 0.61 | 0.74 | 0.99 |
| 12-30 02:15 | +20 | BNB | UP | 0.61 | open |  |
| 12-30 02:15 | +15 | BNB | UP | 0.61 | 0.80 | 1.61 |
| 12-30 02:15 | +10 | BNB | UP | 0.61 | 0.74 | 0.99 |
| 12-30 02:15 | +5 | BNB | UP | 0.61 | 0.68 | 0.37 |
| 12-30 02:15 | +10 stop | BTC | UP | 0.61 | 0.73 | 0.89 |
| 12-30 02:15 | +20 | BTC | UP | 0.61 | open |  |
| 12-30 02:15 | +15 | BTC | UP | 0.61 | 0.80 | 1.61 |
| 12-30 02:15 | +10 | BTC | UP | 0.61 | 0.73 | 0.89 |
| 12-30 02:15 | +5 | BTC | UP | 0.61 | 0.73 | 0.89 |
