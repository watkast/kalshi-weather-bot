# Range-Scalp Bot

*Updated Sun Nov 29 02:19 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75287 | 65695 | 9592 (172) | 6 | $-20157.18 | -4.3% |
| **+10¢** | 56077 | 44887 | 11190 (218) | 6 | $-18682.49 | -5.3% |
| **+15¢** | 46952 | 34900 | 12052 (276) | 6 | $-16713.21 | -5.7% |
| **+20¢** | 41770 | 29087 | 12683 (344) | 8 | $-15056.55 | -5.7% |
| **+10¢ (15¢ stop)** | 91611 | 91391 | 220 (136) | 2 | $-33842.74 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 02:18 | +10 stop | HYPE | UP | 0.71 | open |  |
| 11-29 02:18 | +10 stop | SOL | UP | 0.69 | open |  |
| 11-29 02:18 | +10 stop | XRP | DOWN | 0.56 | 0.40 | -1.95 |
| 11-29 02:18 | +5 | BNB | UP | 0.64 | 0.71 | 0.38 |
| 11-29 02:17 | +5 | BTC | UP | 0.67 | 0.75 | 0.50 |
| 11-29 02:17 | +10 stop | ETH | UP | 0.62 | 0.75 | 0.99 |
| 11-29 02:16 | +10 stop | BTC | UP | 0.64 | 0.75 | 0.79 |
| 11-29 02:16 | +20 | BTC | UP | 0.64 | open |  |
| 11-29 02:16 | +15 | BTC | UP | 0.62 | 0.81 | 1.62 |
| 11-29 02:16 | +10 | BTC | UP | 0.62 | 0.75 | 0.99 |
| 11-29 02:16 | +5 | BTC | UP | 0.58 | 0.63 | 0.15 |
| 11-29 02:16 | +10 stop | NEAR | DOWN | 0.67 | 0.52 | -1.84 |
| 11-29 02:16 | +20 | NEAR | DOWN | 0.67 | open |  |
| 11-29 02:16 | +15 | NEAR | DOWN | 0.67 | open |  |
| 11-29 02:16 | +10 | NEAR | DOWN | 0.67 | open |  |
| 11-29 02:16 | +5 | NEAR | DOWN | 0.67 | open |  |
| 11-29 02:16 | +10 stop | DOGE | DOWN | 0.63 | 0.46 | -2.05 |
| 11-29 02:16 | +20 | DOGE | DOWN | 0.65 | open |  |
| 11-29 02:16 | +15 | DOGE | DOWN | 0.65 | open |  |
| 11-29 02:16 | +10 | DOGE | DOWN | 0.65 | open |  |
| 11-29 02:16 | +5 | DOGE | DOWN | 0.65 | open |  |
| 11-29 02:16 | +10 stop | BNB | UP | 0.57 | 0.71 | 1.07 |
| 11-29 02:16 | +20 | BNB | UP | 0.57 | 0.77 | 1.69 |
| 11-29 02:16 | +15 | BNB | UP | 0.57 | 0.77 | 1.69 |
| 11-29 02:16 | +10 | BNB | UP | 0.57 | 0.71 | 1.07 |
| 11-29 02:16 | +5 | BNB | UP | 0.57 | 0.62 | 0.15 |
| 11-29 02:16 | +10 stop | ZEC | UP | 0.66 | 0.80 | 1.12 |
| 11-29 02:16 | +20 | ZEC | UP | 0.66 | open |  |
| 11-29 02:16 | +15 | ZEC | UP | 0.66 | 0.85 | 1.65 |
| 11-29 02:16 | +10 | ZEC | UP | 0.66 | 0.80 | 1.12 |
| 11-29 02:16 | +5 | ZEC | UP | 0.66 | 0.71 | 0.19 |
| 11-29 02:15 | +10 stop | ETH | DOWN | 0.57 | 0.42 | -1.86 |
| 11-29 02:15 | +20 | ETH | DOWN | 0.57 | open |  |
| 11-29 02:15 | +15 | ETH | DOWN | 0.56 | open |  |
| 11-29 02:15 | +10 | ETH | DOWN | 0.56 | open |  |
| 11-29 02:15 | +5 | ETH | DOWN | 0.56 | open |  |
| 11-29 02:15 | +10 stop | HYPE | DOWN | 0.61 | 0.45 | -1.95 |
| 11-29 02:15 | +20 | HYPE | DOWN | 0.60 | open |  |
| 11-29 02:15 | +15 | HYPE | DOWN | 0.60 | open |  |
| 11-29 02:15 | +10 | HYPE | DOWN | 0.62 | open |  |
